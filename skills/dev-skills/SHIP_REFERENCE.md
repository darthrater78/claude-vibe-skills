# Ship Gate Reference — Gate 6 🚀

Loaded on demand by the dev-skills skill, when **Gate 6 is about to run, pass,
or be marked ➖ N/A**.

It holds the CI-driven ship path, the manual path for repos with no release
workflow, the wrong-commit tag recovery, and the post-ship verification.

Section numbers referenced here (Section 1, 2, 5.7, …) point at `SKILL.md`.

**Self-hosted forge:** every `gh` command here maps through the forge's file
(`FORGE_REFERENCE.md`). The release workflow is in `.gitea/workflows/`,
`.forgejo/workflows/` or `.gitlab-ci.yml`, and Claude runs the tag push on
the user's yes. **A contributor in a shared repo stops at Gate 5**
(`SCOPED_REPO.md`).

---

### Gate 6 — Ship 🚀

Merge, tag, and publish. All three happen here, not in Gate 5.

**Pre-ship summary — explicit confirmation required.** "Yeah" or "ok" is not
enough — the user must say "ship", "yes push", or "go ahead." **In
semi-autonomous mode this confirmation becomes checkpoint 2: the full pre-tag
report, handed over with the tag block** (`AUTO_MODE.md`,
checkpoint 2). It is a longer stop than this one, not a shorter one — the user is
reading an account of work they did not watch happen, and then running the tag
themselves.

> **Ready to ship:**
> Branch: `release/v2026.10.19` → `main` | PR: [url]
> Tag: `v2026.10.19` | Artifact: [path/size, or "none"]
> Type **"ship"** to confirm, or tell me what to adjust.

**CI release detection — check before manual steps.** Look for a release
workflow in `.github/workflows/` that triggers on tag push (`on: push: tags:`)
and creates a GitHub release. If found, follow the **CI-driven path** below.
If not, follow the **manual path**.

#### CI-driven path

When a CI release workflow exists.

**The git flow is identical on every platform.** Linux, Windows, and Android
differ in what CI *builds*; they do not differ in the sequence of git operations
that gets there:

```
merge the PR → confirm the merge SHA and its CI
             → tag that SHA → push the tag → CI builds and publishes → verify
```

Do not invent a platform-specific git flow. If a project's release seems to need
something other than "push a tag, let CI publish," that is a CI design problem
to fix, not a git flow to work around by hand.

**What actually differs per platform:**

