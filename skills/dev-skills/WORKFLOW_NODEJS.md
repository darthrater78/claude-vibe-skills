# Node.js Workflow Template

Loaded on demand by the dev-skills skill, **only when project environment
detection matches Node.js** (`WORKFLOW_REFERENCE.md`, "Workflow selection
procedure", Step 1). A project that is not Node.js never needs this file.

The selection procedure, the audit checklist, workflow linting and template
best practices stay in `WORKFLOW_REFERENCE.md`; dev releases are in
`WORKFLOW_DEVRELEASE.md` and the Dependabot configuration in
`WORKFLOW_DEPENDABOT.md`. This file is the template itself.

---

## Node.js workflow

### CI build check — `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]
  workflow_dispatch:   # a run for a branch or dev-tag SHA before any PR

permissions:
  contents: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  # Docs-only changes skip the jobs below; a failed or unsure check runs them
  # (WORKFLOW_REFERENCE.md, "Job-level change detection", has the script).
  changes:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    outputs:
      code: ${{ steps.diff.outputs.code }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0
          persist-credentials: false
      - id: diff
        env:
          BASE: ${{ github.event.pull_request.base.sha || github.event.before }}
        run: bash scripts/ci-changes.sh "$BASE" >> "$GITHUB_OUTPUT"

  test:
    needs: changes
    if: ${{ !cancelled() && needs.changes.outputs.code != 'false' }}
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Set up Node.js
        uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with:
          node-version: 'lts/*'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint --if-present

      - name: Test
        run: npm test --if-present

      # ADAPT: add matrix testing for the Node LTS lines still in support
      # A matrix job skips by step instead (WORKFLOW_REFERENCE.md, Reliability)
      # (look them up: curl -s https://endoflife.date/api/v1/products/nodejs)
      # strategy:
      #   matrix:
      #     node-version: ['lts/-1', 'lts/*']
```

### Release workflow — `.github/workflows/release.yml`

Uses OIDC trusted publishing (GA since July 2025) — the npm package must
have this repository configured as a trusted publisher. No `NPM_TOKEN`
secret to generate or rotate. Requires npm CLI 11.5.1+ and Node 22.14.0+;
the pinned `node-version` below clears both.

**Setting up trusted publishing (one-time):**
1. On npmjs.com, go to the package → Settings → Trusted Publisher
2. Add a GitHub Actions publisher: organization/user, repository, workflow
   filename `release.yml` (environment name is optional — only needed if
   you also want GitHub deployment protection rules on the `npm`
   environment below)
3. That's it — no secret to manage

```yaml
name: Release

on:
  push:
    tags:
      - 'v*'

# Each job asks for what it needs. `npm ci` runs dependency install
# scripts, so it never runs in a job holding the npm or release token.
permissions:
  contents: read

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false

jobs:
  # A commit reaching the default branch proves nothing on its own about
  # whether CI passed on it -- only that it was merged. This job is the one
  # place that checks both before anything gets built or published.
  gate:
    runs-on: ubuntu-latest
    # The CI wait loop below gives up after 30 minutes; this is the backstop.
    timeout-minutes: 35
    permissions:
      actions: read
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0
          persist-credentials: false

      - name: Verify tag is on default branch
        env:
          DEFAULT_BRANCH: ${{ github.event.repository.default_branch }}
        run: |
          set -euo pipefail
          if ! git merge-base --is-ancestor "$GITHUB_SHA" "origin/$DEFAULT_BRANCH"; then
            echo "Tag $GITHUB_REF_NAME is not on $DEFAULT_BRANCH."
            echo "Releases come from the default branch only."
            exit 1
          fi

      - name: Require a passing CI run for this commit
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          REPO: ${{ github.repository }}
          SHA: ${{ github.sha }}
        run: |
          set -euo pipefail
          deadline=$(( $(date +%s) + 1800 ))
          while true; do
            runs=$(gh api \
              "repos/${REPO}/actions/workflows/ci.yml/runs?head_sha=${SHA}&per_page=100" \
              --jq '.workflow_runs[] | "\(.status) \(.conclusion) \(.html_url)"')

            if [ -z "$runs" ]; then
              echo "::error::CI has never run for ${SHA}, so nothing has tested this commit."
              echo "Push the branch so CI runs on it, or dispatch it by hand" >&2
              echo "(Actions -> CI -> Run workflow), then re-tag." >&2
              exit 1
            fi

            if printf '%s\n' "$runs" | awk '$2 == "success" { hit = 1 } END { exit !hit }'; then
              echo "CI passed for ${SHA}."
              exit 0
            fi

            unfinished=$(printf '%s\n' "$runs" | awk '$1 != "completed"' | wc -l)
            if [ "$unfinished" -eq 0 ]; then
              echo "::error::CI ran for ${SHA} and did not pass. Refusing to release."
              printf '%s\n' "$runs" | sed 's/^/  /' >&2
              exit 1
            fi

            echo "CI is still running for ${SHA} (${unfinished} unfinished) -- waiting."
            if [ "$(date +%s)" -ge "$deadline" ]; then
              echo "::error::Timed out waiting for CI on ${SHA} to finish."
              exit 1
            fi
            sleep 20
          done

  build:
    needs: gate
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0
          persist-credentials: false

      - name: Verify tag matches the version in the tagged commit
        env:
          TAG: ${{ github.ref_name }}
        run: |
          set -euo pipefail
          version="$(node -p "require('./package.json').version ?? ''")"
          if [ -z "$version" ]; then
            echo "::error::No version found in package.json. Refusing to publish."
            exit 1
          fi
          if [ "v${version}" != "$TAG" ]; then
            echo "::error::Tag $TAG is on a commit that declares ${version}. Merge the release first, then tag the merged commit."
            exit 1
          fi

      - name: Set up Node.js
        uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with:
          node-version: '26.15.1'  # ADAPT: newest patch of the Active LTS line
          package-manager-cache: false   # a poisoned cache would ship

      - name: Install, build and pack
        run: |
          set -euo pipefail
          npm ci
          npm run build --if-present
          mkdir -p "$RUNNER_TEMP/pkg"
          npm pack --pack-destination "$RUNNER_TEMP/pkg"

      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: pkg
          path: ${{ runner.temp }}/pkg/
          if-no-files-found: error

  publish:
    needs: build
    runs-on: ubuntu-latest
    timeout-minutes: 10
    environment:
      name: npm
    permissions:
      id-token: write
    steps:
      - uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        with:
          name: pkg
          path: pkg/

      - name: Set up Node.js
        uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with:
          node-version: '26.15.1'  # ADAPT: newest patch of the Active LTS line
          registry-url: 'https://registry.npmjs.org'

      # npm CLI auto-detects the OIDC environment (id-token: write, above)
      # and authenticates with it before falling back to a token — no
      # NODE_AUTH_TOKEN needed when trusted publishing is configured.
      - name: Publish to npm
        run: |
          set -euo pipefail
          npm publish pkg/*.tgz

  github-release:
    needs: publish
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Extract release notes
        run: |
          set -euo pipefail
          version="${GITHUB_REF_NAME#v}"
          if [ -f CHANGELOG.md ]; then
            awk -v v="$version" '
              $0 ~ "^## \\[" v "\\]" { flag = 1; next }
              flag && /^## \[/ { exit }
              flag { print }
            ' CHANGELOG.md > release-notes.md
          fi
          if [ ! -s release-notes.md ]; then
            echo "Release $version" > release-notes.md
          fi

      - name: Create GitHub release
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          set -euo pipefail
          gh release create "$GITHUB_REF_NAME" \
            --title "$GITHUB_REF_NAME" \
            --notes-file release-notes.md \
            --latest
```

**Adaptation notes:**
- For scoped packages: add `--access public` to `npm publish` if the package
  is under an org scope and should be public
- For GitHub Packages: change `registry-url` to `https://npm.pkg.github.com`,
  give `publish` `packages: write` in place of `id-token: write`, and set
  `NODE_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }}` in its `env:` (trusted
  publishing is npmjs.com-specific)
- For pnpm or yarn: replace `npm ci` with `pnpm install --frozen-lockfile`
  (after `pnpm/action-setup`, SHA-pinned, with the pnpm version in
  `package.json`'s `packageManager`; before `setup-node`), `yarn install --immutable`
  (Yarn 2+) or `yarn install --frozen-lockfile` (Yarn 1), and set `cache:` to
  match. The `publish` job still uses `npm publish` on the packed tarball
- **No trusted-publisher access, or a registry without OIDC support:** fall
  back to an `NPM_TOKEN` secret (npmjs.com → Access Tokens → Generate New
  Token, a granular access token scoped to this package; npm revoked classic Automation tokens), pass it as `NODE_AUTH_TOKEN` in the publish
  step's `env:`, and drop `id-token: write` from `permissions`.

---
