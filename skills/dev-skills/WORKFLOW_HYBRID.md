# Hybrid app (Capacitor / Ionic) Workflow Template

Loaded on demand by the dev-skills skill, **only when project environment
detection matches a hybrid app** (`WORKFLOW_REFERENCE.md`, "Workflow selection
procedure", Step 1). It is checked before Android, because a Capacitor
project carries an `android/` Gradle project too, and the Android template
alone would build a shell with no web app inside it.

The selection procedure, the audit checklist, workflow linting and template
best practices stay in `WORKFLOW_REFERENCE.md`; dev releases are in
`WORKFLOW_DEVRELEASE.md` and the Dependabot configuration in
`WORKFLOW_DEPENDABOT.md`. This file is the template itself.

---

## Hybrid app workflow

For web apps wrapped as native Android apps with Capacitor (Ionic, or any
framework Capacitor wraps). The order is fixed, and each step needs the one
before it:

1. `npm ci` installs the web and plugin dependencies.
2. `npm run build` builds the web app.
3. `npx cap sync android` copies it into `android/` and wires the plugins.
4. The keystore is decoded **only now**, after every dependency install, so
   no package's install script ever runs with it on disk.
5. `./gradlew assembleRelease` builds and signs the APK.
6. The keystore is deleted in an `if: always()` step, even when the build
   fails.

The Gradle project lives in `android/`, so every Gradle step runs with
`working-directory: android`.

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

  build:
    needs: changes
    if: ${{ !cancelled() && needs.changes.outputs.code != 'false' }}
    runs-on: ubuntu-latest
    timeout-minutes: 25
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

      - name: Build the web app
        run: npm run build

      # Copies the built web assets into android/ and installs the native
      # plugins. It runs before any secret touches the disk.
      - name: Sync Capacitor
        run: npx --no-install cap sync android

      # ADAPT: Capacitor 7+ needs JDK 21; Capacitor 6 builds on 17.
      - name: Set up JDK
        uses: actions/setup-java@d1374f8ac74474200d16ef8ecee22c7ae7a51880 # v6.3.0
        with:
          distribution: 'temurin'
          java-version: '21'

      # Also validates every Gradle wrapper jar in the repo against Gradle's
      # published checksums (validate-wrappers defaults to true), so a
      # tampered gradle-wrapper.jar fails here instead of running.
      # cache-provider: basic is the MIT-licensed actions/cache provider; the
      # default "enhanced" one is proprietary and free only on public repos.
      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@e8fca55a592a1b6a1217db26eec54c8faaf5aceb # v6.5.0
        with:
          cache-provider: basic

      - name: Lint and test the web app
        run: |
          set -euo pipefail
          npm run lint --if-present
          npm test --if-present

      - name: Build debug APK
        working-directory: android
        run: ./gradlew assembleDebug
```

### Release workflow — `.github/workflows/release.yml`

The APK MUST be attached to every release.

```yaml
name: Release

on:
  push:
    tags:
      - 'v*'

permissions:
  contents: write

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
          # Pre-release tags (v1.0.0-dev.1, v1.0.0-beta.1) skip this check
          # so dev builds can happen from feature branches.
          case "$GITHUB_REF_NAME" in
            *-dev.*|*-alpha.*|*-beta.*|*-rc.*) echo "Pre-release tag — skipping branch check."; exit 0 ;;
          esac
          if ! git merge-base --is-ancestor "$GITHUB_SHA" "origin/$DEFAULT_BRANCH"; then
            echo "Tag $GITHUB_REF_NAME is not on $DEFAULT_BRANCH."
            echo "Releases come from the default branch only."
            echo "Use a pre-release tag (e.g., v1.0.0-dev.1) for feature branch builds."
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

  release:
    needs: gate
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0
          persist-credentials: false

      # ADAPT: if android/app/build.gradle's versionName is set by a script
      # from package.json, this one check covers both. If the two are kept
      # separately, check versionName here too.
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

      - name: Install dependencies
        run: npm ci

      - name: Build the web app
        run: npm run build

      # Copies the built web assets into android/ and installs the native
      # plugins. It runs before any secret touches the disk.
      - name: Sync Capacitor
        run: npx --no-install cap sync android

      # ADAPT: Capacitor 7+ needs JDK 21; Capacitor 6 builds on 17.
      - name: Set up JDK
        uses: actions/setup-java@d1374f8ac74474200d16ef8ecee22c7ae7a51880 # v6.3.0
        with:
          distribution: 'temurin'
          java-version: '21'

      # Also validates every Gradle wrapper jar in the repo against Gradle's
      # published checksums (validate-wrappers defaults to true), so a
      # tampered gradle-wrapper.jar fails here instead of running.
      # A release restores no dependency cache: a poisoned one would ship.
      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@e8fca55a592a1b6a1217db26eec54c8faaf5aceb # v6.5.0
        with:
          cache-disabled: true

      # The keystore goes to $RUNNER_TEMP, outside the checkout, and only
      # after every install step above. android/app/build.gradle reads the
      # path and passwords from these env vars in its signingConfig.
      - name: Decode keystore
        env:
          KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
        run: |
          set -euo pipefail
          umask 077
          printf '%s' "$KEYSTORE_BASE64" | base64 -d > "$RUNNER_TEMP/release.keystore"

      - name: Build signed release APK
        working-directory: android
        env:
          KEYSTORE_PATH: ${{ runner.temp }}/release.keystore
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
        run: ./gradlew assembleRelease

      - name: Delete keystore
        if: always()
        run: rm -f "$RUNNER_TEMP/release.keystore"

      - name: Find APK
        id: apk
        run: |
          set -euo pipefail
          apk=$(find android/app/build/outputs/apk/release -name '*.apk' -type f | head -1)
          if [ -z "$apk" ]; then
            echo "No APK found in android/app/build/outputs/apk/release/"
            exit 1
          fi
          echo "path=$apk" >> "$GITHUB_OUTPUT"
          echo "Found APK: $apk"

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

      # The path goes through env:, never ${{ }} inside run: -- an expression
      # there is pasted into the script as code before bash ever sees it.
      - name: Create GitHub release with APK
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          APK_PATH: ${{ steps.apk.outputs.path }}
        run: |
          set -euo pipefail
          prerelease_flag=""
          case "$GITHUB_REF_NAME" in
            *-dev.*|*-alpha.*|*-beta.*|*-rc.*) prerelease_flag="--prerelease" ;;
          esac
          gh release create "$GITHUB_REF_NAME" \
            "$APK_PATH" \
            --title "$GITHUB_REF_NAME" \
            --notes-file release-notes.md \
            $prerelease_flag

      - name: Verify release has APK
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          set -euo pipefail
          assets="$(gh release view "$GITHUB_REF_NAME" --json assets --jq '.assets[].name')"
          echo "Assets: $assets"
          echo "$assets" | grep -q '\.apk$' || {
            echo "Release published without an APK attached."
            echo "Android releases MUST have an APK artifact."
            exit 1
          }
```

**Adaptation notes:**
- **Signing config:** `android/app/build.gradle` reads `KEYSTORE_PATH`,
  `KEYSTORE_PASSWORD`, `KEY_ALIAS` and `KEY_PASSWORD` from the environment
  in its `release` signingConfig. Never commit a keystore or its passwords.
- For AAB (App Bundle): change `assembleRelease` to `bundleRelease` and
  look for `*.aab` under `android/app/build/outputs/bundle/release`
- iOS (`npx cap sync ios`) needs a macOS runner and its own signing flow;
  it is not covered here
- A `yarn` or `pnpm` project swaps `npm ci` for `yarn install --immutable`
  or `pnpm install --frozen-lockfile`, and the `cache:` value to match

---
