# macOS app Workflow Template

Loaded on demand by the dev-skills skill, **only when project environment
detection matches macOS app** (`WORKFLOW_REFERENCE.md`, "Workflow selection
procedure", Step 1). A project that is not macOS app never needs this file.

The selection procedure, the audit checklist, workflow linting and template
best practices stay in `WORKFLOW_REFERENCE.md`; dev releases are in
`WORKFLOW_DEVRELEASE.md` and the Dependabot configuration in
`WORKFLOW_DEPENDABOT.md`. This file is the template itself.

**macOS runner minutes bill at 10× Linux on private repos.** Only the jobs that
need Xcode run on `macos-latest`; change detection and the release gate stay
on `ubuntu-latest`.

---

## macOS app workflow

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
    runs-on: macos-latest
    timeout-minutes: 20
    env:
      SCHEME: MyApp   # ADAPT
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      # ADAPT: pin the Xcode the project is built with, from the runner
      # image's installed list, so an image update can't change the toolchain:
      # - run: sudo xcode-select -s /Applications/Xcode_<version>.app

      # CI proves it builds and tests; signing happens only in release.yml.
      - name: Build and test
        run: |
          set -euo pipefail
          xcodebuild test -scheme "$SCHEME" -destination 'platform=macOS' \
            CODE_SIGNING_ALLOWED=NO
          # Swift package with no Xcode project: swift build && swift test
```

### Release workflow — `.github/workflows/release.yml`

A signed, notarized, stapled artifact MUST be attached to every release.

**Secrets** (repository secrets, never in the repo): `MACOS_CERT_P12`
(base64 of the Developer ID Application `.p12`), `MACOS_CERT_PASSWORD`,
`NOTARY_KEY_P8` (base64 of an App Store Connect API key with the Developer
role), `NOTARY_KEY_ID`, `NOTARY_ISSUER_ID`. Put them in a `release`
environment with a required reviewer where the plan allows it.

**Version:** `CFBundleShortVersionString` accepts only integers, so a macOS app
uses the strict-semver form `YYYY.MMDD.N` (`RELEASE_GATES.md`, Gate 1).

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
  # place that checks both before anything gets built or published. It runs
  # on ubuntu-latest: the check needs no Xcode, and a macOS minute costs 10x.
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

  release:
    needs: gate
    runs-on: macos-latest
    timeout-minutes: 45   # notarization usually takes minutes, sometimes far longer
    env:
      SCHEME: MyApp                                              # ADAPT
      APP: MyApp                                                 # ADAPT: product name
      IDENTITY: "Developer ID Application: Example Ltd (TEAMID1234)"  # ADAPT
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
          version="$(xcodebuild -showBuildSettings -scheme "$SCHEME" 2>/dev/null \
            | awk '$1 == "MARKETING_VERSION" { print $3; exit }')"
          if [ -z "$version" ]; then
            echo "::error::No MARKETING_VERSION for scheme $SCHEME. Refusing to publish."
            exit 1
          fi
          if [ "v${version}" != "$TAG" ]; then
            echo "::error::Tag $TAG is on a commit that declares ${version}. Merge the release first, then tag the merged commit."
            exit 1
          fi

      # A throwaway keychain that holds only the signing identity, and is
      # deleted by the last step whatever happens.
      - name: Import signing certificate
        env:
          MACOS_CERT_P12: ${{ secrets.MACOS_CERT_P12 }}
          MACOS_CERT_PASSWORD: ${{ secrets.MACOS_CERT_PASSWORD }}
          NOTARY_KEY_P8: ${{ secrets.NOTARY_KEY_P8 }}
        run: |
          set -euo pipefail
          umask 077
          kc="$RUNNER_TEMP/build.keychain-db"
          kc_pw="$(openssl rand -base64 24)"
          printf '%s' "$MACOS_CERT_P12" | base64 --decode > "$RUNNER_TEMP/cert.p12"
          printf '%s' "$NOTARY_KEY_P8" | base64 --decode > "$RUNNER_TEMP/AuthKey.p8"
          security create-keychain -p "$kc_pw" "$kc"
          security set-keychain-settings -lut 3600 "$kc"
          security unlock-keychain -p "$kc_pw" "$kc"
          security import "$RUNNER_TEMP/cert.p12" -k "$kc" -f pkcs12 \
            -P "$MACOS_CERT_PASSWORD" -T /usr/bin/codesign
          security set-key-partition-list -S apple-tool:,apple:,codesign: -s -k "$kc_pw" "$kc"
          security list-keychains -d user -s "$kc"
          rm -f "$RUNNER_TEMP/cert.p12"
          echo "KEYCHAIN=$kc" >> "$GITHUB_ENV"

      # ADAPT: ENABLE_HARDENED_RUNTIME must be YES in the project, and the
      # export options plist must use method "developer-id".
      - name: Build, sign and export
        run: |
          set -euo pipefail
          xcodebuild archive -scheme "$SCHEME" -configuration Release \
            -archivePath "$RUNNER_TEMP/app.xcarchive" \
            CODE_SIGN_STYLE=Manual CODE_SIGN_IDENTITY="$IDENTITY" \
            OTHER_CODE_SIGN_FLAGS="--timestamp --keychain $KEYCHAIN" \
            ENABLE_HARDENED_RUNTIME=YES
          xcodebuild -exportArchive -archivePath "$RUNNER_TEMP/app.xcarchive" \
            -exportPath "$RUNNER_TEMP/export" -exportOptionsPlist ExportOptions.plist
          app="$RUNNER_TEMP/export/$APP.app"
          codesign --verify --strict --verbose=2 "$app"
          if codesign -d --entitlements - --xml "$app" 2>/dev/null | grep -q get-task-allow; then
            echo "::error::Release build carries get-task-allow. Refusing to publish."
            exit 1
          fi

      - name: Package, notarize and staple
        env:
          NOTARY_KEY_ID: ${{ secrets.NOTARY_KEY_ID }}
          NOTARY_ISSUER_ID: ${{ secrets.NOTARY_ISSUER_ID }}
        run: |
          set -euo pipefail
          dmg="${APP}-${GITHUB_REF_NAME}-macos.dmg"
          hdiutil create -volname "$APP" -srcfolder "$RUNNER_TEMP/export/$APP.app" \
            -ov -format UDZO "$dmg"
          codesign --sign "$IDENTITY" --timestamp --keychain "$KEYCHAIN" "$dmg"
          result="$(xcrun notarytool submit "$dmg" --key "$RUNNER_TEMP/AuthKey.p8" \
            --key-id "$NOTARY_KEY_ID" --issuer "$NOTARY_ISSUER_ID" \
            --wait --output-format json)"
          status="$(printf '%s' "$result" | jq -r .status)"
          if [ "$status" != "Accepted" ]; then
            echo "::error::Notarization returned '$status'. Run 'xcrun notarytool log <id>' for the reasons."
            printf '%s\n' "$result" >&2
            exit 1
          fi
          xcrun stapler staple "$dmg"
          spctl --assess --type open --context context:primary-signature --verbose "$dmg"
          echo "DMG=$dmg" >> "$GITHUB_ENV"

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

      - name: Create GitHub release with artifact
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          set -euo pipefail
          gh release create "$GITHUB_REF_NAME" "$DMG" \
            --title "$GITHUB_REF_NAME" \
            --notes-file release-notes.md

      - name: Verify release has artifact
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          set -euo pipefail
          assets="$(gh release view "$GITHUB_REF_NAME" --json assets --jq '.assets[].name')"
          echo "Assets: $assets"
          if [ -z "$assets" ]; then
            echo "Release published without any artifacts attached."
            echo "macOS releases MUST have a signed, notarized artifact."
            exit 1
          fi

      - name: Remove signing material
        if: ${{ always() }}
        run: |
          security delete-keychain "$RUNNER_TEMP/build.keychain-db" 2>/dev/null || true
          rm -f "$RUNNER_TEMP/cert.p12" "$RUNNER_TEMP/AuthKey.p8"
```

**Adaptation notes:**
- **Dependencies:** commit `Package.resolved`, and give `dependabot.yml` a
  `swift` entry (`WORKFLOW_DEPENDABOT.md`). CocoaPods and Carthage have no
  Dependabot support: say so at Gate 3 and audit them by hand.
- **Swift package, no Xcode project:** build with `swift build -c release`,
  sign the binary with `codesign --options runtime --timestamp`, zip it with
  `ditto -c -k`, and notarize the zip. A bare binary can't be stapled, so
  Gatekeeper checks the ticket online. Keep the version in a `VERSION` file
  and read that in the tag check.
- **Installer package:** `productbuild --sign "Developer ID Installer: …"`
  (a second certificate, imported the same way), then notarize and staple
  the `.pkg`.
- **Electron or Tauri:** CI comes from `WORKFLOW_NODEJS.md`. electron-builder
  and the Tauri bundler sign and notarize themselves, from the same
  certificate and API key passed in their own environment variables.
- **Never** commit the `.p12` or `.p8`, and never pass `-A` (allow any app) to
  `security import`: `/usr/bin/codesign` is the only tool that needs the key.

---