| | Linux | Windows | macOS | Android |
|---|---|---|---|---|
| Runner | `ubuntu-latest` | `windows-latest` | `macos-latest` (10× minutes) | `ubuntu-latest` |
| Release build | `make release`, `cargo build --release`, `go build -ldflags="-s -w"`, `pyinstaller` | `dotnet publish -c Release`, `msbuild /p:Configuration=Release`, `pyinstaller` | `xcodebuild archive` + `-exportArchive`, then `notarytool` | `./gradlew assembleRelease` (APK) or `bundleRelease` (AAB) |
| Artifact | tarball, `.deb` / `.rpm`, AppImage, bare binary | `.exe`, `.msi`, `.zip` | notarized `.dmg`, `.pkg`, or zipped `.app` | `.apk` / `.aab` |
| Signing secrets | GPG detached signature, optional (`GPG_PRIVATE_KEY`, `GPG_PASSPHRASE`) | Authenticode (`SIGNING_CERT_BASE64`, `CERT_PASSWORD`) | Developer ID + notary API key (`MACOS_CERT_P12`, `MACOS_CERT_PASSWORD`, `NOTARY_KEY_P8`, `NOTARY_KEY_ID`, `NOTARY_ISSUER_ID`) | release keystore (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_PASSWORD`) |
| Job shell | `bash` (default) | set `shell: bash` explicitly, or write real PowerShell — never assume | `bash` | `bash` |
| Ship failure | artifact missing, or a debug/unstripped build shipped as the release | unsigned, or signed with a self-signed test certificate | ad-hoc signed, not notarized, or not stapled | debug-signed, unsigned, or `debug` in the filename |

Two cross-platform traps worth naming, because each produces a release that
looks fine and is not:

- **Line endings.** Without `.gitattributes` normalizing them, a Windows runner
  can check out CRLF shell scripts that then die with `bad interpreter`. Fix it
  in the repo, not with a `dos2unix` step in the job.
- **Case sensitivity.** Linux runners are case-sensitive; Windows and macOS
  runners are not. A wrong-case path works on the developer's Windows machine and fails only
  in CI, and only on the Linux job.

**Steps:**

1. **Verify secrets are configured** for the target platform (table above).
   Check with `gh secret list`, or GitHub MCP where `gh` is absent. If secrets
   are missing:

   > 🚫 **SHIP GATE BLOCKED — CI signing secrets not configured.**
   > The release workflow needs these repository secrets: [list missing].
   > Add them at: `https://github.com/<owner>/<repo>/settings/secrets/actions`

   A workflow that builds unsigned artifacts because a secret is absent usually
   still goes green. Check the secrets, not just the run.

2. **Merge the PR.** Claude runs it, or presents it in manual mode:
   ```
   gh pr merge <number> --merge
   ```
   **Never add `--delete-branch`.** The branch deletion is its own line in the
   user's tag block (step 3), confirmed afterwards by `git ls-remote --heads
   origin <branch>` returning nothing. No `git checkout` or `git pull` either.

   **Then confirm two things. Both must hold before step 3:**
   ```
   gh pr view <number> --json state,mergeCommit -q '.state, .mergeCommit.oid'   # MERGED, and the full SHA
   gh run list --commit <full merge SHA> --json name,status,conclusion          # every run: success
   ```
   - `--commit` matches only the full 40-character SHA.
   - An empty list means CI hasn't started yet: wait and read again. Only
     `success` passes; `queued`, `pending`, `waiting` and `in_progress` don't.
     Still queued after a few minutes means no runner picked it up
     (`FORGE_REFERENCE.md` item 5).
   - Being merged doesn't prove CI passed on that commit, and "I ran the
     command" proves neither. A tag pushed before the merge lands on the
     previous commit, whose CI is already green, and publishes old code under
     the new version.
   - With code scanning on, re-read the default branch's open alerts once that
     run finishes (`SECURITY_GATE.md`, "Code scanning").

3. **Tag that commit. The user runs this block, in both modes** (Section 5.8).

   **First, Claude checks the version:** `git show <full merge SHA>:<version-file>`
   must read the version being tagged, from the same field the release
   workflow reads. Say the result above the block. A version computed from the
   tag (`setuptools-scm`, `git describe`) has nothing to read: say so. Until
   step 2 and this check pass, describe the block in words and don't show it.

   **The tag block** is the same in every shell, needs no checkout and no
   clean working tree, and can't tag the wrong commit:

   ```
   git fetch origin
   git tag v2026.10.19 <full merge SHA>
   git push origin v2026.10.19
   git push origin --delete <branch>   # leave out for a pre-release tag: its branch is still in use
   ```

   Semi-autonomous mode puts the pre-tag report above it and uses its own
   form of the block, with a CI check in front, where the user has `gh` and
   bash (`AUTO_MODE.md`, checkpoint 2). No local clone? **Releases → Draft a
   new release → Choose a tag → create it on the default branch** does the same.

   **Manual mode can put steps 2 and 3 in one block**, which saves a stop. Use
   it only when the user has bash and `gh`, and CI runs on pushes to the
   default branch. Every link must stay: each one stops the chain when its
   check fails.

   ````
   ### ▶️ RUN THIS — merge PR #<n> → tag v2026.10.19 · in ~/<repo> · block 2 of 2
   ```bash
   # ════════ ▶️ START: merge → tag v2026.10.19 ════════
   n=<pr-number> && gh pr checks "$n" --watch --fail-fast \
     && gh pr merge "$n" --merge \
     && sha=$(gh pr view "$n" --json mergeCommit -q .mergeCommit.oid) && [ -n "$sha" ] \
     && git fetch origin && [ "$(git show "$sha:VERSION")" = "2026.10.19" ] && sleep 20 \
     && gh run watch "$(gh run list --commit "$sha" --workflow <ci-workflow>.yml --json databaseId -q '.[0].databaseId')" --exit-status \
     && git tag v2026.10.19 "$sha" && git push origin v2026.10.19 \
     && git push origin --delete <branch> \
     && echo "✅ DONE: v2026.10.19 tagged" || echo "❌ STOPPED: scroll up for the error"
   # ════════ ⏹️ END ════════
   ```
   ### ⏹️ END — nothing else to run
   No need to reply. Your next message starts with me checking the tag and
   the release run.
   ````

   Block 1 of 2 is commit → push → open PR, and the user looks at the PR
   between the two.

   **Then confirm the tag. "Pushed" or "done" is not proof:**
   ```
   git ls-remote --tags origin v2026.10.19   # the ^{} line, or the only line, must be the merge SHA
   ```
   🚀 SHIP stays ⏳ until it matches.

   **`src refspec v2026.10.19 does not match any` is not a permissions
   problem.** The tag was never created in that clone: run the `git tag` line
   again there, then push.

4. **Wait for CI to complete.** Monitor with:
   ```
   gh run list --limit 3
   gh run watch <run-id>
   ```
   Or `actions_list` / `actions_get` / `get_job_logs` via GitHub MCP.

5. **Add release notes.** CI typically creates the release with the artifact
   attached but no notes. Add them:
   ```
   gh release edit v2026.10.19 --notes "..."
   ```
   Or if the user prefers, edit via the GitHub UI.

6. **Post-ship verification (mandatory): all four pass.**
   - **Tag on remote:** `git ls-remote --tags origin v2026.10.19`
   - **Release exists:** `gh release view v2026.10.19`
   - **PR merged:** its state is `MERGED`, not just closed
   - **Assets match:** each expected artifact is attached, with the version in
     its name, a plausible size, and none of its platform's ship failures
     (table above). macOS: `spctl --assess` accepts it as Notarized Developer ID.

   **A check that didn't run is not ✅.** If a tool is missing or printed
   help instead of a result (an older `gh` has no `attestation` subcommand),
   say what was checked instead and what wasn't. For an attestation, the
   fallback is `gh api repos/<owner>/<repo>/attestations/sha256:<digest of
   the downloaded asset>` returning one or more, recorded as "attestation
   present for the digest; signature not verified".

   If CI failed:
   > 🚫 **SHIP GATE BLOCKED — CI release workflow failed.**
   > Check logs: `gh run view <run-id> --log-failed`
   > Fix the issue, then delete and re-push the tag. **Deleting and re-pushing
   > a tag are both ref writes — they go to the user in one block, same as the
   > original push. From their local clone:**
   > ```
   > git tag -d v2026.10.19
   > git push origin :refs/tags/v2026.10.19
   > # after the fix is merged to the default branch, tag the new merge commit:
   > git fetch origin
   > git tag v2026.10.19 <new full merge SHA>
   > git push origin v2026.10.19
   > ```

7. **The SHIP ✅ record does not get its own PR.** Locally, write it to the
   untracked gate file. On a remote container the file shipped in the release
   PR at ⏳, and the ✅ line folds into **the next release's PR** (Section 2).
   Until then the tag, the release and the changelog entry are the record.

> ✅ **SHIP GATE PASSED** — PR merged, tag pushed, CI release published
> Verified: tag ✅ | release ✅ | PR merged ✅ | CI assets ✅

#### Recovery: a tag landed on the wrong commit

A tag can slip past both the merge-confirmation checks above and the
workflow's own gate job — pushed too early, or by hand outside this
session — and still get built and published under the wrong content before
anyone notices. If that happens:

1. **Cancel the release run immediately.** `gh run cancel <run-id>`. Don't
   wait to assess first — an image build with a warm cache can reach its
   push step in well under a minute, faster than the assessment in step 2
   below takes to do properly.
2. **Record what already went out before touching anything.** Read the
   cancelled (or completed) run's log for what it actually pushed —
   registry tags, uploaded assets — and `gh release view <tag>` for what
   GitHub shows as published. Cleanup decisions in the steps below depend on
   knowing this first; guessing what shipped and skipping something is how
   a bad artifact keeps circulating after the "fix."
3. **Delete the GitHub release, with approval, in a block for the user** (A6;
   on a self-hosted forge Claude runs it on their yes). `gh release delete <tag>`
   is a destructive action on a shared, visible artifact — get explicit
   approval the same as any other destructive step, don't fold it into
   "cleaning up."
4. **The tag deletion goes to the user.** `git push origin :refs/tags/v2026.10.19`
   is a ref write, same as any other tag operation (Section 5.8) — present
   it, never execute it, regardless of how the wrong tag got there.
5. **Land the real release, then re-tag** — merge (or finish merging) the
   correct commit, re-run the merge-confirmation checks in step 2 above, and
   only then push the tag again. Two things this step does *not* cover:
   - **Floating tags** (`:latest`, `:dev`) get overwritten automatically by
     the correct build once it publishes — no separate action needed for
     those.
   - **Registry versions already pushed** under the wrong tag (a container
     image, a package version) usually cannot be deleted with the
     credentials this session has — deleting a package version needs
     `delete:packages`, a scope session tokens typically lack. Don't plan
     cleanup around removing it; plan around making sure nothing resolves
     to it anymore (the corrected tag/version takes over, floating tags move
     forward, the GitHub release pointing at it is gone per step 3).
6. **Add the tag/version match check if the workflow doesn't have one yet**
   (`WORKFLOW_REFERENCE.md`, "Verify tag matches the version in the tagged
   commit") — the recovery above fixes this incident; the check is what
   stops it from happening a second time.

#### When the remote returns 5xx

Stop after two identical server errors and check githubstatus.com before
anything else. Creating a ref through the API (`gh api
repos/<owner>/<repo>/git/refs`) can work when `git push` does not; a tag is
still the user's to run. A diagnostic write is exactly the one the user
approved, never a second probe. A draft release made as a probe is deleted by
the user (Section 5.8): say so when asking for the approval.

#### Manual path (no CI release workflow)

**Artifact detection — actively scan, never assume "none".** Check:
1. **Build tooling:** PyInstaller specs, Makefile targets, `setup.py` entry_points,
   `cargo build --release`, `go build`, `dotnet publish`, webpack/vite configs,
   `.skill` source dirs, `scripts/`, `build/`
2. **README:** download links, install instructions referencing binaries/packages
3. **Prior releases:** `gh release view <previous-tag>` — if prior releases had
   assets, this one should too

If any indicator exists: rebuild from committed source, verify version/dates
match, include in release. A release missing expected artifacts is a ship failure.
README download links (e.g. `../../releases/latest/download/file.ext`) that point
to missing assets are also a ship failure.

**Android:** build `./gradlew assembleRelease`, never a debug build, and name
it `<app-name>-v<VERSION>.apk`. Check its signature (`SECURITY_ANDROID.md`,
APK signing): a debug-signed or unsigned APK, or a release with no APK, is a
ship failure.

**Merge and tag with steps 2 and 3 above**, the same commands and checks. There
is no release workflow here to catch a premature tag, so those checks are the
only thing between the tag and the wrong commit.

Then, once `git ls-remote --tags origin v2026.10.19` shows the tag:
```
gh release create v2026.10.19 <artifacts> --title "v2026.10.19" --notes "..."
```

**Then steps 6 and 7 above**, the same four checks and the same record.

> ✅ **SHIP GATE PASSED** — PR merged, tag v2026.10.19 pushed, release published
> Verified: tag ✅ | release ✅ | PR merged ✅ | assets ✅

If any check fails, fix and re-verify — do not pass with failures outstanding.

**Post-merge cleanup.** After the PR is merged and verified, clean up branches:
1. Delete the local feature branch: `git branch -d <branch-name>`
2. Prune stale remote-tracking refs: `git remote prune origin`
3. Present cleanup commands formatted for the user's shell (Section 5.8)

The remote branch went with the tag block (step 3).

#### Updating an existing release (`--clobber`)

If an artifact is uploaded to an existing release, the notes are now stale:

> 🚫 **SHIP GATE BLOCKED — notes are stale**
> Update with `gh release edit <tag> --notes "..."` or bump to vN+1.

Pass only after the notes are updated or the user explicitly acknowledges why not.

#### No release mechanism

> 🚫 **SHIP GATE BLOCKED**
> Builds that aren't released are invisible. Where should this be published?

If genuinely no mechanism exists, the user must confirm explicitly.
Prior gates incomplete → block and surface the missing gate.

---

