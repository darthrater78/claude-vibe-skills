# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [2027.1.0] — 2027-01-02

### Breaking
- **Every project's version is now `YYYY.M.N`**: year, month without a leading
  zero, and that month's release count from 0 (`2027.1.0`, `2027.1.1`, then
  `2027.2.0`). It replaces `YYYY.MM.DD` with its `-2` suffix, and the separate
  `YYYY.MMDD.N` form for npm, Cargo, Python, Apple and Docker projects. Each
  project switches at its next release; existing tags and releases stay, and
  the checks still read them. This release is the skill's own switch.

### Added
- Gate 1 warns when a project's previous version sorts above its new one
  (`2027.101.0` is above `2027.1.1`).

### Changed
- Release workflow templates, and this repo's own, mark full releases
  `--latest`, so an older tag that sorts higher can't keep the label.
- The weekly Docker image scan takes its image from the release marked latest,
  not from the highest-sorting tag.

### Fixed
- The checks no longer block help output such as `gh release create --help`.
  `--help` as another flag's value, or after a variable, is still checked as
  the command it is. *(A4)*

## [2026.12.29] — 2026-12-29

### Breaking
- **Installs without an exact version are blocked.** `npm install x`, `npx x`,
  `pip install x`, `curl … | sh`, `docker run image` and the same in a workflow,
  Dockerfile, compose file or manifest edit. Name the version, or install from
  the lockfile. System package managers and project files with loose versions
  ask you. *(A13, B10, B8)*
- **A force-push to a branch always asks.** *(A14)*

### Added
- **Dependency integrity audit** (`DEPENDENCY_AUDIT.md`), on every release and
  on "audit my dependencies": is everything pinned, is the lockfile honest, does
  the installed code match it, and did the publisher really release it.
- **Gitea 29.** `gt`, which replaces the archived `tea`, is mapped and checked
  like `gh`. The Gitea file says what works from which version (`permissions:`,
  OIDC, merge queue), and offers automatic deletion of merged branches,
  immutable releases and expiring tokens.
- **CI does each piece of work once** (`WORKFLOW_REFERENCE.md`, "Efficiency"):
  one run per commit, one build per job, cheapest check first, dependencies
  cached, nothing retested at release. Claude traces the scripts each step
  calls and applies it without being asked, to local builds too. An edit that
  adds a double trigger, a repeated command or an uncached install is blocked
  with the fix, and the weekly audit lists the ones you already have. *(B8)*
- **The check tests run on Windows in CI.** 249 new test cases.

### Fixed
- **The checks crashed on Windows** when the home, temp or plugin path held a
  backslash: git was blocked, and every other command went through unchecked.
  Windows and Git Bash paths to the plugin folder are recognised too.
- **A crashed check says so.** A command that isn't a git, forge or docker one
  still goes through, now with a visible "not checked" warning.
- **On your own forge, Claude can delete a merged branch again**, on your yes.
  The checks read the server from git's config; before, a gate file with no
  `Forge:` row turned the question into a block.
- **Gaps in the checks:** a fork could push to upstream's default branch;
  GitHub MCP file commits to the default branch and release edits skipped the
  release rules; a PR could open with findings still open; the shell could edit
  settings while the checks were declined; the documented macOS `HOST_IP`
  recipe was denied; `docker://` steps, workflow container images and
  composite actions weren't read.
- **Outdated advice:** Node 26 is the LTS line, requests and flask examples had
  known CVEs, Android's `EncryptedSharedPreferences` is deprecated (Tink now),
  and every action pin is current, CodeQL's past GHSA-r4rr-x8p7-qv2x.

### Changed
- **One command per step.** The ship procedure showed `gh pr merge
  --delete-branch` and then said to drop the flag, and gave the tag steps twice
  in two forms. It is now one path, 11KB shorter. Duplicated and contradictory
  rules are gone from ten other files, and a blocked install names the command
  to run instead.
- **The skill's own workflow-lint template ran twice on every PR push**, and
  repos copied it.
- **Release templates restore no npm or Gradle cache**, which could carry
  poisoned files into a published build.
- **A newer merge no longer cancels CI on the default branch**, which left the
  earlier commit impossible to release without a manual run.
- **The updater verifies the download** with `gh attestation verify`.

## [2026.12.19-2] — 2026-12-19

### Added
- **macOS platform files.** `SECURITY_MACOS.md` holds the macOS rules and
  examples: Developer ID signing with the Hardened Runtime, notarization and
  stapling, no "disable Gatekeeper" install steps, least-privilege
  entitlements, Keychain over `UserDefaults`, `SMAppService` and XPC caller
  checks, launchd, dylib hijacking, `osascript` injection, TCC, installers and
  signed updates. Gate 3 and audit mode load it when detection matches macOS,
  and `SKILL.md` §4.2 lists it with the other platforms.
- **`WORKFLOW_MACOS.md`, the macOS app template.** CI builds and tests with
  `xcodebuild` on `macos-latest`, leaving change detection and the release gate
  on Ubuntu (macOS minutes bill at 10×). The release imports the Developer ID
  certificate into a throwaway keychain, archives, verifies the signature and
  refuses `get-task-allow`, then notarizes the `.dmg`, fails unless the result
  is `Accepted`, staples it and attaches it. `WORKFLOW_REFERENCE.md`'s
  detection table has a macOS app row.
- **macOS in Gates 2 and 6.** Gate 6's platform table has a macOS column
  (runner, build, artifact, signing secrets, ship failure: ad-hoc signed, not
  notarized or not stapled), and its asset check runs `spctl --assess`. Gate 2's
  test-artifact table has a macOS host row: a macOS app built on any other
  host comes from CI.

- **Swift dependencies are audited and watched.** Gate 3's audit table runs
  `osv-scanner` over a committed `Package.resolved`, and `dependabot.yml`
  gets a `swift` entry, which covers Xcode-managed packages too.

### Fixed
- **Enforcement checks run on a copy synced from claude.ai again.** There
  `CLAUDE_PLUGIN_ROOT` is the plugin's top folder and the checks sit under
  `skills/dev-skills/checks/`, so the hooks found no checks file and blocked
  every git, gh and docker command. The hooks now try `checks/`, then
  `skills/dev-skills/checks/`. Proven in headless Claude Code 2.1.353 against
  the old hooks as a control; two new tests run the header on both layouts.

### Changed
- **An Xcode `MARKETING_VERSION` counts as strict semver** at Gate 1
  (`YYYY.MMDD.N`), since `CFBundleShortVersionString` takes integers only.

## [2026.12.19] — 2026-12-19

### Changed
- **The model is the user's choice, subagents included.** The subagent tier
  rule (Haiku for lookups, Sonnet for code, never above the session model) is
  gone; §5.2 now covers every model choice.
- **Date versions use the user's local date**, or the project's own version
  script, not UTC. When the two differ, Gate 1 says both and uses local, so an
  evening release west of UTC is no longer dated tomorrow.

### Fixed
- **Reference-file pass, per package.** Every CI template gains
  `workflow_dispatch:`, which its release gate's "Run workflow" fallback and
  pre-PR dev tags need. The Windows release's version check runs in bash, not
  PowerShell, and the template targets .NET 10 LTS (8 is past support) with
  `microsoft/setup-msbuild` for MSBuild. Python's test matrix drops 3.10
  (EOL). The npm fallback token is a granular token. Cosign signs after the
  scan gate, with a lowercased image name and an anchored identity.
- **Wrong commands in the docs.** `git tag <tag> <sha>` (not `git tag <sha>`),
  `v`-prefixed tags on Gitea and GitLab, re-tagging names the merge SHA, the
  ship diagram no longer checks out and pulls, `gh release delete` goes to
  the user, compose test stacks start and stop with their `-p` name, the
  Gradle task is `dependencyCheckAnalyze`, and the Gitea CI wait keeps
  waiting before any status exists.
- **Examples that taught the bug.** The "good" HTML join now escapes, the
  "good" SQL join limits users rather than joined rows, the Android signing
  example shows the real debug-signed case, `EncryptedSharedPreferences`
  (deprecated) gives way to Keystore and Tink, and a Windows `sc.exe` comment
  no longer breaks the line.
- **Contradictions.** Quality findings follow the finding lifecycle (a
  "technical debt" paragraph said otherwise); C2 says tag pushes, matching
  the check; the CI trigger advice no longer recommends `['**']`, which runs
  twice per PR.
- **Python and Node releases isolate their tokens.** Build, publish and
  GitHub release are separate jobs: `npm ci` and Python build backends run
  with read-only permissions, `dist/` or the packed tarball moves by
  artifact, and only the publish job holds `id-token: write`. Notes added for
  uv, Poetry, pnpm, Yarn 1 vs 2+, and GitHub Packages' `packages: write`.
- **Smaller fixes.** Trivy's misconfig option is `image-config-scanners` (a
  `trivy config .` step checks the Dockerfile and compose); Renovate's image
  path is `ghcr.io/renovatebot/renovate` and Gitea needs a
  `RENOVATE_ENDPOINT` variable; `glab release delete` takes `--yes`; a
  missing `package.json` version no longer reads as `"undefined"`. Version
  examples use date versions, and a few repeated pointers and history notes
  are cut.
- **Probe.** `gh repo view` gets the credential-stripped URL, and the skill's
  latest version ignores pre-release tags.
- **A runtime bumped mid-session is proven on the evidence line.** Gate 3 now
  prints the version in the same call as the test or build evidence, and
  restarts anything the session started on the old runtime, since a version
  manager install can stay off later calls' `PATH`.

## [2026.11.03] — 2026-11-03

### Fixed
- **The previous release's missing tag no longer deadlocks.** Gate 1 blocks
  until the previous version is tagged, but the tag check wanted the new
  release's gates first. A gate-file row `Retro tag: v<version>` (it asks
  you) now lets that one tag through, on either track, when the version is in
  `CHANGELOG.md` and isn't the one being released, and never for a forced
  tag or push, which could move a published tag. Gate 1 names the fix.
- **Permanent compose services aren't treated as test stacks.** A compose
  file under `/opt/docker/<name>/` (not `<name>-test/`), or one whose services
  carry `dev-skills.permanent`, starts without the test label, so the next
  session's leftover sweep never removes it. The denial for a compose file
  written in the same call now says to write it first.
- **Queued CI is not a pass.** SHIP step 2 and Gate 2 say only `success`
  passes; `queued`, `pending` and `waiting` block the merge, and a run still
  queued after a few minutes means checking the runner first.
  `FORGE_GITEA.md` gains API calls for a commit's runs and for runner status.

### Security
- **Compose host networking was under-checked.** The `network_mode: host`
  check looked only at the last service, and never ran for a
  `-p dev-skills-test-*` stack, so an unapproved host-network service could
  start. It now checks every service.

## [2026.10.30] — 2026-10-30

### Added
- **Self-hosted forges: Gitea, Forgejo and GitLab** (`FORGE_REFERENCE.md`,
  `FORGE_GITEA.md`, `FORGE_GITLAB.md`). The session-start probe reads the
  forge from `origin`. A repo off github.com runs a once-per-clone
  onboarding: it identifies the forge from its API, trusts a private CA for
  that host only, checks the `tea`/`glab` login without the token entering the
  conversation, finds the canonical repo when there's a mirror, proves a CI
  runner is online, handles runners with no internet (mirrored actions, local
  registries), and sets up the dependency watch. Every `gh` step maps to the
  forge's own command. Scope: a local session on the forge's network.
- **On a self-hosted forge, Claude runs tag pushes and ref deletions**, and
  the enforcement checks ask the user about each one in Claude Code's prompt
  (A6), in place of handing over the block. Gates before the tag are
  unchanged, and adding the gate file's `Forge:` row asks the user (B5).
- **Renovate as the dependency watch off GitHub** (`WORKFLOW_RENOVATE.md`):
  proof that it runs, a `renovate.json` (every ecosystem, SHA-pinned actions in
  `.gitea`/`.forgejo` workflows, majors held for approval, LTS lines,
  offline registries), the scheduled job for Gitea/Forgejo Actions and for
  GitLab, and bot token scopes. The alerts half is `osv-scanner` with an
  offline database at every Gate 3.
- **Contributor role for a folder in a shared repo** (`SCOPED_REPO.md`). For
  a monorepo where the user owns a folder and doesn't merge: the folder is
  the project (its README is the main page, and its changelog, version,
  `DESIGN.md`, security architecture and `CLAUDE.md` live there), gates run on
  the folder, and the open PR is the finish line. The checks deny merges,
  default-branch writes, tags and releases while the `Role:` row holds (A4),
  and ask before an edit outside the folder (new check B9).

### Changed
- **The enforcement checks read more forge writes**: `glab mr|release|api`,
  `tea pr|pulls|releases`, `curl`/`wget` writes to a forge REST API (GitHub,
  `/api/v1/repos/`, `/api/v4/projects/`), Gitea/Forgejo/GitLab MCP servers
  (the hook matcher now includes them), and workflows under `.gitea/` and
  `.forgejo/` (B8). Without Python, the fallback now also blocks `glab` and `tea`.
- `gh pr merge --delete-branch` is checked as a merge as well as a branch
  deletion, so a presented one also needs every merge gate.
- `scripts/validate.sh`: the `SESSION_START.md` ceiling is 31KB, for the
  probe's `forge` and `role` keys.

## [2026.10.23] — 2026-10-23

**Breaking:** release versions are now dates. A project still on semver
switches at its next release: its version jumps from, say, `2.4.1` to
`2026.10.23`, which still sorts above every earlier version. Nothing to do
beyond letting Gate 1 compute it.

### Changed
- **Gate 1 computes the version instead of asking** (`RELEASE_GATES.md`).
  It is the UTC date of the bump, `YYYY.MM.DD`; a second release that day is
  `-2`, then `-3`. Projects whose tooling requires strict semver (npm, Cargo,
  Python packaging, Docker `type=semver` tags) use `YYYY.MMDD.N`
  (`2026.1023.0`, `2026.1023.1`), because semver reads `-2` as a pre-release
  and rejects a leading zero.
- **Breaking changes move from the number to the changelog.** The
  MAJOR/MINOR/PATCH suggestion from commit types is gone; a `!` or
  `BREAKING CHANGE:` commit since the last tag puts a **Breaking** line at
  the top of the version's entry.
- The session-start probe's unfinished-release check, the dev-version check
  in `enforce.py` and `scripts/validate.sh` read the `-N` suffix.
- This repo moves from 2.52.2 to 2026.10.23.

### Security
- **Gate 3 checks the runtime itself** (`SECURITY_GATE.md`). Package audits
  never read the Node, PHP, Python or .NET version a project pins
  (`.nvmrc`, `engines`, `FROM node:`, `composer.json` `require.php`, …). A pin
  below its line's newest patch, with a security release in between, now
  carries that release's severity: a hard stop for the October 21, 2026 Node
  (CVE-2026-111497, Brotli RCE) and PHP (CVE-2026-109618/109619, "PHP2Shell"
  RCE) releases.
- **PHP coverage:** `composer audit` in the Gate 3 audit table, `composer
  show --all` for version lookups, and PHP command execution and
  user-supplied `include` paths in the flag-on-sight rules.
- **Templates and examples off vulnerable Node:** the Node.js release
  template pinned 22.14.0 and now pins 24.22.1 (newest patch of the newest
  settled LTS); the LTS example and the Docker examples in
  `QUALITY_REFERENCE.md` (Node 20, end of life) moved to 24.22.1.
- **Seven action pins bumped** to their current releases: `codeql.yml`
  (codeql-action v4.39.1) and the setup-java, setup-node, setup-python,
  codeql, gradle and pypi-publish pins in the workflow templates.

## [2.52.2] — 2026-10-11

**Cost advice checked against how prompt caching works** (Anthropic's prompt
caching guide and Claude Code's "How Claude Code uses prompt caching").
Loading the skill and its reference files was already cache-safe; four
pieces of advice were not, or were missing.

### Fixed
- **`SKILL.md` did not survive a compaction whole.** Claude Code re-attaches
  only the first 5,000 tokens of an invoked skill, about through Section 2,
  so the shortcut table, security rules, cost discipline and session-end
  trigger were dropped. A line near the top has the session read the file
  again once. The self-governance paragraph lost two sentences to pay for it.
- **`/mcp disable` was recommended mid-session** (`SESSION_START.md`, "MCP
  check"; `SKILL.md` §5.5). Removing a loaded server's tools makes the next
  turn re-read the whole conversation uncached. It is now recommended at
  session start, and later only with that cost stated. Overhead figures are
  labeled as billed at the cached rate.
- **`/effort` suggestions** (`SKILL.md` §5.3) are held to a task boundary on
  older models and on Bedrock, Vertex or a gateway, where a change re-reads
  the conversation. On current first-party models it is free, as before.
- **The token impact estimate** (`SESSION_END.md`) counts uncached re-reads,
  prices per-request overhead at the cached rate, and its header points at
  `/usage`'s `Prompt cache (main)` line for the real hit rate and misses.

### Changed
- **Workflow audits stop repeating when nothing changed** (a recorded
  lesson). Session start overwrote the gate file and with it the line
  recording the last workflow audit, so every release re-read all workflows
  and `WORKFLOW_REFERENCE.md`. That one line is now carried into the new file
  as `last audit:`, and the audit line records the commit it ran at
  (`SECURITY_GATE.md`), so Gate 3 can test it: same skill version, and no
  workflow file changed since that commit. Nothing else is carried over, and
  an untested line counts for nothing.
- **The session's scope is written in the user's words** (a recorded lesson):
  a quoted `Scope:` row in the gate file, when they state it
  (`SESSION_START.md`).

### Added
- **README, "Cost discipline":** what the prompt cache is, its lifetime per
  plan, and the `promptCacheTtl` setting for API-key and cloud sessions.
- **`CLAUDE.md` cost pass: a "Cache-safe" item**, so a later change can't
  add advice that breaks the cache without stating the cost.

## [2.52.1] — 2026-10-11

**Eight findings from a cost and logic pass over 2.52.0, and the mode
question's order.** Wording and placement only; no check changed.

### Fixed
- **`SKILL.md` said the mode is chosen "before any work begins"** while the
  next sentence let repo-free work go first. It now says work in the repo.
- **"Two checkpoints" against a "third stop"** (`AUTO_MODE.md`): the CI-built
  test artifact is one stop between the two checkpoints.
- **`SECURITY_GATE.md` still said nothing but fixed, waived or withdrawn
  clears a finding**, ahead of the scheduled case 2.52.0 added.
- **The 5xx guidance loaded only at Gate 6** (`SHIP_REFERENCE.md`), though a
  server error can hit a push or PR earlier. `AUTO_MODE.md`'s "When it stops"
  table has a row for it.
- **Nothing told a session to write the dev-banner note**
  (`WORKFLOW_DEVRELEASE.md`), so the first pre-release tag block was held
  once. `RELEASE_GATES.md` now names the VERSION row.
- **CodeQL skips Dependabot's branches** (`.github/workflows/codeql.yml`):
  its pushes get a read-only token that can't upload results. Its bumps are
  scanned on the default branch.
- **README re-reviewed against the skill.** The project standards table had
  no row for `DESIGN.md`; the semi-autonomous tag example still showed the old
  checkout-and-pull block instead of tagging the merge commit by SHA; a
  work-commit merge was described as "➖ N/A" instead of `➖ no publishing
  intent`; `enforce.py`'s size was understated. "What's new" now stops at
  2.46.0.

### Changed
- **The mode question lists semi-autonomous first** (`SESSION_START.md`,
  `SKILL.md`). Still asked every session, with both cost lines and neither
  option recommended or pre-selected.
- **`SKILL.md` §6 no longer repeats that a shell read truncates**; §2 says it
  for every reference file.

## [2.52.0] — 2026-10-11

**Every repo gets a security architecture section, and fourteen lessons
recorded by sessions in six repos on 6–8 October.**

### Added
- **Project standard 7: a "Security architecture" section in every repo**
  (`SKILL.md` §10, `STANDARDS_REFERENCE.md`). It is there for transparency:
  how the app was built with regard to security, and a dated line for every
  security issue fixed since. It is required, so Gate 3 writes it in a repo
  that has none, and checks that each security fix in the diff is reflected
  in it. Standard 1's encryption-at-rest statement now lives there. This
  repo's own section is in the README.
- **CodeQL on this repo** (`.github/workflows/codeql.yml`): the Python and the
  workflows are scanned on every push that changes either, and weekly. Until
  now `checks/enforce.py` had no static analysis in CI.
- **Pre-release tag blocks wait for the README dev banner** (`checks/enforce.py`,
  C2; `RELEASE_GATES.md`, Gate 1). A `-dev`, `-rc` or similar tag block is
  held until the VERSION row notes `banner ✅ …` or the user's
  `banner ➖ declined`, and adding the declined note asks the user (B5). The
  checks read the gate file, not the remote, so the note is what they see.
- **A "scheduled" state for a finding whose only fix is a tag move**
  (`SECURITY_GATE.md`). The tag block needs RELEASE ✅ and RELEASE needs no
  open finding, so such a finding could only be waived. It is now recorded as
  scheduled by the user and fixed in that release's tag block.
- **A third stop in semi-autonomous mode for a CI-built test artifact**
  (`AUTO_MODE.md`): the artifact can't exist at the commit approval, so the
  sequence pauses with the link before the merge.
- **What to do when the remote returns 5xx** (`SHIP_REFERENCE.md`): stop after
  two identical errors, and a diagnostic write is only the one approved.
- **The attestation fallback** for a `gh` with no working `attestation verify`
  (`SHIP_REFERENCE.md`, step 6).
- **A scanner added by the release is run over the full branch before Gate 5**
  (`SECURITY_GATE.md`): its PR scan hides alerts already in older code.

### Fixed
- **The check crashed on a git read after a `cd` it couldn't resolve**
  (`checks/enforce.py`, `read()`), which blocked the command with no cause
  named.
- **CI watched before a run existed** (`SHIP_REFERENCE.md`, `AUTO_MODE.md`):
  "no checks reported" straight after a push means not started, and
  `gh run list --commit` needs the full SHA.
- **The `claude_md` probe said `yes` for a line that loads the skill too
  late** (`SESSION_START.md`). It now answers `late` and offers the standard
  line.
- **A denied shell write to the gate file didn't say the rest of the chain
  was skipped** (`checks/enforce.py`). The message now does.
- **The 2.51.0 entry understated the gate-file allow**: it covers the gate
  file of the repo the session runs in or opened in, not only "the repo
  root's own".

### Changed
- **Work that writes nothing in the repo goes ahead before the session
  questions** (`SESSION_START.md`, `SKILL.md`): a mockup or notes in the
  scratchpad no longer waits on mode, enforcement and shell.
- **Reference files are read with the file reader** (`SKILL.md` §2): a shell
  `cat` of several is truncated and costs a second read.
- **`ENFORCEMENT.md` A6 says a draft release Claude created is still the
  user's to delete.**
- **This repo's `CLAUDE.md`** says what to do when Claude Code refuses a
  skill edit as self-modification.

## [2.51.0] — 2026-10-06

**Gate-file edits stop prompting, and the lessons recorded by sessions in
seven repos on 4–5 October.**

### Fixed
- **Routine gate-file edits no longer ask** (`checks/enforce.py`, B5). The
  check stayed silent on an Edit or Write that added no waiver, decline or
  approval, which left the decision to Claude Code's own edit prompt, so
  every row update asked. It now answers `allow` for the repo root's own gate
  file. A symlinked gate file, or one outside the repo root, is still left to
  Claude Code, and the lines that asked before still ask. Verified in
  headless Claude Code 2.1.291: the same edit is refused with the 2.50.0
  check and goes through with this one.
- **Shell writes to the gate file are denied with a pointer to Edit/Write**
  (B5). A routine `sed -i`, redirect or script write used to pass the check
  and then stop at Claude Code's Bash prompt. Reads, copies elsewhere and
  commands that only name the file still pass.
- **Code scanning read from the PR ref alone** (`SECURITY_GATE.md`,
  `SHIP_REFERENCE.md`): a PR-scoped query lists only new alerts, so `0 open`
  hid one already on the default branch. Gate 3 reads the default branch too
  and accounts for each alert by number; Gate 6 re-reads after the merge.
- **Test login shown without its password** (`DOCKER_TEST.md`): each run
  block ends by printing URL, user and password, and a file path or "run
  `cat`" in place of the password is a Gate 2 failure.
- **A12's deny text** no longer says to write the label "literally" while
  requiring `$CLAUDE_CODE_SESSION_ID`.
- **Weekly audit issue** (`scripts/audit-repos.py`): `@` inside a code span
  was written as `&#64;`, which GitHub shows as typed.
- `GATE_REFERENCE.md` pointed at a "Dev releases" section that moved to
  `WORKFLOW_DEVRELEASE.md` in 2.43.0.

### Added
- **Loaded mid-session** (`SESSION_START.md`, `SKILL.md` §6): nothing is
  skipped, `Start:` is the merge base, and containers already running are
  checked against A1 and A12 before any git write. `SESSION_START.md` is read
  with the file reader, since a shell read truncated it.
- **"When it stops" rows** (`AUTO_MODE.md`): Claude Code's own permission
  check refusing a merge or push; a CI job that never ran; a check that can't
  be re-run.
- **Shortcut row and triggers** (`SKILL.md`): "dev branch", "so I can test"
  and "testing build" ask once: branch only, or a dev pre-release build; design-audit phrases load the skill.
- **Design audits that lead to a redesign** start from the product's
  identity, not from the tell table (`DESIGN_REFERENCE.md`).
- **Run blocks** (`SHELL_REFERENCE.md`): a bounced reply is fixed in one pass
  and carries only the blocks still owed; nothing optional rides with the tag
  block; a block
  for the Claude Code terminal is one line, run from `!` shell mode.
- **A test artifact before the PR** comes from `workflow_dispatch` on the
  branch (`GATE_REFERENCE.md`, Gate 2).
- **A test container the user asks to keep** stays, recorded with its removal
  command (`DOCKER_TEST.md`, `SESSION_END.md`, `SESSION_START.md`).
- `gh pr edit` failing silently: read the PR back, REST fallback
  (`RELEASE_GATES.md`, Gate 5).
- CI cost statements read the workflows' `on:` triggers first (`SKILL.md`
  §5.1).

### Changed
- The `CLAUDE.md` line offered to repos now says to load the skill **at
  session start**, not before a commit: the earlier wording loaded it hours
  into a session.

## [2.50.0] — 2026-10-04

**Repos tell sessions to load the skill.** A v2.49.0 tag was pushed before its
PR merged, in a session that hadn't loaded dev-skills, so Gate 6's merge check
never ran. The release workflow's guard caught it.

### Added
- **`claude_md` probe key** (`SESSION_START.md`): when the repo's `CLAUDE.md`
  doesn't mention dev-skills, the first commit approval offers to add a line
  telling sessions to load the skill before any commit, push, merge or
  release. A decline is kept in local git config
  (`dev-skills.claudemd declined`) and not offered again.

## [2.49.0] — 2026-10-04

**A design standard, from a cert-generator lesson.** UI work no longer falls
back to model defaults that make every app look alike.

### Added
- **`DESIGN_REFERENCE.md`**, loaded only for UI projects: a `DESIGN.md` in
  the [Google Labs format](https://github.com/google-labs-code/design.md),
  covering identity, shape before colour, tokens with states and themes as
  variants, and a Never list. Linted with the pinned `@google/design.md@0.4.0`,
  whose contrast rule covers every declared pair. Generic tells are a
  detection list (first- and second-order), not a ban list. The section also
  has building rules, a screenshot loop and an audit for existing apps.
- **Standard 6** (`SKILL.md` §10, `STANDARDS_REFERENCE.md`): UI projects keep
  a `DESIGN.md`, read before any UI file is edited.

### Changed
- **The visual pass** (`GATE_REFERENCE.md`, Gate 2) compares touched screens
  against `DESIGN.md`, blocks raw colours and unchosen tells in changed UI
  files, and runs `lint` when the tokens change. The DOCS gate checks that
  `DESIGN.md` describes a changed look.

## [2.48.0] — 2026-10-03

**The 3 October workflow audit's five skill items, and a lesson from
cert-generator.** Generated workflows now pass the docs-only rule on day one,
and the weekly audit issue is a work queue.

### Changed
- **Every template's CI gets the docs-only skip** (`WORKFLOW_*.md`): each
  build, test and lint job carries `needs: changes` and a fail-closed `if:`,
  and each CI carries the `changes` job itself, so every template still
  passes actionlint as a standalone workflow. Home Assistant's validation
  job stays ungated, since HACS reads the README.
- **The `changes` job runs `scripts/ci-changes.sh`** (`WORKFLOW_REFERENCE.md`,
  Reliability), so the docs pattern is shellchecked and runs locally. The
  rule now says which jobs it covers (build, test and lint of the project's
  code; not docs or metadata checks, hacs, hassfest, dependency review,
  CodeQL or actionlint) and when workflow-level `paths-ignore` passes (it
  covers all the docs, and nothing requires the skipped checks).
- **One severity scale** (`checks/enforce.py`, `scripts/audit-repos.py`):
  B8's findings carry `WORKFLOW_REFERENCE.md`'s severity instead of Critical
  for every denial and High for every ask. A checkout keeping its credential
  is High, a first-party action on a version tag Low, on a branch High, and
  `./gradlew` before wrapper validation Medium. B8 still denies and asks
  exactly as before. A test fails if the reference's scale drifts from B8's.
- **The weekly audit issue is a checklist per repo**, worst repo first and
  worst finding first, and names the judgment rules it can't check
  (Dependabot, concurrency, docs-only CI among them).
- **Report-only steps may drop `-e`** (`WORKFLOW_REFERENCE.md`, Reliability):
  a scheduled audit that writes to the job summary uses `set -uo pipefail`
  under a comment saying it never fails, and isn't a Medium finding.

### Fixed
- **A failed `changes` job skipped every build and test** (`WORKFLOW_REFERENCE.md`):
  `if: needs.changes.outputs.code == 'true'` skips when `changes` fails, and
  a skipped job reads as passing. The condition is now
  `!cancelled() && code != 'false'`, so a failure runs everything.
- **A matrix job skipped at job level never reported its required checks**:
  it reports under its bare name, so `test (os, version)` never arrives.
  Matrix jobs now skip by step.
- **The session banner's release-notes link pointed at v2.45.2**
  (`SESSION_START.md`).

### Added
- **README banner for the current dev build** (`WORKFLOW_DEVRELEASE.md`):
  required for any project that publishes pre-releases. A `workflow_run`
  workflow on the default branch renders the newest pre-release ahead of
  the latest stable one as an SVG, force-pushed to an unprotected orphan
  branch the README embeds; it is empty when no dev build is ahead.
  Recorded as a lesson in cert-generator.
- **Build provenance for `dev-skills.skill`** (`.github/workflows/release.yml`):
  each release attests the bundle with `actions/attest-build-provenance`, so
  `gh attestation verify dev-skills.skill --repo darthrater78/claude-vibe-skills`
  proves it was built from the tagged commit (README, Install).

### Removed
- **`WORKFLOW_REFERENCE.md`'s "Validate the generated workflow" list**, which
  repeated the review checklist; the step now points at the checklist.

## [2.47.0] — 2026-10-02

**A docs-only change never gets a full CI run.** 2.46.0 made it a Medium
audit finding and a heads-up before pushing; it is now a rule.

### Changed
- **`SKILL.md` §5.1**: before pushing a docs-only change, Claude checks that
  CI skips its build and test jobs for it. If it wouldn't, it doesn't push:
  the workflow is fixed first, or the docs ride the next code push. Only the
  user, told the cost, can say push anyway. Gate 4 points at it.
- **`WORKFLOW_REFERENCE.md`**: build or test jobs that run on a docs-only
  change are a ⚠️ High audit finding (a job that reads the docs may still
  run). Job-level change detection is required in generated workflows, with
  a ready `changes` job that fails closed: an unknown or missing base
  (new branch, force-push) runs everything.

### Fixed
- **A `!`-prefixed run block escaped the reply checks** (C2, C3,
  `checks/enforce.py`): `! git push …` (Claude Code's run-in-session prefix)
  wasn't recognized as a git write, so an unlabeled block with it was never
  gated. The checks now drop a leading `!` before reading a block (3 tests).

### Added
- **`.claude/agents/skill-pass.md`**: a read-only Sonnet subagent that runs
  the `CLAUDE.md` cost and logic pass and reports findings.

## [2.46.1] — 2026-10-02

**Cost and logic pass over 2.46.0.** No behavior changes; about 3.9KB less
across the gate files.

### Changed
- **`GATE_REFERENCE.md`**: removed the load-trigger table (every trigger is
  already stated in `SKILL.md` or where the file is pointed at) and the
  repeated where-each-gate-lives paragraphs; Gate 3's stub is one line.
- **`SECURITY_GATE.md`, `SHIP_REFERENCE.md`, `AUTO_MODE.md`,
  `RELEASE_GATES.md` headers**: dropped the gate maps and why-a-separate-file
  justifications that `SKILL.md` §2 already covers.
- **`SKILL.md`**: dropped §5.8's restatement of "presenting is performing",
  the Docker-login detail in the BUILD row (`DOCKER_TEST.md` owns it), the
  compaction trigger repeated in §5.9, and shortened the auto-mode bullet.

## [2.46.0] — 2026-10-02

**The Sonnet ceiling is gone.** The session model is your choice: no
session-start model question, no `Model:` row, no block on Opus or Fable.
The savings come from how the session is worked (bounded output, minimal
context, fewer turns) and from the skill loading less. Also in this release:
the ten lessons other sessions recorded, a required cost and logic pass on
every skill change, and Gates 1 and 5 move out of `GATE_REFERENCE.md`.

### Changed
- **Model choice** (`SKILL.md` §5, §5.2, §5.4, `SESSION_START.md`,
  `SESSION_END.md`): the ceiling, its question and its gate-file row are
  removed. Subagents still use the cheapest model that fits the task.
- **Gates 1 and 5 moved to `RELEASE_GATES.md`**, loaded on the release track
  only. A work-commit merge that runs Gates 2 and 4 no longer carries ~9KB of
  release-only gates. `GATE_REFERENCE.md` keeps Gates 2 and 4 and the
  re-derivation.
- **Lessons are cleared after every review** (`LESSONS_REFERENCE.md`): a
  lesson not acted on is dropped, not carried to the next session.
- **Docker test login: one per session** (`DOCKER_TEST.md`, A4 denial text):
  the username is `tester` and the password is generated once per session in
  the scratchpad, so a rebuild no longer hands you a new login.
- **Termux clones go to `~/<repo>`** (`SHELL_REFERENCE.md`), not shared storage.
- **CI change detection** (`WORKFLOW_REFERENCE.md`): job-level change
  detection replaces the workflow-level `paths-ignore` advice, which left
  required checks pending forever on docs-only PRs. The audit flags heavy
  jobs with no change detection (Medium), and Gate 4 says before pushing a
  docs-only fix whether CI will re-run in full.

### Added
- **Cost and logic pass** (`CLAUDE.md`, `CONTRIBUTING.md`, PR template):
  every skill change is checked for contradictions, redundancy, unneeded
  prose and the right load trigger before release.
- **TLS 1.2 floor** (`SECURITY_REFERENCE.md`, Gate 3 High list): every TLS
  context sets a minimum protocol version.
- **UI visual pass** (Gate 2) before commit approval: an automated overflow
  check at four widths in both themes, and a look at each touched screen.
- **README visuals and walkthroughs** (Gate 4, item 7): retake changed
  screenshots before the release PR, pixel-diff regenerated images against
  HEAD so anti-aliasing noise isn't committed.
- **Scope growth after checkpoint 1 re-runs build, visual pass and docs**,
  not only tests (`AUTO_MODE.md`).
- **Trivy from its container** (`SECURITY_GATE.md`): a user-owned cache
  folder and `docker save` tarball, and scan comparison keyed on CVE +
  package + path.
- **PR edits use `gh api -X PATCH`** (`SHELL_REFERENCE.md`): `gh pr edit`
  fails on older `gh`.
- **A12 denial text** says the label must be written literally on each
  command; the check can't expand a shell variable.

## [2.45.2] — 2026-09-28

**Shell commands that name the gate file stop asking for permission.** Four
earlier fixes (2.39.0, 2.39.1, 2.40.0, 2.45.0) relaxed edits made with
Edit/Write. The shell check still asked whenever a command contained
`dev-skills-gates.md` and anything write-like (`>`, `python3`, `cp`, `rm`,
`install`), which caught the session-start probe, `git add`, ignore entries
and routine row updates. Replayed through the checks, 188 commands from past
sessions asked; 13 do now, most of them real waiver or settings writes.
Also in this release: open Medium and Low findings stop blocking work
commits, docs-only merges can skip the test artifact with your OK, the
session-start probe stops reporting `ERROR` on repos with no tags, and the
README's install section is rewritten.

### Changed
- **B5, shell commands on the gate file** (`checks/enforce.py`,
  `ENFORCEMENT.md`): they follow the same rule as an Edit. A command asks only
  when it deletes the file (`rm`, `git rm` without `--cached`,
  `Remove-Item`), or when it writes the file and carries a waiver clause,
  `Hook enforcement: declined` or `Host network: … approved`. It also asks
  when the command writes the file from text it doesn't show (`cp`/`mv` onto
  it, `git checkout` of it, a redirect from `cat <file>`, `base64 -d`,
  `git show` or escape codes) or empties it, since those can't be checked for
  waivers. Settings files and the installed checks folder still ask on any
  shell write. Scripts that copy another file's text into it remain a known
  gap (`ENFORCEMENT.md`, "What they can't catch").
- **The session-end checkpoint procedure moved to `SESSION_END.md`**, which
  already loads at that moment. `SKILL.md` keeps the trigger and the
  never-wind-down-silently rule, and is about 1.7KB smaller on every turn.
- **A docs-only merge can skip the test artifact** (A4, B5,
  `GATE_REFERENCE.md` Gate 2, `ENFORCEMENT.md`). In a repo that builds a
  Docker image, `.exe` or `.apk`, every merge needed a handoff and a
  `test artifact:` line, even one that only changed README screenshots. On
  `Track: work commit`, `test artifact: n/a — no app code changed` under
  BUILD now stands in for both. Adding that line asks you, like a waiver, and
  the release track refuses it.
- **Install covers every surface.** It explains how to install one way only
  (a hand-installed copy and a synced one can both load), when to install by
  hand (CLI sessions that don't sync, such as ones using an API key, Bedrock
  or Vertex), the Python 3 and Git Bash requirement for the checks, a
  PowerShell hand install, and `CLAUDE_CONFIG_DIR`.
- **Synced copies enforce like hand-installed ones, tested.** On Claude Code
  2.1.284 a copy synced from claude.ai registered its 3 hooks and ran the
  checks, the same as a hand-installed copy. The limits Claude Code puts on
  synced skills (no `!` commands, `@` attachments or placeholder substitution
  in the skill's text) don't touch anything this skill uses. The README says
  so, and `ENFORCEMENT.md` records the test and that Claude Code's own hook
  error calls `CLAUDE_PLUGIN_ROOT` available for skill hooks.
- **"What's new" lists the last few releases only**, not every release back
  to 2.12. The CHANGELOG has the rest.

### Tests
- 10 new B5 cases and 4 changed: routine `sed`, heredoc and PowerShell writes
  pass; the probe and ignore entries pass; waivers, declines, host-network
  approvals and deletes written from the shell still ask.
- 7 new A4 cases: a commit or feature-branch push passes with only Medium/Low
  open; a High, `10 Critical`, a PR, a merge or a push to master does not.
- 5 new cases for `test artifact: n/a — no app code changed`: a work-commit
  merge passes with it and not without it, a release merge is refused, a
  release-track commit isn't, and adding the line asks.
- 12 new B5 cases for text the command doesn't show: copies, restores,
  decoded or escaped text and emptying ask; heredoc rows, backups, piped
  reads and commit messages naming the file pass.

### Fixed
- **Gate 2 covers artifacts `gh run download` refuses** (`GATE_REFERENCE.md`).
  An artifact uploaded with `archive: false` can fail with "path traversal";
  the handover gives the `gh api …/artifacts/<id>/zip` download and a digest
  check instead.
- **A ship check that didn't run is not ✅** (`SHIP_REFERENCE.md` step 6). A
  missing tool, or one that printed help instead of a result (older `gh` has
  no `attestation`), is reported as what was and wasn't checked.
- **The session-start probe no longer reports `ERROR` for a repo with no
  tags** (`SESSION_START.md`). With `pipefail`, a `grep` with nothing to read
  failed the whole line, so a new repo looked like a failed remote query.
  `latest_tag` now prints `none`, `untagged` handles a changelog with no
  version headings, and `ERROR` means only that the remote query failed.
- **Open Medium and Low findings no longer block a work commit** (A4,
  `ENFORCEMENT.md`, `SECURITY_GATE.md`, `SKILL.md` §2). The docs always said
  they don't, but the check needed SECURITY ✅ or ➖ for every commit, and ✅
  needs `0 open`, so one open Low blocked saving unrelated work. A commit, PR
  branch update or push to a non-default branch now also passes with
  `🔒 SECURITY   ⏳ open — 0 Critical, 0 High, …`. PRs, merges and releases
  still need `✅ 0 open`.
- Stale README text: command blocks no longer "start with the right `cd`",
  the build handoff and the two tracks referred to a hook you had to
  install (the checks turn on by themselves since 2.37.0), and the
  semi-autonomous merge row had CI on the merge commit checked before the
  merge.
- The README's "What's inside" table lists `checks/enforce.py`, and "For
  maintainers" covers `validate.yml` and `audit-repos.yml`.

## [2.45.0] — 2026-09-27

**Repos nobody is working in get audited too, and a dev version can't reach
the default branch.** Until now every workflow check ran only when a Claude
session opened the repo. Also in this release: follow-ups from the 2.44 workflow
audit, and a fix for gate-file edits that kept asking for approval.

### Added
- **Weekly audit of every repo's workflows** (`audit-repos.yml`,
  `scripts/audit-repos.py`). It reads each repo's workflows on its default
  branch, applies the rules the workflow-edit check (B8) applies, and keeps one
  "Weekly workflow audit" issue in this repo up to date. It closes the issue when
  the findings reach zero. It writes nothing to the audited repos:
  `GITHUB_TOKEN` writes the issue and reads public repos, and an optional
  read-only `AUDIT_TOKEN` secret adds private ones. Only rules a script can
  prove from the file run there. The judgment rules stay with Gate 3.
- **No dev version reaches the default branch.** A push, merge or `gh api`
  merge onto the default branch is denied while the working tree declares a
  pre-release version (`-dev`, `-alpha`, `-beta`, `-rc`, `-pre`, `-preview`,
  `-SNAPSHOT`, PEP 440 `.devN`/`aN`/`bN`/`rcN`). The check reads `VERSION`,
  `package.json`, `pyproject.toml`, `Cargo.toml`, the Gradle `versionName`,
  Home Assistant `manifest.json` and the newest `CHANGELOG.md` heading. Presented
  blocks are checked the same way. Dev tags from feature branches work as
  before.
- **Every job that runs `./gradlew` must validate the wrapper first.** The
  workflow-edit check asks when a job runs `./gradlew` with no
  `gradle/actions/wrapper-validation`, or `setup-gradle` has
  `validate-wrappers: false`. Validating in another job doesn't count, since
  each job runs on its own runner. The checklist says the same, and the
  Android template shows the validation-only step for jobs that cache with
  `setup-java`.
- **Session start flags a default branch that isn't `main` or `master`**,
  since every release gate trusts it.

### Changed
- **The checklist names hassfest as not exempt.** `hacs/action` is the only
  action allowed on a branch ref. hassfest is SHA-pinned to master's head.

### Fixed
- **Gate-file edits no longer re-ask for waivers you already approved.** The
  waiver check compared whole lines. So any update to a SECURITY or Standards
  row that mentioned a waiver, and any mention like "fix or waive", asked
  again. It now compares only the waiver clause itself, so adding or widening
  a waiver still asks.
- 26 new test cases, 319 in all. Each of the 14 cases for the new or fixed
  behavior fails against the 2.44.1 checks.

## [2.44.1] — 2026-09-27

**The security gate on 2.44.0 found three more ways around the git checks, and
this closes them.** None was Critical or High. Each was a git write that
skipped its gate.

### Fixed
- **Git aliases no longer hide a git write.** `git -c alias.ci=commit ci` and
  an alias defined in git config were never expanded, so every git check could
  be bypassed with a new name. The checks now expand aliases from `-c`,
  `~/.gitconfig`, `~/.config/git/config` and the repo's `.git/config`,
  including shell (`!`) aliases and aliases of aliases. An alias that shadows
  a git command is ignored, as git itself ignores it. This widens what the
  checks read, and `ENFORCEMENT.md` now says so. The system config and
  `include.path` files are listed under what the checks can't catch.
- **`git pull` of another branch needs the gate `git merge` needs.** Pulling
  `origin master` into a feature branch writes a merge commit. Pulling your own
  branch, `--ff-only` and `--rebase` still pass.
- **`gh pr update-branch` is gated like its API and MCP forms**, which 2.44.0
  covered and this missed.
- An alias whose text can't be parsed needs every gate a merge needs, rather
  than passing.
- 19 new test cases, 293 in all. Each of the 8 deny cases for the three
  findings fails against the 2.44.0 checks.

### Changed
- The `gh api` classifier is its own function (`classify_gh`: 62 → 35 lines).

## [2.44.0] — 2026-09-27

**The enforcement checks close five ways to merge, commit or publish without
a gate, and the skill stops charging for work it already did.** A cost and
logic review found GitHub writes the checks never saw, and instructions that
had Claude reload the same reference file before every gate and every command
block.

### Added
- **The checks now cover every git and GitHub write that bypassed them.**
  - GitHub MCP `enable_pr_auto_merge` needs everything a merge needs. Before, it
    scheduled a merge to the default branch with no gate checked, then or later.
  - GitHub MCP `update_pull_request_branch` needs SECURITY, like any commit on a branch.
  - `gh release edit` and `gh release upload` change a published release, so
    they need gates 1–5 and are denied on the work-commit track.
  - `gh repo sync <repo>` writes that repo's default branch.
  - `gh api` writes to `/merges`, `/pulls`, `/pulls/N/update-branch` and
    `/contents/` (a contents write with no `branch` lands on the default branch).
  - `git merge`, `cherry-pick`, `revert` and `am` write commits without
    `git commit`, so they carry its gate. `--ff-only`, `--no-commit`,
    `--squash` and `--abort` pass.
  26 new test cases, 274 in all.
- **A `Start:` row in the gate file**, from a new `head` key in the session
  probe. The session-end checkpoint diffed against a `<start-commit>` that
  nothing recorded, so after a compaction "were files modified this session?"
  had no reliable answer.

### Fixed
- **The reply-fix limit is per reply on every Claude Code version.** The count
  was keyed on `prompt_id`, which Claude Code sends only from 2.1.196. On
  older versions it counted for the whole session, so after two send-backs
  every later violation went through with only a warning. The count now starts
  over whenever a reply's first stop arrives (`stop_hook_active` false).
- **The cost model matches current pricing and caching.** "Opus ~3x Sonnet" is
  2x for Opus 5.5 against Sonnet 5, and Fable 5.1 is 5x. The resent history is
  cached at about a tenth of the input price or less, so §5 now ranks model,
  output, new context and turns, and the semi-autonomous mode's cost line no
  longer says each command resends the whole conversation at full price.
- Stale text: `ENFORCEMENT.md`'s size (19KB, not 12KB) and the status marker's path.

### Changed
- **Reference files load once per session.** "Before running any gate, read
  its reference file" and "before composing any command block, load
  `SHELL_REFERENCE.md`" meant a release read `GATE_REFERENCE.md` (26KB) up to
  four times and `SHELL_REFERENCE.md` (17KB) once per block. Each read added
  another full copy to the context. A file stays in context once read and is
  re-read only after a compaction. The rule that no gate runs from memory is
  unchanged.
- **SKILL.md is smaller despite the new rules** (loaded body 42.5KB → 41.2KB,
  ceiling 41 → 40). The handoff storage and command, the handoff and
  token-estimate formats, and the usage-limit prompt moved to a new
  `SESSION_END.md`, which loads only when one of them is due. Their triggers
  stay in SKILL.md. Five shortcut rows that restated §1 and §5.8 are folded
  into two. No rule was removed: `scripts/rule-phrases.txt` swaps the two
  "read before every …" phrases for their read-once wording and adds
  "Reference files load once per session".
- **The PreToolUse check starts only for GitHub MCP tools**, not every MCP
  call. It only ever checked GitHub tools, so nothing is lost.
- **The probe reads the default branch locally** (`origin/HEAD`) and falls
  back to `git remote show origin` only when that's missing, which saves a
  network round trip at session start.

## [2.43.0] — 2026-09-27

**The templates are linted and their pins checked in CI, and the workflow
reference is 10KB smaller.** Dependabot keeps `.github/workflows/` current, but
it can't see the template pins inside Markdown, which is how the 2.41.0
`setup-gradle` pin that never existed reached users.

### Added
- **A weekly pin check** (`scripts/check-pins.py`, `.github/workflows/check-pins.yml`).
  Every SHA-pinned action in the repo, templates included, must resolve with
  `git ls-remote` to the tag its comment names (the peeled commit for an
  annotated tag). A branch pin with no tag, like hassfest's, must at least be
  a commit that exists. A mismatch, a missing tag or commit, or a pin with no
  version comment fails the run. A newer stable release is a warning, not a
  failure. It also runs on any pull request that touches a pin. Tested against
  the old `setup-gradle` pin, a nonexistent tag, a missing comment, a
  nonexistent commit and an outdated `checkout`.
- **actionlint runs on every template** (`lint-workflows.yml`).
  `audit-workflows.py --extract DIR` writes each full template workflow out
  as a `.yml` file, and the lint job runs actionlint, with shellcheck, over
  them. It also triggers on changes to `WORKFLOW_*.md`. The templates stay in
  Markdown, since that's what Claude loads.

### Fixed
- **A missing `VERSION` file failed the Docker, Linux and Scripts releases
  without saying why.** `version="$(cat VERSION 2>/dev/null | tr ...)"` fails
  under `set -euo pipefail` when the file is missing, so the job exited before
  its "No VERSION file found" error. It now reads the file with a redirect and
  `|| true`, which reaches the error. Found by the new template lint
  (shellcheck SC2002).

### Changed
- **Dependabot and dev releases have their own files.** `WORKFLOW_DEPENDABOT.md`
  holds the Dependabot config and the manual pin refresh. `WORKFLOW_DEVRELEASE.md`
  holds dev (pre-)releases and Cosign signing. Each loads only when its topic
  comes up, so `WORKFLOW_REFERENCE.md` drops from ~44KB to ~34KB and its
  ceiling from 44 to 36. The template best practices stay, because the
  checklist and `SHIP_REFERENCE.md` point into them.

## [2.42.1] — 2026-09-27

**Two gaps found by checking 2.42.0 against the 2026-09-26 portfolio audit.**

### Fixed
- **The Cosign signing snippet put `${{ github.repository }}` inside a `run:`
  script** (`WORKFLOW_REFERENCE.md`), which the checklist rates Critical and
  the workflow-edit check denies, so copying it into a workflow was blocked by
  the skill's own hook. It now reads the runner's `$GITHUB_REPOSITORY`.
- **A repo with no `dependabot.yml` passed the workflow audit.** Dependabot was
  only recommended when Claude created a workflow, so the six audited repos
  without one, and one covering only `github-actions`, passed Gate 3. The
  audit's missing-workflows step now reports a missing file, or one missing an
  ecosystem the repo uses, as a Medium finding rather than an offer.

### Changed
- **`scripts/audit-workflows.py` checks snippets too.** Every YAML fragment in
  the `WORKFLOW_*.md` files, `WORKFLOW_REFERENCE.md` included, is checked for
  `${{ }}` inside `run:`. A fragment that shows the wrong way on purpose opens
  with `# bad` and is skipped. Proven to fail on the old Cosign snippet.

## [2.42.0] — 2026-09-27

**Workflows that already exist get audited too.** 2.41.0 checked workflows as
Claude writes them. A workflow written before the skill, inherited from a fork
or audited under an older checklist was never looked at again.

### Added
- **Gate 3 audits every workflow** (`SECURITY_GATE.md`, "Workflow audit"). Any
  repo with `.github/workflows/` gets the full `WORKFLOW_REFERENCE.md`
  checklist on every file, not only the ones the diff touched, and the gate
  file records the skill version it audited against
  (`workflows: audited 3 against skill 2.42.0 — 0 open`). The next Gate 3
  re-audits everything when that line is missing, names an older skill or a
  workflow changed since. Findings in old workflows are ordinary Gate 3
  findings: "it predates this change" is not a terminal state.
- **Forks start with their workflows unaudited** (`SESSION_START.md`, step
  1a). Upstream wrote them, and enabling Actions runs them with the fork's
  secrets, so the banner says so and the first Gate 3 audits them all.
- **Four checklist rules** (`WORKFLOW_REFERENCE.md`): a secret written to disk
  before a dependency install is Critical, since every package's install
  scripts can read it. A missing `permissions:` block and a first-party
  action on a branch ref are High. A Gradle build with no wrapper validation
  is Medium. A release workflow that runs the project's full validation
  itself, with a comment saying so, is exempt from the CI-passed gate (this
  repo's `release.yml` is the example).
- **Supply-chain guards in the missing-workflows report**: dependency review,
  CodeQL, secret scanning (push protection or gitleaks), and build provenance
  (attestation, SHA-256 and an SBOM). They are offers, not findings. The
  user's answer goes on the evidence line, so a declined guard is a decision
  on the record instead of a finding that blocks every release. Each guard
  comes with a plain-language line to say to the user and a recommendation
  based on the repo's code, and a guard that doesn't apply is said in one
  line instead of offered.
- **This repo audits its own workflows on every push** (`scripts/audit-workflows.py`,
  run by `validate.sh`). It applies the workflow-edit check's rules to the three
  repo workflows and all 19 template workflows, so CI fails if the reference
  repo or a template drifts from the checklist.
- **`WORKFLOW_HYBRID.md`**: a CI and release template for Capacitor/Ionic apps.
  It runs `npm ci`, the web build and `cap sync android`, then decodes the
  keystore to `$RUNNER_TEMP`, builds the signed APK and deletes the keystore
  in an `if: always()` step. Detection checks for it before Android, because a
  Capacitor project also has an `android/` Gradle project.

- **Trivy image scanning for Docker projects** (`WORKFLOW_DOCKER.md`), and
  only there: projects that don't ship an image are already covered by their
  ecosystem audit, Dependabot and dependency review. CI scans the built image
  and reports without failing, since a base-image CVE isn't the PR's doing.
  A weekly scheduled workflow rescans the newest published release and uploads
  SARIF, catching CVEs published after release. The release pushes by digest, scans that exact
  digest twice (a SARIF report for the Security tab, then a table run that
  gates), and only then tags it, so an image that fails is never published
  under a version. `trivy-action` is pinned by SHA (v0.36.0) and the Trivy
  binary by version (v0.74.0), since the action's tags were hijacked in an
  early-2026 supply-chain attack. `trivy.yaml` fails on fixable HIGH and
  CRITICAL findings in the image's OS packages, and `.trivyignore.yaml`
  accepts one finding at a time with a reason and an `expired_at` date. Both
  were verified against the real v0.74.0 binary. Gate 3 runs the same scan
  locally on the test image, and the checklist rates a version tag on an
  unscanned image High.

### Changed
- **The Home Assistant template's commented-out hassfest step is pinned**,
  not `@master`. hassfest has no release tags, so it pins master's head with
  the `ls-remote` command to refresh it. `hacs/action` is still the one
  documented unpinned exception.

## [2.41.0] — 2026-09-27

**The workflow templates are fixed and re-checked, the skill's own workflows
now follow its rules, and a new check stops Claude writing a workflow that
breaks the rules a line of YAML can prove.** Found by a workflow audit of 26
repos built with the skill.

### Added
- **Workflow edits are checked as they're written** (`ENFORCEMENT.md` B8,
  `checks/enforce.py`). A Write or Edit to `.github/workflows/*.yml` is denied
  when it adds an action not pinned to a commit SHA (a version tag or a branch
  like `@main`; `hacs/action` stays the documented exception), a `${{ }}`
  inside a `run:` script, or a checkout without `persist-credentials`. It asks
  you when it drops the `permissions:` block or adds a job with no
  `timeout-minutes`. Only what an edit adds counts, so fixing one thing in an
  old workflow isn't blocked by the rest. 22 new test cases.
- **This repo lints its own workflows** (`.github/workflows/lint-workflows.yml`):
  actionlint 1.7.12, checksum-verified, built from the skill's template.

### Fixed
- **The Android template's `setup-gradle` pin didn't exist.**
  `ac638b010cf753c3…` matched the real v4.4.1 commit (`ac638b010cf58a27…`) in
  its first nine characters only, so every workflow built from the template
  failed to resolve the action. It now pins v6.3.0 by its verified SHA with
  `cache-provider: basic` (the MIT-licensed provider; v6's default is a
  proprietary one, free only on public repos). The step's comment notes that
  it also validates the Gradle wrapper jar.
- **Templates put `${{ }}` inside `run:` scripts**, which the checklist rates
  Critical: the APK path in the Android release, and the repository name in
  the Windows and Scripts releases. The APK path now goes through `env:`, and
  the repository name comes from the runner's own `$GITHUB_REPOSITORY`.
- **Every template's release `gate` job had no `timeout-minutes`** (Android,
  Docker, Home Assistant, Linux, Node.js, Python, Scripts, Windows). Its CI
  wait loop gives up after 30 minutes; the job now has a 35-minute backstop.
- **The workflow-linting template** had no top-level `permissions:`,
  concurrency group or timeout, and its checkout kept the credential.
- **Template pins brought current**, each resolved against its tag with
  `git ls-remote`: `setup-java` v4.7.1 → v6.0.1, `docker/build-push-action`
  v7.3.0 → v7.4.0, `docker/setup-buildx-action` v4.3.0 → v4.4.1. The Android
  release's asset check now runs with `set -euo pipefail`.
- **This repo's workflows now follow the skill's rules.** `validate.yml` has
  `permissions: contents: read`. Every multi-line `run:` block in
  `release.yml` starts with `set -euo pipefail`, and a comment records why it
  has no "CI passed" gate: CI here is `validate.sh`, which the release job
  runs itself on the tagged commit.

## [2.40.0] — 2026-09-26

**Updating the gate file no longer stops for a permission prompt, the
semi-autonomous tag block shows CI status in your own terminal, the checks
work on Windows, tags are made from the merge commit's SHA, handoffs stay
local, and a cost and logic review cut bounced replies, a question round
trip, about 6KB from every release and 3KB from every request.**

### Added
- **One handoff, committed locally, never pushed** (`SKILL.md` §5.6,
  `ENFORCEMENT.md` B7). It's written to `.dev-skills-handoff.md` (gitignored)
  and committed to the local-only ref `refs/dev-skills/handoff` as a single
  parentless commit, replaced each time, so handoffs never build up and the
  last one survives `git clean`, branch switches and stashes. The commit is on
  no branch, so it never rides along with a push or PR and never touches the
  index. Session start reads it back. Remote containers commit the file on the
  working branch instead, since the container is reclaimed. Staging it on a
  branch or pushing the ref locally asks you first. Session start offers to
  fold older committed handoffs (`.claude/handoffs/`, `HANDOFF.md`) into the
  ref and untrack them; your answer stands.
- **Lessons for the skill, from any project** (`LESSONS_REFERENCE.md`,
  `SKILL.md` §8). When a session shows a rule, check or gap in the skill itself
  that should change, Claude notes it and asks once, at the session-end
  checkpoint or handoff. On a yes, and with this repo cloned on the machine,
  the lessons are appended to its local-only ref `refs/dev-skills/lessons`,
  without touching its working tree, branches or handoff. Otherwise they're
  shown as a blurb to keep or file as an issue. A no drops them. Session start
  here lists waiting lessons, and the ref is cleared once they're taken up or
  dismissed. Lessons describe the skill's behavior, never the project's code
  or data.
- **Nothing the skill writes locally can block a commit, PR, checkout or
  pull.** The gate file and handoffs are gitignored, a tracked copy is
  untracked at session start, and a presented block that switches branches
  or pulls over uncommitted changes stashes them first (`SHELL_REFERENCE.md`).
- **A Windows Docker test recipe** (`DOCKER_TEST.md`): the LAN IP from
  `Find-NetRoute`, from Git Bash or PowerShell, which A1 accepts like the
  Linux `ip route` recipe.
- **A merge with no publishing intent can go through without the release
  gates** (`SKILL.md` §2, `ENFORCEMENT.md` A4). With `Track: work commit`,
  VERSION, RELEASE and SHIP take `➖ no publishing intent`. BUILD, SECURITY
  (`0 open`) and DOCS still run. The checks used to demand VERSION through
  RELEASE on every merge, so a docs-typo merge either ran all six gates or got
  a ➖ the rules forbade. While that track holds, a tag, a tag push or a GitHub
  release is denied.
- **The semi-autonomous tag block repeats the CI status before tagging**
  (`AUTO_MODE.md`, checkpoint 2), as manual mode's merge-to-tag block already
  did. When the project has CI, the block runs `gh pr checks` and
  `gh run watch --exit-status` on the merge commit's run ahead of the version
  guard and the tag, so the user sees the result themselves and the chain
  stops before tagging on anything but success. Without CI the two lines are
  left out. The example block also now carries the run-block labels and
  "No need to reply" that the reply checks (C3, C7) require.

### Changed
- **The tag block tags the merge commit by SHA** (`SHIP_REFERENCE.md`, step
  3): `git fetch origin`, `git tag vX.Y.Z <sha>`, `git push origin vX.Y.Z`.
  Three plain lines that run in every shell, Windows PowerShell 5.1 included
  (the old block's `grep` and `&&` didn't), with no checkout or pull, so a
  stale or dirty local `main` can't stop it or put the tag on the wrong
  commit. Claude checks the version in that commit before handing it over.
  Manual mode's merge-to-tag block works the same way.
- **Model approval covers the whole session** (`SKILL.md` §5.2). It's asked
  once with the session-start questions, recorded on a new `Model:` row, and
  not raised again that session.
- **SKILL.md is ~3KB smaller on every request.** Audit mode moved to
  `SECURITY_REFERENCE.md` and the full project standards to
  `STANDARDS_REFERENCE.md`; §10 keeps the list that has to fire at design time.
- **The checks send fewer replies back** (`ENFORCEMENT.md`, C3 and C7). Each
  bounce is a full model request. C3 no longer polices code blocks that only
  read (`git status`, `log`, `diff`, `fetch`, `ls-remote`) unless they're
  labeled ▶️. C7 accepts other wording for "no need to reply", and skips a
  reply that asks the user something after the block, which does need an
  answer (one ha-dockge reply was bounced six times on this). A bounce for
  C3, C5 or C7 now includes the block shape to copy.
- **The session start usually asks in one call, not two.** The probe runs
  `git fetch`, so the sync question is only asked when the branch is behind.
  Model ceiling and branch are asked only when they apply.
- **Gate 2's Docker test-run rules moved to `DOCKER_TEST.md`**, loaded only
  before a Docker test container starts. `GATE_REFERENCE.md`, read for gates
  1, 2, 4 and 5 in every project, drops from ~33KB to ~26KB.
- **`SESSION_START.md` and `SKILL.md` §6 no longer repeat the probe**: the
  self-check list, the version, fork and unfinished-release commands, and the
  step list are read from the probe or `SESSION_START.md` instead. The probe
  now also checks the eight `WORKFLOW_*.md` files, and `validate.sh` checks the
  probe against every reference file.
- **The semi-autonomous CI tag block needs bash and `gh`**, so it's used only
  when the user's shell is known to run it. Windows PowerShell, an unknown
  shell (remote containers never ask), or no CI gets the plain block.

### Fixed
- **The checks work on Windows.** They read and wrote text in the Windows
  code page, not UTF-8, so the emoji in gate files and replies crashed them:
  git commands were denied, replies went unchecked, and a crash while
  reporting a problem let the action through. They now read and write UTF-8,
  and the tests run the way Windows does. The hooks are pinned to bash (Git
  Bash on Windows), so a machine without it gets Claude Code's "install Git
  for Windows" error instead of PowerShell failing on bash syntax. PowerShell
  run blocks are read as PowerShell, `Set-Location` counts as a `cd` (C4),
  and A9/A10's temp-mount rules, which are about Linux hosts, don't apply on
  Windows. The optional always-on install (`hooks/settings.example.json`)
  now covers the PowerShell tool and finds Python the same way.
- **Contradictions and stale references.** `SKILL.md` §1 no longer says every
  push waits for Gate 6 (only default-branch pushes and tags do). Remote
  containers never ask the shell question, where `SESSION_START.md` said they
  asked it later. Four references to "`SESSION_START.md` step 0, item N" now
  point at `REMOTE_SESSION.md`, where those items moved. `gh release create`
  maps to `create_release`, not `list_releases`. "Looks good" is feedback on
  a diff, not a session-end trigger. GitHub MCP merges now get the same
  test-artifact check as `gh pr merge`.
- **The gate file moved from `.claude/dev-skills-gates.md` to
  `.dev-skills-gates.md` in the repo root.** Claude Code asks before every
  edit under a project's `.claude/` folder, in every permission mode, and no
  hook or allow rule lifts that. So after 2.39.1 stopped the checks' own
  prompts, each gate update still stopped for Claude Code's. The checks, the
  B6 staging guard and `.gitignore` follow the new path, and the
  `gate_tracked` probe reports either path so a committed copy of the old one
  is still untracked. An old `.claude/dev-skills-gates.md` is left in place
  (removing it would prompt) and is never read again; delete it by hand.

## [2.39.1] — 2026-09-25

**Passing a gate or setting the mode no longer stops for a permission prompt,
in either mode.**

### Changed
- **Gate rows and the `Mode:` line pass without a prompt, in manual and
  semi-autonomous mode alike** (`ENFORCEMENT.md`, B5). 2.39.0 stopped the
  per-gate prompt only in semi-autonomous mode, so manual sessions still asked
  for every ✅ or ➖, and every session asked to confirm the mode it had just
  been told. The mode is the user's answer to the session-start question, and
  a gate passing is on the tracker and backed by the commit approval.
  Enforcement declines, host-network approvals and waivers still ask: they
  lift a check, so they are the lines Claude could write to get past one.

### Fixed
- **The gate file no longer blocks `git checkout` on local sessions.** Since
  2.28.0 the release PR force-added `.claude/dev-skills-gates.md`, which made
  it tracked despite `.gitignore`. Every session rewrites it, so the tree was
  dirty and switching branches failed with "Your local changes … would be
  overwritten by checkout". Local sessions now keep it untracked, and session
  start untracks it (`git rm --cached`, with the next commit) where an earlier
  release committed it. Remote containers still commit it, since theirs dies
  with the container. A new check, **B6**, denies a `git add` that would
  stage the gate file on a local session. **One-time side effect:** in a
  clone where an earlier release committed the gate file, pulling the
  untracking commit deletes the local copy, or refuses with "would be
  overwritten" if it has local edits. Run `git stash push
  .claude/dev-skills-gates.md` first; the next session rewrites the file
  anyway.

## [2.39.0] — 2026-09-24

**Enforcement checks work on Windows, and semi-autonomous mode stops asking
about every gate.**

### Added
- **The PowerShell tool is checked like Bash** (`ENFORCEMENT.md`, A4). On
  Windows, Claude Code can run commands through a PowerShell tool, which the
  hooks didn't match, so git writes there skipped every check. They now get
  the same gate checks, including after a `Set-Location` (or `sl`, `chdir`,
  `Push-Location`) into another repo, and the fallback that blocks git, gh
  and docker when the checks can't run covers PowerShell too.
- **Windows and PowerShell spellings of a git write are recognized**
  (`ENFORCEMENT.md`, A4): `git.exe` or a full path to it, the `&` call
  operator, `iex`/`Invoke-Expression`, `pwsh`/`powershell -Command` and
  `-EncodedCommand` (decoded and checked), `cmd /c`, `Start-Process`/`saps`
  (with `-WorkingDirectory` checked against that folder's repo), and `$( )`
  subexpressions. In PowerShell `\` is read as a path separator and a
  backtick is no longer taken for a subshell. `git.exe` and `cmd /c` are
  caught in Bash too.
- **PowerShell writes to the gate file and settings ask** (B5):
  `Set-Content`, `Add-Content`, `Out-File`, the `*-Item` cmdlets, their
  aliases, `copy`/`del`/`robocopy`, and `[IO.File]::` writes.

### Changed
- **Semi-autonomous mode: gate rows pass without a prompt** (`ENFORCEMENT.md`,
  B5). The commit approval and the pre-tag report are the user's checkpoints
  in that mode, so asking again for each ✅ or ➖ was a third. Mode changes,
  enforcement declines, host-network approvals and waivers still ask. The
  skip applies only when the file reads semi-autonomous before *and* after
  the edit, so switching into or out of the mode shows every gate row the
  same edit passes.

### Fixed
- **Python found through the `py -3` launcher.** A Windows machine with only
  the Python launcher on `PATH` read as "Python 3 missing", so the checks
  blocked git, gh and docker for the whole session. The hooks and the
  session-start probe now try `py -3` after `python3` and `python`.
- **Heredoc bodies are no longer read as commands** unless a shell runs them
  (`ENFORCEMENT.md`, A4). A script passed as `python3 - <<'EOF'` that merely
  *mentioned* `$(git push)` was blocked as a push. Now a quoted data heredoc
  is not read, an unquoted one is read only for `$( )` (bash still expands
  it), and one fed to a shell (`bash <<EOF`, `cat <<EOF | sh`) is checked as
  before. A `<<` inside quotes is not taken for a heredoc.
- **Here-strings are checked.** `bash <<< "git push"` ran with no gate check.
- **Windows settings paths are protected.** Edits to
  `C:\Users\…\.claude\settings.json` (backslash paths) didn't match B5's
  settings pattern and went through without asking. Both `/` and `\` paths
  now ask.

## [2.38.0] — 2026-09-24

**LTS stays LTS, and session start loads only what the session needs.**

### Added
- **LTS lines rule** (`SKILL.md` §4.1, `SECURITY_REFERENCE.md`, "LTS lines").
  "Latest stable" moved LTS projects onto short-lived lines (Node Current,
  .NET STS, Java feature releases, Ubuntu interims). Now, where a package or
  runtime publishes LTS lines:
  - it upgrades to the newest patch of the newest *settled* LTS line: one
    that has had its first patch after going LTS (Node's Active LTS, Ubuntu
    `.04.1`, .NET and Java `x.0.1`)
  - new projects start on the newest settled LTS
  - LTS → non-LTS is the user's call, asked and recorded
  - a newer LTS major is a major-version upgrade, with its own gates
  - exact pins, never a floating `lts` tag, except `lts/*` for the CI runtime
  - lookup commands for endoflife.date, Node, Adoptium and .NET, with a
    warning that endoflife.date's `lts` field can be a *date*: a future one
    means not LTS yet (Node 26 reads `2026-10-28` today). Every lookup was run
    against the live endpoint before release
- **Gate 3 findings** (`SECURITY_GATE.md`): a runtime or LTS line past end of
  support is High; an LTS project moved to non-LTS without a recorded yes is
  Medium; a superseded LTS still in support is Low.
- **`REMOTE_SESSION.md`** and **`STANDARDS_REFERENCE.md`**, loaded only when
  they apply (see Changed).

### Changed
- **Session start loads less.** Measured in a typical local session:
  - the remote-container specifics (~4KB) moved to `REMOTE_SESSION.md`, read
    only when step 0 finds a remote container
  - the out-of-date callout moved to `UPDATE_REFERENCE.md`, which was already
    read whenever this copy is behind
  - the fork-check table moved to `SHELL_REFERENCE.md`, "Forks". Session start
    keeps the common case (the user owns the repo) and reads the table
    otherwise
  - only `ENFORCEMENT.md`'s "At session start" section (~2KB) is read at
    session start; the whole file (~13KB) loads when a check blocks
  - `SKILL.md` §10 keeps every rule, and its compose example and login
    implementation details moved to `STANDARDS_REFERENCE.md`
  - measured in bytes: `SKILL.md` 47.4KB → 46.6KB (billed every turn, with
    the LTS rule added), `SESSION_START.md` 35.3KB → 29.3KB, and the
    enforcement read 12.8KB → 1.8KB. Session start reads 77.7KB instead of
    95.5KB, about 4k tokens less every session (1.7KB of it comes back in
    manual sessions, where `SHELL_REFERENCE.md` is read and now carries the
    fork table). Ceilings in `validate.sh` are lowered to match (`SKILL.md`
    43, `SESSION_START.md` 30), so the saving can't drift back
- The Node.js workflow template's example matrix listed Node 18 and 20, both
  past end of life. It now uses `['lts/-1', 'lts/*']`.

## [2.37.0] — 2026-09-24

**Enforcement that actually runs: checks ship inside the skill and turn on
when it loads, with full disclosure and a keep-or-decline question. Manual
mode uses fewer turns and clearly labeled blocks, host networking needs the
user's permission, and test containers really are reachable on the LAN.**

### Added
- **Enforcement checks ship inside the skill** (`checks/enforce.py`,
  registered by a `hooks:` block in `SKILL.md`'s header). Claude Code runs
  them on its own from the moment the skill loads. They only read, and
  answer allow / deny / ask / fix the reply. They never run a command.
  Every check, as a plain rule, is in the new `ENFORCEMENT.md`:
  - **Commands Claude runs:** gates before git writes (A4), including after
    a `cd` or `git -C` into another repo, mode chosen (A5), tags and ref
    deletions are the user's (A6), test containers publish on the LAN IP
    only (A1), host networking needs a recorded approval (A2), and no test
    container combines a restart policy with a bind mount from a temp folder
    (A9). That last one comes from a real incident: after a reboot wiped
    `/tmp`, Docker restarted a test container and recreated its mount as root
    inside `/tmp/claude-1000`, which broke Claude Code's shell until it was
    removed with sudo. Two more checks close the rest of that incident:
    temp-folder mounts are never root-owned (A10: the folder is created
    first and the container runs as the user, or it mounts from outside
    temp), and test containers are labeled so every session start finds
    ones an earlier session left behind and offers their removal (A12).
  - **Files Claude edits:** gate-file lines that pass a gate, set the mode,
    decline enforcement, approve host networking or waive a finding, plus
    settings files and the installed checks, go to the user as a permission
    prompt (B5)
  - **Replies:** no loopback or bridge test URLs (C1); presented git blocks
    obey the gates (C2); run blocks are labeled (C3), have no `cd` (C4), the
    tracker above (C5) and "No need to reply" below (C7). At most two fix
    rounds per message, then the reply goes through with a visible warning.
  - **Answers:** an unanswered or free-text answer is flagged to Claude (D1)
- **Full disclosure and a decline, every session.** Session start shows what
  the checks are and asks: keep them on, or decline for this session (all or
  nothing). A decline is confirmed in Claude Code's own permission dialog.
  The banner always shows `Hook enforcement: ✅ active`, `⚠️ declined`, or
  `⚠️ not active` with the reason, and says the skill's instructions still
  apply: the hooks check them, they aren't the only guardrail. With Python 3
  or the checks file missing, git, gh and docker shell commands and the
  GitHub tools are blocked, not let through. File edits are not affected.
- **`scripts/test-checks.py`**: 145 cases, one or more per rule, run by
  `validate.sh` and CI.
- **Manual mode keeps stops to a minimum, and blocks are hard to miss.**
  - Every run block: a `### ▶️ RUN THIS — <what> · in <dir> · 1 block`
    label, `# ════════ ▶️ START`/`⏹️ END` marker lines, a final ✅/❌ echo,
    and `### ⏹️ END` below. Anything else in a code box is labeled
    `📄 FOR READING`.
  - No `cd` in any block. The label names where to run it. The `cd` format
    table and the workflow "clone path" question are gone.
  - One chained block per decision. A release is two blocks: commit → push →
    PR, then checks → merge → merge-commit check → CI on it → version guard →
    tag.
  - No "done" turn. The next message starts with a read that verifies the
    block, and a failed block is raised first.
  - Timers and watchers are documented as saving nothing.
- **Never proceed on an unanswered question.** Skipped questions are re-asked,
  never defaulted.
- **Host networking needs explicit permission.** `network_mode: host`,
  `--network host` and `--net=host` are never written, run or presented
  without the user's yes for that container, with the reason recorded. An
  unapproved one in existing code is a High finding. Also in the compose
  standard.

### Changed
- **Only real hooks are called hooks.** Everything else in the skill is an
  instruction, and the docs say which is which.
- **Gate rows are read strictly.** A gate passes only on its own row's first
  line (`🔒 SECURITY ✅ …`). `Previous:`, `Standards:` and evidence lines
  never count. Text notes (`handoff`, `test artifact:`, `test creds`) may
  sit on the row's indented lines.
- **The session-start questions are ordered** (at most four per call:
  enforcement, mode, model ceiling, shell first).
- `SKILL.md`'s size ceiling counts what's loaded (the body), not the
  `hooks:` header. `SESSION_START.md`'s ceiling rises from 32KB to 34KB, on
  the record in `validate.sh`.

### Removed
- **`hooks/gate-preflight.sh`**, replaced by `checks/enforce.py`. It was never
  installed automatically, so on most machines nothing enforced anything. A
  review also found it bypassable: `bash -c`, `env`/`sudo`/`VAR=` prefixes,
  `gh api` merges, pushes to the default branch counted as work commits, and
  a ✅ on any line that mentioned a gate's name passed that gate. Those cases
  are now tests. `hooks/` keeps an optional "always on" settings install.
- `DEV_SKILLS_GATE_HOOK=off`. The only off switch is the user-confirmed
  decline.

### Fixed
- **Test containers still handed over `127.0.0.1`/bridge URLs.** The LAN IP
  was the first field of `hostname -I`, which on a Docker host can be a bridge
  such as `172.17.0.1` (private, so it passed the check, but unreachable from
  other machines). Now:
  - the IP comes from the default route (`ip -4 route get 1.1.1.1`)
  - Docker bridge and `veth` addresses are rejected
  - the app must listen on `0.0.0.0` inside the container
  - a compose file's `127.0.0.1:` port is overridden for the test run
  - `docker port` must show the LAN IP before the URL is handed over
  - the URL handed over is the one `curl` just reached
  - test containers use `--rm` and no restart policy, are labeled
    `dev-skills.test`, and never leave root-owned folders in temp
  - check A1 now blocks the wrong binding before the container starts, and
    C1 blocks a loopback URL in the reply
- Rule-phrase guards for the new rules.

## [2.36.1] — 2026-09-23

**Docker test containers are reachable on the network, and the test login URL
uses the host's LAN IP, never `127.0.0.1`.**

### Fixed
- **Gate 2: test containers were bound to `127.0.0.1`**, so the login handed
  to the user only worked on the Docker host itself. The user can't test from
  another machine or device that way. Test runs now:
  - read the host's LAN IP from the host (`hostname -I`)
  - publish on that IP (`-p "$HOST_IP:8080:8080"`)
  - check that the app answers on that IP before handing over the URL

  Neither `127.0.0.1` nor `localhost` URLs are allowed. A bare `-p 8080:8080`
  is also avoided, because Docker's published ports bypass ufw. If the host's
  IP is not a private address, Claude stops and asks. The throwaway
  credentials and the teardown after use are unchanged.
- Rule-phrase guard for the new rule.

## [2.36.0] — 2026-09-23

**Project standard 5: Docker projects document a copy-paste compose
quickstart. It uses bind mounts under `/opt/docker/<name>/`, and its image tag
follows the version.**

### Added
- **`SKILL.md` §10, item 5: the compose quickstart.** The README's install
  section is, in order:
  1. a one-line `mkdir -p` that creates every mounted host directory and `cd`s
     into it
  2. the compose block, with one `#` comment line per notable setting at the
     bottom of the YAML (not inline, not above it)
  3. the filename (`compose.yaml`) and the start command

  Every volume is a bind mount under `/opt/docker/<container-name>/`, never a
  named volume.
- **Gate 4, check 6:** a missing quickstart, a named volume or a `latest` tag
  blocks DOCS on Docker projects.
- Rule-phrase guards for the new standard.

### Changed
- **Gate 1, check 2: the compose image tag is a version reference.** The
  README quickstart's tag, and the tag in any shipped `compose.yaml`, is
  bumped with the rest. `latest` there fails the gate.

## [2.35.0] — 2026-09-23

**Project standards: every project considers encryption at rest, login
projects are offered TOTP, a 30-day trusted device and a rescue path, Docker
projects are offered Apprise, and every main page links to GitHub and the
release notes.**

### Added
- **Section 10 of `SKILL.md`, project standards.** These are the user's standing
  requirements. Claude raises each one when the project or feature it applies to
  is being designed, not first at a gate. The user's answer goes on a new
  `Standards:` row of the gate state file.
  - **Encryption at rest is always considered.** The security section states
    what is stored, whether each store is encrypted at rest, how, and where
    the key lives.
  - **Login projects are offered TOTP 2FA, "trust this device for 30 days" and
    an unlock/rescue feature** (hashed single-use recovery codes plus a logged
    admin/CLI unlock). The user decides on each one.
  - **Docker projects are offered Apprise notifications**: an `APPRISE_URLS`
    secret, useful events, and a test-notification action.
- **Gate 3 checks the code against the `Standards:` row.** A missing
  at-rest statement or an item never offered is a Medium finding. Sensitive
  data stored in plaintext with no recorded decision is High. A declined
  item is not a finding.
- Rule-phrase guards for the new standards.

### Changed
- **Gate 1: main-page links are mandatory, without exception.** The README's
  top section, and the app's main page when it has a UI, must link to the
  GitHub repo and the current version's release notes. Before, only apps that
  already showed a repo link had to add release notes. This repo's README now
  carries both links.

## [2.34.0] — 2026-09-23

**The Docker test login is repeated every time the test container changes,
so it no longer gets lost in the scroll.**

### Changed
- **The test login is echoed at the bottom of every message after the test
  container changes.** Testing is iterative, and a login shown once scrolled
  out of sight after the first rebuild. Now the full 🔑 block (URL, user,
  password) is repeated as the last thing in every message in which the test
  container was started, rebuilt, restarted or recreated, or in which the
  user is asked to try it again. "Same login as before" or "see above" does
  not count. When the credentials changed with the new container, the block
  says so. If the current credentials are no longer in context (after
  compaction), Claude recreates the container with fresh ones instead of
  reconstructing them from memory. A rule-phrase guard keeps the rule from
  being trimmed away.

## [2.33.0] — 2026-09-23

**Nothing merges without a test artifact, Docker test runs get a fresh
throwaway login, and an outdated skill can be updated in place.**

### Added
- **Out-of-date skill: Claude can install the update, or give you one
  command.** When the version check finds this copy behind, the warning now
  asks how to update: Claude installs it, you run one command (bash or
  PowerShell), or continue outdated. Both install paths download the pinned
  release asset, check its `version:` line before touching anything, replace
  the whole directory so no stale files survive, and refuse any target not
  named `dev-skills`. The options follow where the skill is installed: a
  claude.ai-synced copy can only be re-uploaded, so Claude downloads the file
  for you instead. The procedure lives in the new `UPDATE_REFERENCE.md`,
  loaded only when the copy is behind, which keeps `SESSION_START.md` under
  its size ceiling.
- **A test artifact is required before anything merges to the default
  branch.** For any project that builds a Docker image, `.exe`, `.apk` or
  binary, a test artifact built from the exact commit being merged must exist
  and be handed to the user first, in every environment and both modes.
  Remote container and Termux sessions, which used to skip the handoff, now
  get it from CI (a PR build artifact or a dev pre-release); no way to produce
  one blocks the merge. The pre-flight hook denies a merge whose BUILD row has
  no `test artifact:` annotation.
- **Docker test runs get fresh credentials, every run.** A simple throwaway
  username and password are generated for each test container, passed to the
  variables the app reads for its login, and shown to the user with the run
  command. Ports are bound to `127.0.0.1`; the credentials are never written
  to the repo, baked into the image, or reused, and the hook denies a merge in
  a Docker repo whose BUILD row has no `test creds` annotation.

### Changed
- **`handoff n/a (remote container / Termux session)` is no longer a valid
  BUILD annotation** where a merge follows: those sessions get a CI-built test
  artifact instead.

## [2.32.0] — 2026-09-23

**The session-start mode question now says what each mode costs, and the MCP
check gives a real command for each server.**

### Changed
- **Mode choice (`SESSION_START.md`):** each option carries one short cost
  line on how it processes. Manual: the commands run outside Claude, so running
  them costs no tokens, and each stop is one more turn. Semi-autonomous: every
  executed command is a tool call that resends the conversation, kept down by
  chaining. Remote containers, where Claude runs git in both modes, get a
  manual cost line about the stops instead. Still neutral, with no
  recommendation. The `AskUserQuestion` option descriptions are given word
  for word, per environment, so the picker cannot drop the cost line, and a
  new rule phrase in `scripts/rule-phrases.txt` fails validation if that
  requirement is removed.
- **MCP check (`SESSION_START.md`):** instead of a bare `/mcp`, the banner
  lists one ready-to-paste `/mcp disable <server>` line per active server,
  with `/mcp enable <server>` and `/mcp disable all` noted, the `/mcp` list's
  display name as the fallback when the tool-prefix name isn't recognized,
  and the interactive `/mcp` toggle for Claude Code versions without the
  arguments.

## [2.31.0] — 2026-09-22

**`SKILL.md` is about a quarter smaller (~54KB → ~40KB), with every rule
intact and a check that keeps it that way.** `SKILL.md` stays in context for
every request once the skill loads, so its size is the skill's largest fixed
cost: about 3.5k fewer tokens per request. Rules and triggers stay in
`SKILL.md`. Formats, tables and procedures move to the file that is already
loaded when they are needed.

### Added
- **Rule-phrase manifest (`scripts/rule-phrases.txt`), checked by
  `scripts/validate.sh`.** 53 phrases, each either required in `SKILL.md`
  (triggers and hard rules that must fire without loading anything) or
  required somewhere in the skill (procedures that load on demand). Whitespace
  is collapsed, so wrapping doesn't matter. Removing a rule now fails
  validation unless the manifest is changed too, on the record.

### Changed
- **Gate state file:** the rules stay in `SKILL.md` Section 2. The format and
  row rules moved to `SESSION_START.md`, where the file is first written. The
  re-derivation table and the resume procedure moved to `GATE_REFERENCE.md`,
  "Gate state file".
- **Tighter wording, same rules:** Operating modes, §1, §1.1 (the bump
  mapping lives in Gate 1), §2, §4.1, §4.7 (the full lifecycle is in
  `SECURITY_GATE.md`) and §5.1–5.9. The section numbers are unchanged.
- **The release track is defined by publishing intent** (a bump, an artifact,
  a tag, a publish). Before, Section 2 said both that any merge to the default
  branch was a release and that a merge with no publishing intent was a work
  commit.
- **Details kept where they are used:** the cost-trade note moved to
  `AUTO_MODE.md` "Entering the mode". The check that a handed-over branch
  deletion landed (`git ls-remote --heads origin <branch>` returning nothing)
  moved to `SHIP_REFERENCE.md`.
- `validate.sh` size ceiling for `SKILL.md`: 64KB → 44KB, so the saving can't
  drift back unnoticed. README size table updated.

### Fixed
- **`AUTO_MODE.md` said Claude commits the SHIP ✅ record after the tag.**
  Since 2.28.0 that line rides in the next release's PR (`SHIP_REFERENCE.md`,
  step 7). The checkpoint 2 text and the per-step table now say so.
- **README brought in line with current behavior:**
  - A merge to the default branch is no longer listed as a release.
  - The merged PR's own branch is no longer "Claude's to delete". Since 2.29.0
    that deletion is yours.
  - The SHIP record ships in the next release's PR.
  - Gate 3 passes at 0 *open* findings, not only 0 Critical/High.
  - The example gate file carries `0 open`.
  - The cost section's heading no longer reads "Semi-autonomous".
  - The hook's stricter handling of a bookkeeping merge is documented.
  - Added: the "delete that branch" shortcut, the rule-phrase guard under For
    maintainers, and 2.30/2.31 highlights.

## [2.30.0] — 2026-09-22

**Fewer round trips and shorter routine output, in every mode.** Every tool call
resends the whole conversation, and the skill was spending them one command at
a time: about ten separate reads at session start, four or five at the
session-end checkpoint. The rule for chaining commands lived only in
`AUTO_MODE.md`, which manual sessions never load.

### Added
- **One-call session-start probe (`SESSION_START.md`, top of "Session
  start").** A single read-only Bash block answers the self-check, the version
  check, the environment signals and steps 1, 1a, 4, 6 and 7 as `key=value`
  lines. Every key always prints. A failed command prints `key=ERROR <message>`
  instead of being skipped, and pipelines run under `pipefail`, so a failure
  mid-pipe is never hidden. Credentials embedded in the `origin` URL are
  stripped before printing, so a token never reaches the transcript.
  The probe moves to the repo root itself, so it answers correctly from any
  subdirectory. It passes the `origin` URL to `gh repo view` explicitly, so a
  fork resolves to the fork and not to its parent.
- **One-call session-end evidence (`SKILL.md` §8).** Status, diff, unmerged
  commits, the current version's tag, the state file and test containers are
  read together, `;`-separated so one failure does not hide the rest.

### Changed
- **The chaining rule moved to `SKILL.md` §5.1 and applies in every mode.**
  `&&` a step's commands, and do not chain across a stop (commit approval, the
  tag block, an unpassed gate, a failure that changes what comes next).
  `AUTO_MODE.md` now points to it instead of holding its own copy. The
  pre-flight hook already scans every command in a chain, so chaining does not
  get past it.
- **Compact tracker.** The full six rows show at session start, on a gate
  change, on "status" and in handoffs. Otherwise the tracker is one line
  (`🔢✅ 🔨✅ 🔒⏳ 📄⬜ 📦⬜ 🚀⬜ · track · mode`). Blocking gates are still named
  in full, and the pre-tag report is never compacted.
- **Banner folds all-clear rows** into one `Checks: ✅ …` line. Only rows that
  need attention print on their own.
- **Token impact estimate capped** at a header and three lines. The MCP line
  appears only when connections changed since session start.
- **`scripts/validate.sh` checks the probe against the self-check.** Both
  name the reference files that must exist, written separately, so validation
  fails if they drift. It also drops an unused variable that shellcheck
  flagged (SC2034).
- **Session-start ordering stated once.** The probe is the first action, the
  version check is the first thing reported, and step 0 is the first decision.
  Before, the version check and step 0 each claimed "before anything else".
- README size table: `SKILL.md` ~53KB (was ~51KB), `SESSION_START.md` ~28KB
  (was ~25KB).

### Fixed
- **`scripts/validate.sh` could fail at random with "missing from
  dev-skills.skill".** Under `set -o pipefail` it piped `unzip -l` straight
  into `grep -q`. When grep exited on its first match, unzip took SIGPIPE and
  the pipeline reported a bundled file as missing. The listing is now read
  once and grepped from a variable.

## [2.29.0] — 2026-09-22

**You choose the operating mode at the start of every session, and forks
always target the fork.** Two gaps closed. The manual vs semi-autonomous
choice was documented but never enforced: session start wrote `Mode: manual`
and the banner mentioned "say auto mode" as a hint, so nobody was ever asked
and every session silently ran manual. Forks had no handling at all. A clone
whose `origin` was the upstream repo went unnoticed, and in a fork `gh pr
create` defaults its base to the *parent* repo, so a bare PR command opened
upstream.

### Added
- **Mandatory mode question at session start (`SESSION_START.md`, "Mode
  choice").** Manual vs semi-autonomous is asked every session, neutrally
  (manual listed first, no recommendation), in the same `AskUserQuestion` call
  as the shell, sync and branch questions. Until it is answered, Claude makes
  no edits, runs or presents no git writes, and does not ask "What are we
  building?".
- **`Mode: unchosen` state, and no silent default.** The gate file starts with
  `Mode: unchosen`. A missing row, `unchosen`, or any other value means no
  mode, never manual. A resumed session, or one that finds a committed gate
  file, asks again.
- **Fork check (`SESSION_START.md`, step 1a; `SKILL.md` §5.8; `SHELL_REFERENCE.md` "Forks").**
  `gh repo view` against `origin` decides between four cases. If `origin` is
  the upstream parent of the user's fork, it is repointed with
  `git remote set-url origin <fork>` before any work starts. No `upstream`
  remote is added, and an existing one is never pushed to. Every `gh` write
  carries `--repo <fork>`. Anything upstream, the user does on GitHub
  directly. The result is recorded as an `Origin:` row in the gate file.
- **Hook: mode check.** `gate-preflight.sh` denies every classified git write
  unless the first `Mode:` row reads `manual` or `semi-autonomous`.
- **Hook: fork targeting.** Using the `Origin:` row, the hook denies `gh
  pr`/`gh release` writes whose `--repo`/`-R` names another repo, MCP writes
  with a different `owner`/`repo`, and, in a fork, a `gh` write with no
  `--repo` or a `git push` that doesn't name `origin`.
- **Hook: user-only ref operations.** Tag creation, tag pushes, and every ref
  deletion (`git push --delete`/`-d`/`:<ref>`/`--mirror`, `gh pr merge
  --delete-branch`, `gh api -X DELETE …/git/refs`, MCP tag/delete tools) are
  now denied outright, in both modes. Previously the hook *allowed* `git tag`
  once the gates passed, although SKILL.md §5.8 says Claude never runs it.
  Tag creation is checked against an allowlist of read-only flags (`-l`,
  `--sort`, `--contains`, …), so an unknown option fails closed.

### Changed
- **Cost pass on the always-loaded tier: SKILL.md 66KB → 51KB, SESSION_START.md
  30KB → 25KB.** About 18KB, roughly 4.5k tokens, less context carried by every
  session. No rule was removed and the hook and scripts are untouched. What
  went:
  - text that duplicated an on-demand file (the pre-tag report's contents are
    in `AUTO_MODE.md`, §5.8's mechanics are in `SHELL_REFERENCE.md`, the
    Dependabot enablement is in `SECURITY_GATE.md`, and the MCP disable
    options now live only in `SESSION_START.md`'s MCP check)
  - §6 restating `SESSION_START.md`, which is read right after it
  - narration around rules that were already stated
  - sample output §8 didn't need

### Fixed
- **Contradictions about who pushes the tag in semi-autonomous mode.**
  `SKILL.md` §1 said the mode "lifts the tag-push carve-out", `AUTO_MODE.md`
  said "the tag push and its follow-on actions are Claude's", the session
  banner said auto mode would "run … the tag push", and two README shortcut
  rows said the same. All of them contradicted §5.8 and the Operating modes
  section, which keep the tag push and ref deletions with the user in both
  modes. All now agree.
- **Hook: `git -C <dir>` / `git -c k=v` slipped past every pattern.** The
  classifier matched `git push`/`git commit` literally, so `git -C x push`
  was never inspected. Those options are now normalized away first. The same
  pass found that a chained command with two `gh` calls was only checked on
  its first `--repo`, and that `GH_REPO=` was ignored. All three are fixed,
  covered by a 52-case test matrix that master's hook fails 28 of.
- The Gate 5 remote check (`GATE_REFERENCE.md`) now requires `--repo <fork>`
  on `gh pr create` in a fork.
- The committed gate file's v2.28.0 SHIP row was left ⏳. The tag is
  confirmed on 6e4919f (PR #52 merge commit) with the release asset attached,
  so it is folded into this release as ✅.

## [2.28.0] — 2026-09-19

**Nothing reaches the release track with an open finding.** Severity used to
decide whether a finding could be carried: Critical and High blocked, Medium
and Low were "surfaced for the user to accept" and, in practice, written onto
the tracker and carried. Severity now decides only how urgent the conversation
is. A finding of any severity blocks Gate 5 and Gate 6 until it reaches a
terminal state.

This came out of the skill failing on its own repo. A Medium — no
`.github/dependabot.yml`, so nothing keeping the SHA-pinned `actions/checkout`
current — was recorded at 2.26.0, carried into 2.27.0 marked "open,
pre-existing", and was not put to the user as a decision until after v2.27.0
had been tagged and published. Every gate read ✅ the whole way. Section 4.1
exists to prevent exactly that dependency-drift pattern, and the gate machinery
let it happen anyway, twice.

### Changed
- **Gate 3 finding lifecycle (`GATE_REFERENCE.md`, `SKILL.md` §4.7).** A finding
  leaves the open state in exactly three ways and no others:
  - **fixed** — the code changed and the fix was re-verified against the
    *current* diff
  - **waived** — the user explicitly waived *that specific finding*, with a
    reason and date recorded on the tracker
  - **withdrawn** — the finding was wrong, and why it was wrong is stated

  Anything else is open. "Pre-existing", "unrelated to this change", "only a
  Medium", "we'll get it next release" are not terminal states — they are the
  sentences that carried the finding above across two releases.
- **"Pre-existing" is demoted to a provenance note.** It records where a finding
  came from; it says nothing about what has to happen before the next tag.
  A finding that predates the change is still a finding.
- **Only the user waives, one finding at a time.** Claude never waives its own
  finding, and a blanket "ignore Mediums" or "stop flagging that" is category
  suppression, not a waiver — the skill asks which specific finding instead. A
  waiver covers the finding as it stands and re-opens if its context changes:
  the code is edited, the severity rises, the named dependency gets an advisory.
- **Findings are surfaced when discovered, not in the ship summary.** A finding
  raised after the tag is raised past every point where the user could have
  acted on it.
- **Quality findings follow the same lifecycle.** "Known technical debt" is a
  description, not a terminal state; if it is genuinely accepted, it is a
  waiver and the user records it.
- **Gate 3's pass line and the combined output report `0 open`**, and the
  Dependabot recommendation is now raised as the Medium finding it always was
  rather than an optional suggestion.
- `SKILL.md` §4.7 is the new lifecycle section; the former §4.7 security summary
  is now §4.8.
- **Gate 3 moved into its own `SECURITY_GATE.md` (~12KB)**, leaving
  `GATE_REFERENCE.md` at ~22KB for gates 1, 2, 4 and 5. This was not planned:
  the lifecycle rules pushed `GATE_REFERENCE.md` to 33KB and the per-file
  ceiling added in 2.27.0 failed the build. Its message offers two responses —
  extract a section that has its own load trigger, or raise the ceiling on the
  record — and Gate 3 has the clearest trigger of the five and already pulled
  two further references of its own. Gates 1, 2, 4 and 5 no longer carry it.
  The ceiling working on the release that added it is the intended behavior.

- **The gate state file ships inside the release PR** (`GATE_REFERENCE.md`
  Gate 5 step 3, `SHIP_REFERENCE.md` step 7, `SKILL.md` §2). It is staged with
  the release commit carrying gates 1–5 ✅ and 🚀 SHIP ⏳ — ⏳ being the honest
  state, since the tag does not exist yet and no commit preceding it can claim
  otherwise. The post-tag SHIP ✅ line folds into the next release's PR, under
  the same close-as-you-go rule from 2.25.0 that governs every other section of
  the file: the next sequence's VERSION step is the step that absorbs it.

  **Tracker-only pull requests are now forbidden.** The previous rule said to
  commit the SHIP ✅ record "on its own (a tracker-only commit)", and four
  consecutive releases each trailed one — #45, #47, #50 and #52. The effect was
  that every tagged commit's own state file was wrong: it read SHIP ⬜ for a
  version that had shipped, and the correction landed in a PR merged after the
  fact. Between the tag and the next release the durable record is the tag, the
  GitHub release and the changelog entry, which is what re-derivation reads
  anyway and what actually proves a ship.

### Added
- **The hook enforces it** (`hooks/gate-preflight.sh`). The tracker's SECURITY
  row carries the open count on its **first line** — `✅ 0 open — 0 Critical,
  0 High` — because that is the line the hook reads, per the row-format rule
  from 2.25.0. A ✅ whose first line does not say `0 open` is an illegal state
  and release operations are denied: it asserts the gate passed while the row
  itself still counts findings nobody resolved.

  Scoped to the release track on purpose. Work commits stay possible with
  findings open, because a finding has to be recordable before it can be
  resolved. Verified against all three states: the exact 2.26.0 tracker text
  now denies `git tag`, a `0 open` row allows it, and a work commit with an
  open Medium is unaffected.
- Three shortcut-detection rows (`SKILL.md` §3) for "that finding is
  pre-existing", "ignore the Mediums", and "we'll fix it next release" — each
  routes to the lifecycle rather than to compliance.
- `.github/dependabot.yml` (github-actions, weekly, grouped). This repo has no
  package manifests of any kind, so the actions-only shape
  `WORKFLOW_REFERENCE.md` warns about is correct here; the file says so and
  says to add an entry the moment that stops being true.

- **Dependabot enablement is now a procedure, not a menu path**
  (`SECURITY_GATE.md`, "Enabling Dependabot alerts"). Alerts and security
  updates are repository settings Claude cannot flip, and since this release an
  open finding blocks the release track — so the user needs steps they can
  follow, not "Settings → Code security". The skill now hands over the direct
  `settings/security_analysis` URL, the order the toggles must go in
  (dependency graph first — mandatory on private repos), how to verify from the
  Security tab, and the three cases that make it fail: an org-owned repo whose
  toggle is greyed out and needs an org owner, a private repo with no
  dependency graph, and "we have no dependencies".

  That last one was wrong in this repo's own notes. **The dependency graph
  covers GitHub Actions workflows**, so a repo with no package manifest still
  gets real advisory coverage for the actions it pins. A `.github/workflows/`
  directory is something to watch. Claude must also re-check the endpoint
  rather than marking the finding fixed on an unverified "I turned it on".

### Fixed
- **A fail-open path in the enforcement hook** (`hooks/gate-preflight.sh`),
  found by shellcheck (SC2164). `cd "$CWD" 2>/dev/null` was unchecked, so a
  directory that exists but cannot be entered left the hook resolving `ROOT`
  from wherever it happened to be — reading the wrong gate state file, or
  none, and then evaluating gates against it. The hook's header has always
  said it fails closed; this path did not. It now denies, with the directory
  named. Note the fix SC2164 suggests, `|| exit`, would exit 0 — which in this
  hook means **allow** — so the denial is written explicitly.
- **The bundle is now a reproducible build** (`scripts/build-skill.sh`).
  `zipfile.writestr` stamped every entry with the build time, so two builds of
  identical sources produced different archive bytes: v2.27.0's released asset
  and its own committed copy hashed differently with all 21 entries identical.
  Entry metadata is now fixed at the zip epoch, so comparing a released asset
  against the committed one is a real check rather than a meaningless one. This
  also retires an inaccurate claim — the v2.26.0 tracker recorded that the
  asset's "sha256 matches the API digest", which it could not have.
- **Dead code in `scripts/validate.sh`** (SC2034): `readme_version` was
  assigned and never read. Also a useless `cat` (SC2002). All three scripts now
  pass shellcheck 0.9.0 with zero findings.

### Notes
- Behavior-tightening, released as MINOR in line with 2.24.0's version guard.
  It is worth knowing that a repo carrying open findings will find its next
  release blocked where 2.27.0 would have let it through. That is the point.
- `SKILL.md` is now 63KB against its 64KB ceiling. The lifecycle rule has to be
  resident — it fires unprompted or not at all — but this release spends most
  of the headroom 2.27.0's ceiling allowed, and the next addition to the
  per-turn tier will have to extract something first. Which is what the ceiling
  is for.

## [2.27.0] — 2026-09-19

A cost release. No rule changes, no gate changes, no behavior removed: the
reference set is split so a file loads only the moment it covers, semi-autonomous
mode learns to stop spending round trips it does not need, and
`scripts/validate.sh` gains a per-file size ceiling so the per-turn tier cannot
drift upward unnoticed again.

The problem it fixes is structural, not cosmetic. Tiered loading has always been
this skill's design, but the on-demand tier was two monolithic files. A reference
file is read in full, so `GATE_REFERENCE.md` at 85KB charged every gate for the
session-start procedure, the semi-autonomous execution detail, and the entire
ship path — regardless of which gate was running or whether the session was even
in that mode. `WORKFLOW_REFERENCE.md` at 97KB charged every Docker project for
the Android, Python, Node.js, Windows, Linux, Home Assistant and script
templates. Splitting along the boundaries those files already had costs nothing
and changes nothing about what is enforced.

### Changed
- **`GATE_REFERENCE.md` split four ways, along its existing section
  boundaries.** Same content, same triggers, read in the sizes the moment
  actually needs:
  - `SESSION_START.md` (~25KB) — the session-start procedure, read once, at
    session start, and never again. `SKILL.md` Section 6 now points here.
  - `GATE_REFERENCE.md` (~29KB) — gates 1 through 5.
  - `SHIP_REFERENCE.md` (~22KB) — Gate 6 only. It is the largest of the six and
    fires once, at the end of a release; gates 1–5 have no use for the
    CI-driven path, the manual path, or the wrong-commit tag recovery, and no
    longer pay for them.
  - `AUTO_MODE.md` (~13KB) — semi-autonomous execution, loaded only when the
    user has opted in. In 2.26.0 this rode along in every read of the gate
    reference, including in manual sessions that will never use it.
- **The eight workflow templates are now eight files**
  (`WORKFLOW_DOCKER.md`, `WORKFLOW_WINDOWS.md`, `WORKFLOW_LINUX.md`,
  `WORKFLOW_HOMEASSISTANT.md`, `WORKFLOW_SCRIPTS.md`, `WORKFLOW_ANDROID.md`,
  `WORKFLOW_PYTHON.md`, `WORKFLOW_NODEJS.md`). The templates are mutually
  exclusive and the environment detection that picks one already runs, so a
  project now loads the one it matches instead of all eight.
  `WORKFLOW_REFERENCE.md` keeps everything that applies to *every* template —
  the selection and audit procedures, linting, best practices, dev releases,
  Cosign, Dependabot — and drops from ~97KB to ~40KB. Its Step 1 detection
  table now names files rather than in-page anchors.
- **All cross-references updated** across `SKILL.md`, `SHELL_REFERENCE.md`,
  `WORKFLOW_REFERENCE.md`, `hooks/README.md`, and the split files themselves:
  "session start, step N" now points at `SESSION_START.md`, "Gate 6" at
  `SHIP_REFERENCE.md`, and "Semi-autonomous mode — execution" at `AUTO_MODE.md`.

### Added
- **Round-trip discipline for semi-autonomous mode** (`AUTO_MODE.md`, "Round
  trips"). 2.26.0 named this mode's cost honestly — a chain of executed git
  commands resends the conversation on every call where a pasted block costs
  nothing — and then left it unmanaged. The mode now says how to spend less:
  chain a step's commands into one invocation (`git add -A && git commit -m … &&
  git push -u origin <branch>`) rather than one call each, and gather
  checkpoint 2's evidence (`git log`, `gh pr view`, `gh run list`, the gate
  file) in one call rather than four. With an explicit boundary: **do not chain
  across a stop.** Anything the user must see or decide between two commands —
  the commit approval, the tag block, a failed command whose output changes what
  comes next — is a boundary the chain does not cross. This removes round trips,
  never checks.
- **Batched reads at session start** (`SESSION_START.md`). Steps 1, 4, 5 and 7
  are independent read-only commands; they now chain into one invocation. Steps
  2 and 3 are questions for the user and stay separate. Nothing is skipped — a
  step that is skipped is still a step that was skipped.
- **Per-file size ceilings in `scripts/validate.sh`.** `SKILL.md` is capped at
  64KB, `WORKFLOW_REFERENCE.md` at 44KB, every other skill file at 32KB. The
  failure message names the two legitimate responses: extract a section that has
  its own load trigger, or raise the ceiling in the same commit as the growth
  that needs it.

  This exists because the 2.14.0 extraction was silently undone. That release
  cut `SKILL.md` from ~61KB to 37KB to restore the tiered design; across the ten
  releases since, it accreted back to 62KB at roughly 2.5KB per release, and
  `GATE_REFERENCE.md` doubled from 43KB to 87KB. No single release was wrong. No
  check noticed the trend. A ceiling is not a cap on what the skill may say — it
  is what makes the next addition a decision rather than a drift.
- **`scripts/validate.sh` and `scripts/build-skill.sh` now share one file
  list**, declared once at the top of each. The validator previously repeated
  the same ten filenames in three places, which is how a 21-file bundle would
  have gone wrong.

### Unchanged
No gate, rule, approval, or enforcement behavior changed in this release. The
pre-flight, the six gates, commit approval, the tag and ref-deletion carve-out,
the two tracks, the gate state file, and `hooks/gate-preflight.sh` are all
byte-for-byte as they were in 2.26.0. Three reductions considered for this
release were **rejected** for contradicting deliberate earlier decisions, and are
recorded here so they are not proposed again:
- Moving §2's gate-state mechanics out of `SKILL.md` — 2.14.0 names "gate state
  and re-derivation" as content that deliberately stays in the per-turn tier,
  all three of the gate-file discipline rules landed in 2.25.0 from a real
  postmortem, and `hooks/gate-preflight.sh` cites the re-derivation table's
  location in its deny message.
- De-duplicating the mode contract across §1, §3, §5.8 and §8 — 2.26.0 states
  the ref-write rules in all five places on purpose, and the rationale copies
  are already one or two sentences that defer to `SHELL_REFERENCE.md`.
- Moving §4.1 dependency auditing behind a load — 2.14.0 names "always-on
  security awareness" as staying resident, and 2.16.1 documents three cost
  behaviors that died precisely because their trigger was softer than a gate.

## [2.26.0] — 2026-09-19

Adds an opt-in **semi-autonomous mode**: Claude runs the git commands itself
— commits, pushes, the PR, the merge, watching CI, verification — instead of
handing over command blocks. Two checkpoints survive: commit approval,
unchanged and required for every commit, and the tag, which is still the
user's to push and now arrives with a full report of every action taken
since that approval. The tag push and ref deletions stay with the user in
both modes; a mode cannot grant credentials the remote denies. Manual mode
is untouched and remains the default. Also: native Linux sessions now get
offered Remote Control. No breaking changes.

### Added
- **Semi-autonomous mode (`SKILL.md`, "Operating modes").** Opt-in per session, in
  the user's own words ("auto mode", "semi-autonomous mode", "take it from here").
  It changes who runs most of the commands, not what has to be true before
  they run: Claude executes git in every environment — commits, branch
  pushes, the PR, the merge, watching CI, the post-ship verification, the
  tracker commits — and the between-step confirmations collapse into two
  checkpoints. What it does *not* change is the §5.8 carve-out: the tag push
  and every ref deletion still go to the user, in both modes, because the
  `403` that carve-out exists for comes from the remote and not from this
  skill. A merge in this mode therefore carries no `--delete-branch`.
  Manual mode's behavior is unchanged in every particular.
- **Checkpoint 1 — the commit approval, now carrying the release.** Gate 1's
  version-bump confirmation and Gate 5's release-notes approval fold into it,
  presented together with the diff summary, the bump and its reasoning, the
  gate line, and the full release notes. That approval covers the sequence it
  describes and nothing else — if more commits land or the notes change, it is
  presented again. Work commits get a short form with no version, notes, or
  ship plan, and no second checkpoint, because they never tag.
- **Checkpoint 2 — a full pre-tag report, handed over with the tag block.**
  The user still runs the tag, in this mode as in manual; what changes is that
  the block no longer arrives bare. Claude reports *every* action taken since
  the commit approval:
  commits with SHAs and messages, every push and whether any rewrote history,
  the PR and what happened on it, every CI run with its conclusion, the merge
  commit, each gate with the evidence that passed it, the version guard's
  result, and — the part that matters most — anything that failed, was
  retried, or went differently than what the user approved at the commit. It
  is reconstructed from evidence (`git log`, `gh pr view`, `gh run list`, the
  gate file), not from memory, and a gap that cannot be closed is stated
  rather than omitted. The tag block goes below the report in the same message,
  with the clone path asked for first if it is not known. This replaces Gate
  6's pre-ship "type ship" — it is a longer stop than that one was, not a
  shorter one, because the user is reading an account of work they did not
  watch happen and then running the tag themselves. Afterwards Claude confirms
  the tag on the remote and what it points at rather than taking "done" at face
  value. Formats for both checkpoints are in `GATE_REFERENCE.md`,
  "Semi-autonomous mode — execution".
- **Native Linux local sessions get offered Remote Control, in either mode**
  (`GATE_REFERENCE.md`, session start, step 0). One line, once per session:
  `claude --rc` (or `/rc` in an open session) keeps the terminal session as it
  is while also publishing it to claude.ai/code and the Claude desktop and
  mobile apps, so the same session is reachable from either surface with
  execution still local. The interactive form is offered deliberately —
  `claude remote-control` is server mode and leaves no local prompt, which is
  the opposite of the point. "Native Linux" is checked, not assumed: Termux
  and WSL both report `Linux` from `uname -s`, and neither qualifies. It
  changes nothing about gates, tracks, or the mode.
- **A `Mode:` row in `.claude/dev-skills-gates.md`.** The mode is session
  state, so it lives where session state lives rather than in conversation
  history that compaction can drop. Written at session start as `manual`,
  rewritten when the mode changes, read back with the rest of the file: a
  session that finds no `Mode:` row is manual. Semi-autonomous mode never carries
  into a new session — a handoff summary's `Mode:` line records what the last
  session ran in without opting the next one in.
- **Stop conditions, written down as a table** (`GATE_REFERENCE.md`). A
  failed operation falls back to manual behavior for that operation while the
  session stays semi-autonomous: a blocked gate, a `403` on a push or tag push, a
  `src refspec` failure, CI failing on the PR, a failed release run, a
  Critical or High finding, or any decision with more than one defensible
  answer. The mode is semi-autonomous by design — it removes ceremony, not
  judgment.

### Changed
- **Tag and ref-deletion blocks no longer carry a `cd`, and no longer trigger
  a clone-path question.** The path was the one line in those blocks the user
  could not copy as given — Claude does not know it in a remote container,
  which is exactly where the block is always handed over — so it asked, which
  put a question in front of the one command someone releasing a tag already
  knows how to run. Now the reminder goes in the prose above the block ("run
  this from your local clone of the repo") and the block itself is copyable
  verbatim. With the `cd` gone, nothing in those blocks varies by shell
  either: they are plain single-line `git` commands, so remote container
  sessions that skip the shell question at session start never need to come
  back and ask it. `SHELL_REFERENCE.md`'s section on this is rewritten around
  the new rule, and the general "always start with `cd`" rule for presented
  blocks now names its two exceptions — commands Claude executes itself, and
  these. Blocks on a local session, where Claude knows the real path, are
  unchanged.
- **Section 1 now names both "auto modes" and refuses both.** The existing
  rule covered the Claude Code harness's auto mode; the skill now has one of
  its own, and the bullet distinguishes them and states that neither relaxes
  commit approval. Section 1's step 6 gained the semi-autonomous branch: the
  approval in step 5 is what licenses Claude to execute the sequence it just
  described, and nothing beyond it.
- **Ref-write rules are stated as mode-independent, in all five places that
  describe them.** `SKILL.md` §5.8, `SHELL_REFERENCE.md`, `GATE_REFERENCE.md`
  Gate 6 and session start, and `WORKFLOW_REFERENCE.md`'s dev-release section
  now all say the same thing: creating a tag ref and deleting any ref go to
  the user in every environment and in both modes. A mode describes how much
  ceremony the user wants; it says nothing about what credentials the remote
  will honour, and the `403` comes from the remote. Deleting a release,
  force-pushing, and rewriting history keep their own explicit approval on
  top; re-pushing a tag is a delete plus a create, so both halves go to the
  user.
- **Gate 6's safety checks are explicitly not ceremony.** The merge
  confirmation (state reads `MERGED`, CI green *on the merge commit*) and the
  version guard run in semi-autonomous mode too — the guard as a check Claude
  performs before `git tag` rather than a `grep` chained into a block the
  user pastes. They existed to stop a tag landing on the previous commit, not
  because a human was about to paste something.
- **Pre-release tags follow the same rule** (`WORKFLOW_REFERENCE.md`, "Dev
  releases"): the user pushes them in both modes, with the pre-tag report above
  the block in this one, and either way a `-dev`/`-alpha`/`-beta`/`-rc` tag is
  a release sequence with all six gates, because it still publishes an
  artifact. The only thing it relaxes is the branch.
- **The enforcement hook needs no change and covers more.** In semi-autonomous
  mode the commits, pushes, PR and merge arrive as tool calls
  `hooks/gate-preflight.sh` inspects rather than as blocks the user pastes. The
  tag push and ref deletions stay in the uncovered half in both modes, since
  they are exactly the operations handed to the user's own terminal.
  `hooks/README.md` says so.
- **Session banner and status output name the mode**, alongside the track, so
  it is visible on every tracker display rather than only when it changed.
  Handoff summaries (§5.6/§5.9) carry a `Mode:` line for the same reason.
- **The cost trade is stated once, not repeatedly** (§5.8): a pasted block
  costs nothing while a chain of executed git commands resends the
  conversation each round trip, so semi-autonomous mode buys autonomy with
  tokens. Mention it when the user opts in, then drop it. `SKILL.md` grew
  ~7KB for the mode contract, which is a real per-turn cost and is reflected in the
  README's size table; the execution detail went into `GATE_REFERENCE.md`,
  which loads on demand.

## [2.25.0] — 2026-09-18

Distilled from a postmortem on a real dev-skills session: ten specific
failure modes the gate workflow itself produced, plus new handling for
building Docker in a web container and a pass over release-workflow
efficiency. No breaking changes.

### Added
- **A web/remote container that can't actually build Docker gets a real
  choice, not a silent guess.** Scoped to projects with a Docker build
  signal. Session start now measures `docker info` (daemon reachability)
  instead of `which docker` (binary presence only) — the two look identical
  until something tries to build, which is exactly how this was found: the
  CLI was present, the daemon wasn't. When the daemon isn't reachable in a
  web container, Claude now says so plainly and offers either a work commit
  now (finish Gate 2 later on a machine with a working daemon) or the
  existing CI-only BUILD path. Any Docker container started for Gate 2
  testing — the handoff offer or the new never-run-step check below — must
  be stopped and removed once its purpose is served; Section 8's session-end
  checklist now checks for orphaned test containers as a backstop.
- **Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/).**
  `SKILL.md` §1.1 has the type list (`feat`/`fix`/`docs`/`chore`/etc.) and the
  breaking-change (`!`, `BREAKING CHANGE:`) convention. Gate 1 (VERSION) now
  reads the commit types since the last tag as a signal for the bump —
  `feat`→MINOR, `fix`-only→PATCH, any breaking-change marker→MAJOR — and
  confirms with the user rather than asking cold. This is a different axis
  from `CHANGELOG.md`'s Keep a Changelog format, which stays hand-written.
- **The out-of-date-skill warning is now the loudest thing this skill does.**
  A behind copy gets a bracketed, warning-lined block as the literal first
  line of the first message — nothing above it, never folded into the
  banner. If the user continues anyway, a compact `⚠️ outdated` tag now
  stays on every later gate-tracker display for the rest of the session
  instead of disappearing after the first warning.
- **A release-workflow step that's never actually run gets proven before a
  tag depends on it.** New Gate 2 rule: before a tag push is about to
  exercise a release step with no track record in this repo (first registry
  login, first signing step, an ancestor-fallback path), copy it out of
  `release.yml` and dry-run it locally against the built artifact if the
  tooling allows. Keep a short "unproven" note for anything that can't be
  exercised this way and carry it forward release to release until it
  actually runs once for real.
- **Three standing checks when fixing a Critical or High in Gate 3:**
  reproduce the failure before writing the fix and look for sibling paths
  into the same bad state once it's fixed; flag any existing test whose
  assertions encode the insecure behavior as correct (a green test isn't
  proof — one was found treating a locked resource as "no key," not "access
  denied"); confirm every new regression test actually fails with the fix
  reverted before trusting it as coverage.
- **A build/test run only counts as Gate 2 evidence if the tree didn't move
  under it.** `git status --porcelain` and `git rev-parse HEAD` are now
  captured before and after the run; a mismatch means the gate is still
  pending, not a pass to keep. Two ~9-minute suite runs were previously
  thrown away this way in one session with nothing enforcing the check.
- **The release-track rule moved from a one-off gate-file note into
  `SKILL.md` itself.** A merge to the default branch with no version bump,
  artifact, tag, or publish behind it is a work commit, explicitly, with
  RELEASE/SHIP marked ➖ N/A and the reason stated — not release-track by
  default because it touched `main`. When a repo's own convention here is
  genuinely unclear, the skill now asks once at session start with
  `AskUserQuestion` instead of surfacing it as a mid-PR aside.
- **Workflow review checklist gained an item** for a release job re-running a
  check (lint, shellcheck, the full suite) its own gate job already required
  CI to have passed for that exact commit — the redundant-check pattern this
  release found and fixed in two templates (below).

### Fixed
- **`hooks/gate-preflight.sh` read only a gate row's first line**, for both
  the ✅/➖ status check and the BUILD `handoff` annotation check. A status
  symbol or annotation that wrapped onto a continuation line — which happens
  routinely, since gate rows carry explanatory text — read as absent and
  blocked real work over formatting, not missing work. The hook now reads
  the full row (the gate's line plus every continuation line up to the next
  gate or a blank line) for both checks. Reproduced against a synthetic gate
  file: the old `grep | head -1` logic missed a `handoff` annotation on a
  wrapped line; the fixed `gate_block()` awk helper finds it, and still
  correctly denies when the annotation is genuinely absent.
- **Proceeding without acting on the local-artifact-handoff offer now
  counts as declining it**, recorded with the user's own words, instead of
  leaving BUILD waiting on an explicit decline that was never going to come.
- **The SHIP gate's own record can no longer stay uncommitted.** Both the
  CI-driven and manual Gate 6 paths now end with committing and pushing the
  gate-state file's SHIP ✅ update — found happening live in this repo: the
  v2.24.0 record sat uncommitted in the working tree while the release had
  actually shipped.
- **Gate-file rows stay short and stay current.** New `SKILL.md` §2 rules:
  keep a row to a few lines (the long write-up belongs in the commit message
  or `CHANGELOG.md`, which already persist it — not duplicated in the
  tracker), and close or delete a section as part of the VERSION/SHIP step
  that absorbs its work, not a separate cleanup pass. One session's tracker
  went from 399 lines back to 681 in four hours without this.
- **Two release templates (Linux, script-collection) re-ran shellcheck in
  the release job** even though their own gate job already required CI's
  identical check to have passed for that commit — pure re-proof, removed.
- **The Node.js release template was stale**: it said npm didn't support
  OIDC trusted publishing and required an `NPM_TOKEN` secret. npm trusted
  publishing has been GA since July 2025 (verified against npm's current
  docs, not recalled). The template now uses OIDC by default (`id-token:
  write`, no token to manage) with the token approach as an explicit
  fallback for registries or configurations without trusted-publisher
  access.

## [2.24.0] — 2026-09-17

### Added
- **Every release workflow template now verifies the tag matches the version
  declared in the tagged commit, not just that the commit is merged and
  green.** Found when a stable tag pushed before its release PR merged
  landed on the previous version's commit — already on the default branch,
  already CI-green — and passed both existing checks while publishing the
  old code under the new tag. `WORKFLOW_REFERENCE.md` gets the check (with a
  per-ecosystem extractor: `package.json`, `pyproject.toml`, a manifest, a
  `VERSION` file, a `.csproj`, `build.gradle*`) in all eight release
  templates, an exemption note for tag-derived/computed versioning
  (`setuptools-scm`, `git describe`-based `versionName`), and a
  checkout-less API-fetch form for gate jobs that never check out the repo.
  The workflow review checklist and audit's Critical severity list now flag
  a release workflow with no tag/version match check the same way they
  already flag a missing tag-on-default-branch check — it's the same class
  of failure: something gets published that was never the release.
- **Gate 6 no longer hands over the tag-push block on trust that the merge
  landed.** `GATE_REFERENCE.md` now requires confirming the PR state reads
  `MERGED` and that CI passed for that exact commit *before* describing or
  presenting the tag commands — describing the step in words is the
  correct behavior until both hold. The tag block itself now carries a
  version guard chained with `&&` (never a bare `exit`, which would close
  the user's interactive shell instead of just stopping the chain), reusing
  the same extractor the release workflow uses rather than a second
  hand-rolled check that can drift from it. An unqualified "pushed" is
  no longer treated as verified: SHIP confirms the tag's target commit,
  not just that a tag by that name exists on the remote.
- **A recovery runbook for a tag published on the wrong commit**, under
  Gate 6: cancel the run immediately (a warm-cache image build can reach
  its push step in well under a minute), record what already went out
  before cleaning anything up, delete the GitHub release with approval,
  hand the tag deletion to the user (ref writes stay theirs), land the
  real release and re-tag, and note that floating tags self-correct on the
  next build while a registry version already pushed under the wrong tag
  usually can't be deleted with the credentials a session has
  (`delete:packages` is a scope session tokens typically lack).

## [2.23.0] — 2026-09-17

### Fixed
- **`WORKFLOW_REFERENCE.md` claimed Dependabot security updates "need no
  configuration."** False: security updates (advisory-driven PRs) are a
  repository setting — Settings → Code security → Dependabot alerts and
  Dependabot security updates — completely separate from `dependabot.yml`,
  which only controls scheduled version updates. A repo can run a correct
  `dependabot.yml` for months with alerts disabled and get zero CVE coverage
  while its "Bump X" PR queue looks like security maintenance. `SKILL.md`
  §4.1's "Automate the watch" bullet had the same gap — it now names both
  halves and requires Claude to check `GET /repos/{owner}/{repo}/dependabot/alerts`
  and surface a `403` (alerts disabled) as a Gate 3 finding.

### Added
- **`hooks/gate-preflight.sh` now enforces the local-artifact-handoff offer,
  not just the prose in Gate 2.** For a repo with a Docker/.exe/.apk build
  signal (`Dockerfile`, `.csproj`/`.sln`, or an Android Gradle project), the
  hook denies a BUILD gate marked ✅ unless the tracker line also carries a
  `handoff` annotation (`handoff offered, user tried it` /
  `... user declined to try it` / `handoff n/a (remote container / Termux
  session)`). The hook cannot see the conversation where the offer happens,
  only the tracker file, so this closes the gap where a build could be marked
  passed while the mandatory offer from 2.22.0 was silently skipped.
- **"Absence of a verdict is not a verdict."** The re-derivation table's BUILD
  row, and a new paragraph in `SKILL.md` §2, call out that a check list with
  zero runs (not red — *empty*) is ⬜, never a pass. An empty result reads
  like success in a way a failure never does.
- **Gate 2 (BUILD) gets a third state: CI-only.** Previously only ➖ N/A (no
  build system) or a hard block existed, with no way to represent "a real
  build system exists but this environment structurally cannot run it" (no
  SDK, a blocked registry, wrong host OS). CI-only is permitted only when the
  obstacle is stated concretely, the CI verdict covers the exact merged tree,
  and everything checkable locally was checked.
- **Workflow review checklist now verifies SHA pins resolve to their claimed
  tag**, not just that a SHA is present. A pin matching no tag is silently
  broken (the job never runs); a pin matching a *different* tag than its
  comment is a suppressed upgrade, since Dependabot reads the comment, not
  the SHA, to decide what to offer next.
- **Note on driving Dependabot PRs from an agent.** `@dependabot rebase`
  posted via the GitHub API or an MCP tool does not fire — the mention
  arrives with separators inserted and Dependabot's listener never matches
  it, silently. `update_pull_request_branch` ("Update branch") is the
  working equivalent.
- **The `minor-and-patch` Dependabot group's "low risk" comment is corrected**
  to "one review, not one risk class" — a minor library bump can still
  require a major toolchain change (observed: a minor `androidx` bump
  demanding an AGP major bump and a `compileSdk` change). `SKILL.md` §4.1
  gets the same clarification.
- **"Default branch" is now defined as whatever the remote reports, never an
  assumed `main`/`master`.** Both the release-sequence trigger in `SKILL.md`
  §2 and the branch-check step in `GATE_REFERENCE.md` now say to confirm the
  actual default branch (`git remote show origin`, or `gh repo view --json
  defaultBranchRef`) rather than pattern-match a name — some repos use an
  unconventional default, and some have no separate long-lived branch at all.

All findings in this release trace to a single real session (clearing a
Dependabot PR queue on an Android project) rather than being inferred from
reading the skill.

## [2.22.0] — 2026-09-16

### Added
- **Gate 2 (BUILD) now requires a mandatory local-artifact-handoff offer for
  compiled outputs, before the gate passes.** A green smoke test proves the
  code runs; it never proved a human could actually get their hands on the
  build. For Docker images, Windows `.exe`, and Android `.apk`, Claude must
  now offer — every time the build changes, not just once per session — a
  concrete way to try the real artifact: a local folder path for `.exe`/`.apk`
  downloads, or `docker load`/`docker run` instructions for images. The offer
  can be declined per build, but never skipped silently.
  Scope is environment-gated: the full offer (including Docker) applies only
  on a local session with a Linux host shell; a local Windows host gets the
  narrowed `.exe`/`.apk` offer with no Docker instructions; remote container
  (cloud) and Termux (mobile) sessions are unaffected — they already ship
  through the existing CI-driven release path (Gate 6).

## [2.21.1] — 2026-09-16

### Fixed
- **`release.yml`'s "Build artifact" step hand-rolled its own `zip` with a
  hardcoded file list, independent of `scripts/build-skill.sh`.** Adding
  `SECURITY_WINDOWS.md`, `SECURITY_LINUX.md`, `SECURITY_ANDROID.md`, and
  `QUALITY_ANDROID.md` in 2.21.0 updated `build-skill.sh` and `validate.sh`
  but missed this second, independent copy — so the v2.21.0 GitHub release
  published a `dev-skills.skill` missing all four new files (6 of 10, caught
  by post-ship verification, not before). The workflow now calls `bash
  scripts/build-skill.sh` instead of reimplementing it — the exact "CI
  reimplements the build instead of calling the project's own script"
  antipattern this project's own Structure best practices warn against.
  v2.21.0's release asset is superseded by this version; the source at that
  tag was always correct, only the packaging step was broken.

## [2.21.0] — 2026-09-16

### Added
- **Platform-specific security and quality patterns split into their own
  files.** `SECURITY_REFERENCE.md` and `QUALITY_REFERENCE.md` previously
  loaded every Windows, Linux, and Android pattern on every Gate 3 scan and
  audit, regardless of the project's actual platform. Windows, Linux, and
  Android content now lives in `SECURITY_WINDOWS.md`, `SECURITY_LINUX.md`,
  `SECURITY_ANDROID.md`, and `QUALITY_ANDROID.md` — loaded conditionally,
  alongside the (now cross-platform-only) core files, once project
  environment detection (`WORKFLOW_REFERENCE.md` Step 1) identifies the
  platform. A Linux-only project now loads roughly 40% less of
  `SECURITY_REFERENCE.md`'s former content. `SKILL.md`, `GATE_REFERENCE.md`,
  `build-skill.sh`, and `validate.sh` all updated to know about the four new
  files.
- **Release workflows now gate on CI success, not just branch ancestry.**
  Every generated release template (Docker, Windows, Linux, Home Assistant,
  Scripts, Android, Python package, Node.js) previously only checked that the
  tag was on the default branch — which proves the commit was merged, not
  that CI ever ran against it or passed. Each template's `release` job now
  `needs: gate`, a new job that checks both: the existing branch-ancestry
  check, and a new poll of `ci.yml`'s run status for the exact commit SHA
  (waiting up to 30 minutes for an in-flight run, since tagging right after
  pushing is normal). A tag on a commit whose CI went red no longer publishes
  the same way a green one does.
- **`WORKFLOW_REFERENCE.md` gains a "Workflow linting" section** with a
  ready-to-use `lint-workflows.yml` template (`actionlint` over
  `.github/workflows/**`, binary pinned by version and verified by published
  checksum since it isn't a GitHub Action). Offered alongside Dependabot
  whenever a workflow is created or audited — it's what lets a CI build
  check safely exclude `.github/workflows/**` from its own trigger paths.
- **Script-injection guidance added to Template best practices.** Templates
  and the workflow audit checklist now flag `${{ github.ref_name }}` (or any
  branch name, PR title, or other attacker-influenceable value) interpolated
  directly into a `run:` script instead of passed through `env:`.
- **Reliability notes:** `branches: ['**']` instead of a bare `push:` on CI
  triggers (a bare `push:` also matches the tag push that fires the release
  workflow, running the suite twice), `paths-ignore` for docs-only changes
  paired with a `workflow_dispatch` escape hatch for the release gate's edge
  case, and `DEBIAN_FRONTEND=noninteractive` around `apt-get install` on
  `ubuntu-latest` jobs.
- **Docker workflow gains a floating-tag safety note** — how to guard a
  hand-rolled `:dev`/`:latest`-style tag against ever moving backward
  (compare against every existing tag of its own kind, not just the commit
  being built), for projects that add a prerelease channel beyond this
  template's default `docker/metadata-action` semver tagging.
- **Workflow audit checklist** updated to flag all of the above during
  `audit my workflows`.

## [2.20.0] — 2026-09-16

### Added
- **Session start now checks the skill's own currency.** `GATE_REFERENCE.md`
  gains a mandatory version check, run every session before anything else:
  the installed `SKILL.md` version is compared against the latest tag on
  `darthrater78/claude-vibe-skills`, read directly via `git ls-remote`
  (never a cached clone, never a number from memory). An outdated copy stops
  the session with a warning above the banner and an explicit
  "continue on the outdated copy, or update first?" — the session does not
  proceed to "What are we building?" until that's answered. A network-check
  failure (offline, sandboxed) is a single skip notice, not a hard block.
  `SKILL.md` Section 6 and the session banner reference the new check.

## [2.19.0] — 2026-09-16

### Added
- **Dependency currency and CVE freedom is now a stated requirement.**
  `SKILL.md` Section 4.1 opens with it: every dependency must be a current
  release with no known CVEs, direct and transitive. Previously the section
  only listed things to "check" when adopting a package, with no statement of
  what the check had to conclude.
- **Dependencies are audited for the life of the project, not only when added.**
  Section 4.1 splits into "when adding a package" and "for the life of the
  project". The manifest is re-audited on every security gate — the pinned
  version stands still while advisories accumulate against it, which is how a
  project that passed its gates still meets a wall of Dependabot PRs.
- **"Never write a version number from memory."** A model pins the version it
  saw in training, which is months or years stale the day it is written, so a
  brand-new project is born outdated. Section 4.1 and `SECURITY_REFERENCE.md`
  now require looking the current release up, with the one-line command per
  ecosystem (`npm view`, `pip index versions`, `cargo search`, `go list
  -m -versions`, `dotnet package search`).
- **Gate 3 audits the dependency tree as a mandatory step.**
  `GATE_REFERENCE.md` gains an audit-tool table covering Node, Python, Rust,
  Go, .NET, Java and `osv-scanner`, a required finding format (advisory ID,
  package, installed version, fixed version), and an explicit rule that a
  missing audit tool is reported rather than passed in silence.
- **`SECURITY_REFERENCE.md` dependency section**, replacing "Python — pinned
  dependencies": pinned / current / CVE-free as three separate properties with
  worked bad-and-good examples, the audit command per ecosystem, and how to fix
  a transitive advisory by moving the parent forward rather than pinning the
  child behind the resolver's back.
- **Dependabot recommendation covers package ecosystems.**
  `WORKFLOW_REFERENCE.md`'s config template previously watched only
  `github-actions`, so a repo could follow it exactly and still have nothing
  watching its application packages. It now carries a second `updates:` entry
  with grouped minor/patch bumps, ungrouped majors, and a note that security
  PRs only arrive for ecosystems that have an entry.

### Changed
- **A Critical or High advisory in any dependency is a Gate 3 hard stop**,
  alongside hardcoded secrets and SQL injection. Dependency risk was previously
  representable only as 📝 Medium "unpinned deps", so a pinned-but-vulnerable
  package passed the security gate clean. Where no upstream fix exists, the gate
  does not pass silently — the advisory and the options are surfaced for the
  user to decide on the record.
- **The security scan reports code and dependency findings separately**, so a
  clean scan of hand-written code can no longer stand in for an unaudited
  manifest.
- Medium severity now also covers dependencies carrying a Medium/Low advisory,
  and dependencies several majors behind current with no advisory yet.

## [2.18.0] — 2026-09-11

### Added
- **`WORKFLOW_REFERENCE.md`.** New on-demand reference for GitHub Actions
  workflows, loaded when a CI workflow is missing (Gate 6 detection) or the
  user asks for workflow help. Two procedures:
  - **Workflow audit (Section 9.1)** — a severity-graded review of existing
    `.github/workflows/*.yml` against a 14-item checklist, plus CI/local-dev
    drift detection.
  - **Guided workflow creation (Section 9.2)** — detects the project's
    environment, asks every configuration question in one turn, and
    generates a template the user reviews before anything is written.
  - Eight environment templates (each with CI + release workflow): Docker,
    Windows, Android, Linux, Home Assistant, scripts, Python, and Node.js —
    all with SHA-pinned actions, least-privilege `permissions:`,
    `persist-credentials: false`, concurrency groups, and timeouts.
  - Pre-release/dev builds (`v1.0.0-dev.1` tags from feature branches),
    optional Cosign image signing, and a Dependabot config template for
    keeping pinned action SHAs current.
- New trigger phrases in `SKILL.md`'s frontmatter: "create a workflow",
  "set up CI", "add GitHub Actions", "add CI/CD", "audit my workflows",
  "review my CI".

## [2.17.0] — 2026-09-10

### Added
- **Subagent model delegation (Section 5.4).** New cost-discipline rule: when
  spawning subagents via the Agent tool, use the cheapest model tier that fits
  the task — Haiku for lookups and searches, Sonnet for code work and review,
  Opus/Fable only when the main session is already approved above the Sonnet
  ceiling. Includes a tier table and four rules, the hardest being that a
  subagent can never run on a more expensive model than the main session is
  approved for.

### Changed
- Existing sections 5.4–5.8 renumbered to 5.5–5.9. All ~25 cross-references
  across SKILL.md, GATE_REFERENCE.md, and SHELL_REFERENCE.md updated.

## [2.16.1] — 2026-09-08

### Fixed
- **Three cost-discipline behaviors were unreachable and had never fired once.**
  Sections 5.5, 5.6 and 5.8 were each written as an *offer* gated on a condition
  the model could not observe, so in practice none of them ever ran. Reported by
  a user who had never seen any of the three.
  - **§5.5 phase transitions** triggered on "when work shifts phase" — a pure
    judgment call, which loses every time to the system prompt's bias toward
    continuing without stopping. Replaced with three observable events: a
    release sequence reaching ✅/➖ across all six gates, the user opening work
    unrelated to the current tracker with no release in flight, or the
    conversation having been compacted. The offer is now a one-line statement of
    the observation and its reason, not an open question that is easy to drop.
  - **§5.6 token estimate** triggered on "when a task wraps up" and then handed
    back an escape hatch — *"Skip for trivial exchanges."* Re-anchored to the
    session-end checkpoint (§8), which already has a firm trigger, and added
    there as step 6. The only skip condition is now the one §1 already uses for
    gates: the session modified no tracked file. "This felt like a small task"
    is explicitly not a skip condition.
  - **§5.8 usage-limit handoff** watched for a context budget below ~2M. On
    Claude Code for web that figure starts at 15M every session and effectively
    never falls, so the check was structurally dead. Re-anchored to signals that
    do occur: an explicit system notice about overage or rate limits, the user
    saying they are low, or a compacted conversation. A visible low number still
    counts, but its absence is no longer a reason to stay silent.
- **The session banner's release-notes link pointed at the previous version.**
  `GATE_REFERENCE.md` hardcoded the v2.16.0 release URL, which Gate 1 requires to
  track the current version.

### Changed
- **The handoff format is defined once.** §5.5 and §5.8 carried near-identical
  copies; §5.8's was the better of the two (it included gate status and shell
  environment). The richer version is now canonical in §5.5 and referenced from
  §5.8.
- **README restructured for readability.** Added a table of contents and a
  "What's new" section; moved "The six gates" from position 10 to position 5,
  ahead of the enforcement mechanics that depend on it; split "Two tracks" into
  its own section; added a worked example of a shortcut interception and a gate
  state file; folded deep rationale into three `<details>` blocks; moved release
  CI internals into a "For maintainers" section. No behavioral claims changed
  except the cost-discipline corrections above.

## [2.16.0] — 2026-09-08

### Added
- **Windows security coverage brought to parity with Linux and Android.** A
  prior Gate 3 pass on a Windows desktop app checked a URL-opening call for
  injection, found none, and marked it safe — missing that the app's
  `requireAdministrator` manifest meant the browser it launched came up
  elevated. The pass was faithful to the reference; the reference had no
  Windows privilege section to check against. The gap was wider than that one
  rule: `SECURITY_REFERENCE.md` advertised eight Windows checks in its
  flag-on-sight list but carried worked examples for only three (PowerShell
  injection, UNC paths, credential storage), so the other five were checks in
  name only — Gate 3 loads that file to pattern-match against. Six new
  sections, each with the bad/good pair the rest of the file uses:
  - **Windows — UAC and process elevation.** `requireAdministrator` hands the
    admin token to *every* process the app launches, so an ordinary "open this
    link" call opens an elevated browser. Covers the `asInvoker` default, the
    `explorer.exe` re-launch that drops back to the shell's integrity level,
    validating the scheme before handing anything to `explorer.exe` (it will
    run a file path or an `.exe` just as readily), and elevating a single
    helper with `Verb = "runas"` instead of the whole app
  - **Windows — DLL search-order hijacking.** `SetDllDirectory("")` plus
    absolute loads; `DefaultDllImportSearchPaths` for P/Invoke
  - **Windows — registry security.** `HKLM` keys with default ACLs as a
    code-execution path into an elevated process, and validating values read
    back before acting on them
  - **Windows — service configuration.** The unquoted `binPath=` privilege
    escalation, and virtual accounts over `LocalSystem`
  - **Windows — code signing and execution policy.** Signing with a timestamp
    rather than reaching for `Set-ExecutionPolicy Bypass`, and verifying a
    signature before shipping
  - **Windows — reserved names and path limits.** Device names with or without
    an extension, trailing dots and spaces stripped by Win32, case-insensitive
    path comparison
- **New flag-on-sight rule: elevation.** The Windows rule list in
  `SECURITY_REFERENCE.md` had no entry for the app manifest at all. It now
  leads with one, so the check fires as code is written and not only when
  Gate 3 runs. The services rule also gained the `binPath=` quoting
  requirement
- `SKILL.md` §4.2 now names UAC elevation in the Windows category list, which
  previously ran PowerShell → UNC → DLL → registry → services → signing →
  reserved names with the privilege model missing from the middle
- **`scripts/build-skill.sh`.** `validate.sh` compares the `.skill` bundle
  against its source, but nothing in the repo rebuilt that bundle and
  `CONTRIBUTING.md` never mentioned it — so a contributor who followed the
  documented workflow could not get a green run no matter how correct their
  changes were. The script rebuilds the bundle deterministically with LF entries
  at the archive root, and CONTRIBUTING now names it as step one of validation
- **Git Bash spawn stalls are now a documented, non-blocking condition.**
  `SHELL_REFERENCE.md` gains "Git Bash stalls on spawn-heavy scripts". Git Bash
  emulates `fork()` rather than calling it, and `validate.sh` spawns a few
  hundred subprocesses across its per-file loops — enough that the script
  stalls partway through, with no error and no exit, at a position that moves
  between runs. Every command it stalls on runs fine individually, so the
  natural readings are both wrong: it is not a defect in the script, and a
  partial run is not a pass. The section gives the recognition shape (partial
  output, `137`/`124` on kill, non-reproducible position), prescribes running
  the script in split invocations under `timeout`, and requires that the split
  cover every section and be recorded as split in the gate state file. It also
  closes the tempting exit: deferring the check to CI converts a pre-commit
  gate into a post-commit report, which is precisely what Gate 2 exists to
  prevent. WSL is offered as the durable fix, not as a precondition — a split
  run is a complete local verification on its own
- `GATE_REFERENCE.md` Gate 2 now points at that section, so the guidance is
  found from where the stall actually happens rather than only by someone
  already reading the shell reference

### Changed
- **§5.7 moved out of the every-turn path.** `SKILL.md` is resent on every
  request, and §5.7 "Git command presentation" had grown to 6.6KB — the largest
  subsection in the file, and larger than the six gates it supports. Almost all
  of it (the 403 rationale, the one-block rule, the `cd` rule, the never-bare-
  `git push` rule, remote verification) is only needed at the moment a command
  block is written, which is exactly when `SHELL_REFERENCE.md` is loaded
  anyway. What stays in `SKILL.md` is the routing decision, the tag and
  ref-deletion carve-out, and the rule that 🚀 SHIP is not ✅ until the tag is
  confirmed on the remote. `SKILL.md` drops 40KB → 36KB, about 1k tokens off
  every request; `SHELL_REFERENCE.md` grows 5KB → 9KB on demand. No rule was
  removed
- `GATE_REFERENCE.md` step 0 quoted §5.7 by its pre-2.15.2 name ("Tag pushes
  are the one exception") with an unclosed quotation mark. Now quotes the
  current heading

### Fixed
- **A CRLF checkout broke both the build check and the pre-flight hook.** The
  repo had no `.gitattributes`, so `core.autocrlf=true` gave every Windows
  clone a CRLF working tree. Two things broke, and both failed in ways that
  pointed somewhere else:
  - `scripts/validate.sh` compares the `.skill` bundle (always LF) against
    the working tree byte for byte. On Windows all five files reported
    "differs — rebuild the bundle" no matter how freshly the bundle had been
    built, so Gate 2 was unrunnable on the platform most likely to be editing
    the skill, and every green run this repo has had came from a Linux container
  - `hooks/gate-preflight.sh` is invoked directly by `settings.example.json`,
    so a CRLF shebang makes it die with `bad interpreter`. The repo shipped a
    gate-enforcement hook that silently failed to load on Windows

  `GATE_REFERENCE.md` Gate 6 already prescribes the fix for other projects —
  "fix it in the repo, not with a `dos2unix` step" — so the repo now follows
  its own rule with `* text=auto eol=lf`. `validate.sh` keeps its strict
  byte-exact comparison and gains a second pass on the failure path only, to
  say "this is a CRLF checkout" instead of misreporting a current bundle as
  stale

## [2.15.2] — 2026-09-08

### Fixed
- **The 403 ref-write carve-out only named tags.** Section 5.7 routed tag
  pushes to the user because Claude's credentials are commonly denied on
  `refs/tags/*`, but the same denial applies to deleting *any* ref — a branch
  delete (`git push origin --delete <branch>`) gets the identical `403` from a
  token that pushes commits and creates tags without issue. The carve-out is
  now framed as one principle with two faces (creating a tag ref, deleting any
  ref), not a tag-only special case, so a denied branch deletion is recognized
  and handed to the user instead of retried or worked around
- **The tag block asked for a shell it didn't need.** 2.15.1 fixed remote
  sessions skipping the shell question entirely, but still asked for a 7-way
  shell choice before presenting the tag block. Everything in that block below
  `cd` is a plain single-line `git` command — no heredocs, no shell-specific
  syntax — identical in all seven shells. Only the `cd` line varies, and a
  quoted path (`cd "<clone-path>"`) parses the same way regardless of shell.
  Remote sessions now ask only for the clone path
- **`git branch -r` had the same staleness flaw as `git tag -l`.** 2.15.0
  fixed ref-state reads for tags (`git ls-remote --tags origin` instead of the
  local-only `git tag -l`), but the "detect what's already done" step still
  read branches with `git branch -r` — cached remote-tracking refs that go
  stale the moment someone else pushes or deletes a branch. It now reads
  `git ls-remote --heads origin`, matching the tag-side fix
- **Missing troubleshooting entry: `src refspec … does not match any`.** Two
  sessions misread this git error as the credential `403` denial covered by
  the tag-push carve-out. It's unrelated — it means `git tag v1.2.3` was never
  run, or was run from a different directory than the one being pushed from,
  so there's no local tag for `push` to send. `GATE_REFERENCE.md` Gate 6 now
  calls this out explicitly, with the fix (re-run `git tag` from the clone
  path, then push)
- Nit: `SHELL_REFERENCE.md` cited the session-start procedure two different
  ways (`GATE_REFERENCE.md, session start, step 0` vs. `Section 6, step 0`).
  Unified on the first form

## [2.15.1] — 2026-09-08

### Fixed
- **Remote container sessions asked for a shell too late to ever ask at all.**
  Session start skips the shell question on remote containers, on the reasoning
  that Claude runs every git command in the container's own bash. 2.15.0's
  tag-push carve-out broke that reasoning: a remote session that reaches Gate 6
  now *always* hands the user one block to run on their own machine, and that
  block needs their shell's `cd` syntax and a real clone path — neither of which
  was ever collected. The result was a tag block opening with a literal
  `cd <your-repo-path>` placeholder, in the one block a user cannot skip and
  must run by hand. The question is now deferred rather than skipped: remote
  containers ask for shell and clone path at the moment a tag block is due, so
  sessions that never release are still never asked. Found while presenting the
  v2.15.0 tag block — the release that introduced the carve-out

## [2.15.0] — 2026-09-08

### Added
- **Local development workflow detection.** Session start (step 6) now detects
  two distinct workflows instead of one, because different gates depend on
  each. The **local dev workflow** — `scripts/`, `Makefile`, `package.json`
  scripts, `gradlew`, `tox.ini`, `CONTRIBUTING.md` build instructions — is what
  **Gate 2 (BUILD)** runs; it is the only thing that turns "the code should
  work" into "the code was run." The **CI workflow** splits into a build check
  (validates Gate 5's PR) and a release workflow (fired by Gate 6). Each missing
  piece is now surfaced against the gate it breaks, rather than reported as a
  generic absence
- **Drift check between the two.** When a project has both, CI is expected to
  invoke the project's own scripts rather than reimplement the build inline. A
  CI job carrying a hand-rolled copy of the build tests something the developer
  never runs locally, and the two diverge silently until a release breaks
- **A standard CI git flow, with a platform table for Linux, Windows, and
  Android.** Gate 6's CI-driven path previously documented Android signing as
  though it were the general case. The git sequence — merge, checkout, pull,
  tag, push, verify — is now stated as identical on every platform, with a table
  covering what actually differs: runner, release build command, artifact type,
  signing secrets, job shell, and the platform-specific ship failure (debug or
  unstripped on Linux, unsigned or self-signed on Windows, debug-signed on
  Android). Adds the two cross-platform traps that produce a release that looks
  fine and is not — CRLF line endings on Windows runners, and case sensitivity
  differing between Linux and Windows runners

### Fixed
- **`git tag -l` was the wrong command, and it was reading tag state in three
  places.** It lists *local* tags, and a fresh clone — every remote container,
  and any `--no-tags` or shallow checkout — has none, so it returns empty on a
  repo with a hundred tags. Gate 1's previous-version check, Section 2's
  re-derivation table, and Section 8's session-end check all used it, which made
  each of them report every prior version as untagged. A check that fires on
  everything is a check nobody reads, and a genuine missing tag hides in that
  noise. All tag reads now use `git ls-remote --tags origin`, which Gate 6's
  post-ship verification was already using — the detection paths were the
  inconsistent ones. Reading refs is not a write, so this is safe even where tag
  pushes are denied
- **A missing tag for the immediately preceding version now hard-blocks Gate 1.**
  Previously it was advisory ("note but don't hard-block"), so a release that
  never finished Gate 6 could be bumped straight over. That is how this repo
  shipped v2.12.0 and v2.13.0 with no tag and no GitHub release: each one was
  buried a version deeper by the next bump. A gap at the immediately preceding
  version means the default branch carries a version that was never published,
  and the blocked message names the two usual causes — a `403` on the tag push,
  or a session that ended between merge and tag. Older gaps stay advisory
- **Unfinished releases are now detected at session start** (`GATE_REFERENCE.md`
  step 7). Gate 6 has four parts — merge, tag, publish, verify — and a session
  can die between any two of them. The work is then stranded on the default
  branch, and **nothing in a later session went looking for it**: the next
  session starts with all gates ⬜ pending for the version it is about to build
  and never asks about the one before. Section 8's session-end check was the
  only backstop, and it only fires if the session gets to wind down — a
  reclaimed container, a usage limit, or a crash skips it entirely, which is
  exactly when a release is most likely to be half-finished. Session start
  compares released versions against remote tags and surfaces any that never
  shipped, before new work begins. Reported on the banner as a `Releases:` line

### Security
- **`release.yml` now verifies the tag is on the default branch before
  publishing.** `on: push: tags: 'v*'` fires for a tag on *any* commit, so a tag
  placed on an unreviewed branch would have published a real release from
  unreviewed code. The job now resolves the repo's default branch and fails
  unless the tagged commit is an ancestor of it. Verified both ways before
  shipping: it accepts the `master` tip and rejects a commit that exists only on
  an unmerged branch
- **`actions/checkout` pinned to a commit SHA** (`11d5960` = v4.4.0) in both
  workflows. A version tag is mutable and can be repointed at different code;
  a SHA cannot
- **`persist-credentials: false`** on both checkouts. Neither job pushes with
  git — the release job publishes with `GH_TOKEN` — so the credential had no
  reason to sit in `.git/config` while `scripts/validate.sh` runs
- Both workflows gain `concurrency` groups and `timeout-minutes`: the release
  group never cancels in flight (two tag pushes must not race for one release),
  while validate supersedes its own in-flight runs, since only the newest push's
  result matters

### Changed
- **Tag pushes are always handed to the user, in every environment.** The
  credentials Claude runs under are routinely denied on tag refs: a token that
  pushes branch commits all session gets `403` on `git push origin v1.2.3`,
  because creating a `refs/tags/*` ref — and creating a ref that triggers a
  workflow — is a separate permission, commonly withheld even where
  `contents: write` is granted. The blast radius is worse than an ordinary
  denial, since the tag push is what fires the release workflow: a 403 there
  strands a merged, version-bumped default branch with no release behind it.
  This is now a carve-out from §5.7's remote-container rule (where Claude
  otherwise executes git directly), covering tag creation, deletion, and
  re-push. 🚀 SHIP stays ⏳ until the tag is confirmed on the remote with
  `git ls-remote` — never ✅ on the assumption the user ran the block. Gate 6
  carries the block's shape, the sync that must precede the tag so it lands on
  the merged commit, and a GitHub UI fallback for users with no local clone
- **Gate 2 can no longer be satisfied by CI.** "CI will catch it" is explicitly
  rejected: CI runs after the commit this gate exists to protect. A project with
  a build system but no discoverable local build command now blocks the gate and
  asks, rather than passing on ➖ N/A — N/A is for projects with no build system,
  not for builds you could not find
- Gate 6's manual path splits its command block in two, so the tag push is the
  user's regardless of which ship path the project is on, and points at the
  platform table for what a correct artifact looks like
- Gate 1's release-notes link requirement is now met by the skill itself — the
  session-start block shows the versioned
  `releases/tag/v<VERSION>` URL alongside the releases index

## [2.14.0] — 2026-09-07

### Changed
- **Extracted gate execution detail and the session-start procedure into `GATE_REFERENCE.md`**, loaded on demand. `SKILL.md` is loaded on every request, and it had grown to ~13,200 tokens — larger than all three reference files combined, inverting the tiered-loading design the skill is built on. Nearly half of it was content needed at one specific moment: gate recipes consulted when a gate runs, and a session-start procedure consulted once
- `SKILL.md` is now ~7,600 tokens per turn, down from ~13,200 (**-42%**), and below where it stood before the 2.12.0/2.13.0 additions. What remains is trigger logic that must fire unprompted: commit discipline, the pre-flight, the two tracks, gate state and re-derivation, the hook contract, shortcut detection, always-on security awareness, and cost discipline
- Section 2 gains a compact gate summary table (what each gate is *for*) and an explicit instruction to load `GATE_REFERENCE.md` before running, passing, or marking ➖ N/A on any gate — the summary is not a substitute for the pass criteria
- Section 6 is now a pointer to the session-start procedure in `GATE_REFERENCE.md`
- Cost discipline (Section 5) deliberately stays in `SKILL.md`. Gates have a hard trigger that forces the reference read; cost advice has none, so moving it behind a load would mean it silently stops applying

### Added
- `.github/workflows/release.yml` — publishes the GitHub release on tag push. Verifies the tag matches `VERSION`, builds `dev-skills.skill` from the tagged source rather than trusting the committed copy, extracts release notes from the matching `CHANGELOG.md` entry, publishes with the artifact attached, then verifies the asset actually landed — README download links point at it, so a release without it is a ship failure. Uses the runner's preinstalled `gh` rather than a third-party action, so the release path adds no supply-chain surface
- `scripts/validate.sh` verifies the README size table against actual file sizes (2KB tolerance) and requires a row per skill file. The table had drifted to roughly half the real figures — `SKILL.md` documented as ~31KB while actually 61KB — and two prior releases incremented the stale numbers instead of measuring them. Since `SKILL.md` is billed on every request, an understated figure hides a real cost
- `GATE_REFERENCE.md` added to the session-start self-check and the validator's required-files list
- `scripts/validate.sh` also verifies each bundled file matches its source, so a stale archive cannot ship old rules under a current version number

### Fixed
- Cross-references to "Section 6, step 0/1/2" now point at `GATE_REFERENCE.md`, across `SKILL.md`, `SHELL_REFERENCE.md`, and `hooks/README.md`
- The validator's banner check follows the session banner into `GATE_REFERENCE.md`

## [2.13.0] — 2026-09-07

### Added
- `hooks/gate-preflight.sh` — a `PreToolUse` hook that blocks git write operations whose required gates are not ✅ or ➖ N/A, reading `.claude/dev-skills-gates.md` for state. Covers Bash git/gh commands and GitHub MCP write tools; required gates scale with the operation (commit/push → Security; PR creation → Version/Build/Security/Docs; tag, merge, release → those plus Release). Read-only git is never blocked
- `hooks/settings.example.json` and `hooks/README.md` — install instructions, coverage table, and failure modes. Project-scoped by default; requires `jq` or `python3` and fails closed without one, per the skill's own fail-closed principle
- Gate pre-flight hook section in SKILL.md Section 2: a hook denial means a gate has not run, and the response is to run it. Explicitly forbids marking a gate ✅ that did not run, clearing a block with a false ➖ N/A, disabling the hook, or routing the operation through an unwatched path to evade a denial

### Changed
- **Presented commands go in one block** (Section 5.7). The whole sequence — `cd` through push — is a single fenced block the user copies once, with no prose interleaved between commands. Five separate blocks is five chances to miss one or run them out of order. Split only when the user must stop and inspect something first (a conflict, a build, a PR number), and say what to check
- `SHELL_REFERENCE.md` leads with the one-block rule

### Notes
- The hook covers what Claude executes, not commands presented for the user to paste or git the user runs directly. It is strongest on remote container sessions and weakest on local ones, where presenting is the default — the Section 1 rule that presenting a command counts as performing it covers the remainder

## [2.12.0] — 2026-09-07

### Added
- Durable gate state (Section 2): gate status is written to `.claude/dev-skills-gates.md` at session start and after every transition, read before every git write operation. Conversation history gets compacted; a tracker rebuilt from memory is rebuilt optimistically
- Gate re-derivation table (Section 2): when the state file is missing or stale, each gate is rebuilt from evidence (version files, build artifacts, current diff, changelog, open PRs, remote tags). Unproven is ⬜ pending, never "probably passed"
- Two tracks (Section 2): work commit (security + commit approval) versus release sequence (all six gates), so the pre-flight checklist is always answerable rather than being dropped
- Execution environment detection (Section 6, step 0): local, remote container, or Termux — determines whether Claude's working tree and the user's terminal are the same clone
- Remote container support: repo arrives pre-cloned (no clone step), shell question skipped, gate state file committed to the branch rather than gitignored, `gh`-to-GitHub-MCP command mapping table, and a session-end warning that uncommitted container work is destroyed rather than merely pending
- `SHELL_REFERENCE.md`: remote container section explaining why command formatting does not apply there
- Shortcut detection rows for "just give me the commands" and "don't worry about the gates this time"

### Changed
- **Presenting a git command now counts as performing it** (Section 1). The pre-flight fired only on tool calls, while Section 5.7 directed sessions to present commands instead of executing them — so in the intended happy path the enforcement trigger never fired. It now fires on the emitted block, with the tracker required in the same message
- **Section 5.7 default is now environment-dependent.** Local sessions present commands (same clone, cheaper). Remote containers execute directly — the user's terminal is a different machine with a different clone, so a presented block commits nothing and the container's work is lost when it is reclaimed
- **Gates apply by default to any session that modified a tracked file** (Section 1). Removed the "trivial non-code changes" exemption, which was a self-granted judgment call and the easiest path to a skipped gate. Gates now leave the workflow only via an explicit ➖ N/A for a structural reason
- **User-driven operations credit only the mechanical git step** (Section 2). Gates 1–4 describe the state of the code, not of git; a commit existing is not evidence that anything was scanned, built, or documented
- Session start writes the initial gate state file; Section 7 status reads it rather than reconstructing from memory
- Session banner shows the detected environment and which side runs git

### Fixed
- Shortcut detection pointed at "Section 9" for the session-end checkpoint, which is Section 8 (Section 9 is audit mode) — a session winding down followed the pointer into the wrong procedure

## [2.11.0] — 2026-09-05

### Added
- CI release workflow awareness: Gate 2 defers release builds to CI when a tag-triggered workflow exists, Gate 6 adds a CI-driven ship path (secrets check, tag push, CI monitoring, failure recovery), manual path preserved as fallback
- Session start CI workflow detection: scans `.github/workflows/` for release and build check workflows, suggests creating them for buildable projects without CI
- Session banner now shows CI release status line

## [2.10.2] — 2026-09-05

### Added
- Android APK signing verification in Gate 6 — debug-signed APKs are now a hard ship failure
- APK signing added to Section 4.2 dangerous patterns category list
- SECURITY_REFERENCE.md: APK signing rules, `.gitignore` enforcement for keystores, bad/good code examples (Gradle signing configs, `apksigner` verification, `key.properties` pattern)
- `.gitignore`: Android keystore and signing file patterns (`*.keystore`, `*.jks`, `*.pk8`, `*.pem`, `key.properties`, `signing.properties`)

## [2.10.1] — 2026-09-05

### Added
- User-driven operations (Section 2): if the user commits, pushes, creates a PR, or merges outside of Claude, the gates detect what's already done and continue from the next incomplete step
- MIT LICENSE file
- CONTRIBUTING.md with gate workflow summary and validation instructions
- GitHub issue templates (bug report, feature request) and PR template with gate checklist
- CI workflow (`.github/workflows/validate.yml`) — checks version consistency on push and PR
- Version consistency validation script (`scripts/validate.sh`)
- CHANGELOG.md (this file) — version history extracted from README, following Keep a Changelog format
- Shell command reference file (`SHELL_REFERENCE.md`) — cd formats, shell syntax, Termux flow, and examples
- Gate 6 post-merge cleanup: local branch deletion and `git remote prune origin`

### Changed
- Expanded .gitignore to cover OS artifacts (`.DS_Store`, `Thumbs.db`) and editor/IDE files (`.idea/`, `.vscode/`)
- SKILL.md Section 5.7 now loads shell examples on demand from `SHELL_REFERENCE.md` instead of carrying them inline (~80 lines moved out, reducing per-turn token cost)
- Self-check at session start now verifies `SHELL_REFERENCE.md` alongside the other reference files
- README version history replaced with link to CHANGELOG.md
- README "What's inside" table updated with `SHELL_REFERENCE.md` entry

### Removed
- Hardcoded `darthrater78/scripts` direct-push exception from Gate 5 — branch-based workflow now applies uniformly to all repos

## [2.10.0] — 2026-09-05

### Added
- Git repo detection at session start: detects git repos, offers to sync with origin before starting work, and warns if on the default branch
- Branch-based workflow enforcement: all work on feature/fix/release branches; committing directly to main/master is blocked
- Session-end checkpoint flags unmerged branches
- Self-governance rule: skill's own rules apply when editing the skill itself
- Shell environment detection at session start
- Remote URL verification at session start
- Sync-before-work offer at session start

### Changed
- Prose tightened: Gate 6 reduced ~20%, redundant phrasing trimmed throughout
- Cost discipline subsections renumbered: Git command presentation is now 5.7, Usage limit handoff is now 5.8

## [2.9.0] — 2026-09-05

### Changed
- Git command presentation (5.7) now defaults to presenting commands for manual execution to save tool-call token overhead
- Gates 1, 5, and 6 reference the manual command pattern

### Added
- Android APK artifact requirement in Gate 6: Android projects must include a properly named APK as a release asset

## [2.8.0] — 2026-09-04

### Added
- Git command presentation (Section 5.7): asks the user's shell environment and adapts all presented git/gh commands to that shell
- Usage limit handoff (Section 5.8): proactively offers a handoff summary when nearing usage cap

## [2.7.3] — 2026-09-03

### Added
- Android platform security checks: exported components, manifest hardening, WebView RCE, Intent validation, secure storage, network security config, certificate pinning, logging hygiene, ProGuard/R8
- Android quality patterns: main thread blocking, lifecycle leaks, RecyclerView best practices, overdraw reduction

## [2.7.2] — 2026-09-03

### Added
- Gate 3 quality review catches container dependency drift: Dockerfiles hardcoding packages instead of installing from dependency files

## [2.7.1] — 2026-09-01

### Changed
- Gate 6 (Ship) now actively scans for artifact evidence instead of passively assuming "no artifacts"

## [2.7.0] — 2026-08-31

### Changed
- Replaced automated version update check with a static releases link

### Added
- Cost discipline (Section 5.1): tool call batching, grep-before-read, git diff over full reads, minimize agent spawns, text over screenshots

## [2.5.0] — 2026-08-31

### Changed
- Removed `alwaysApply: true` — activates via trigger phrases or `/dev-skills` instead

### Added
- Gate 5 prerequisite checks: GitHub remote must exist, default branch must be pushed, `gh` CLI must be authenticated
- Session-start MCP check shows specific disable commands per active server

## [2.4.0] — 2026-08-31

### Added
- Version field in SKILL.md frontmatter — session start banner shows which version is loaded
- MCP server check at session start

## [2.3.2] — 2026-08-30

### Added
- Gate 4 (Docs) internal consistency check: cross-checks README descriptions against SKILL.md source of truth

## [2.3.1] — 2026-08-30

### Changed
- Gate 6 (Ship) enforces distributable artifact rebuild before release creation and verifies release assets

## [2.3.0] — 2026-08-30

### Changed
- Gate 5/6 restructured: Release (PR prep) and Ship (merge+tag+publish with mandatory post-verification)
- Performance trim: moved ~104 lines of detailed security/quality rules to on-demand reference files

### Added
- Hook output is never commit approval — explicit guard
- Auto mode cannot override commit discipline
- N/A gate mechanism for structurally inapplicable gates
- Session-end checkpoint catches uncommitted changes and untagged versions
- Self-check at session start verifies reference files exist
- Reference files include full rule checklists alongside code examples

## [2.2.0] — 2026-08-28

### Added
- Gate 1 requires a release notes link alongside the repository link in apps that display one

### Fixed
- Prevent hook output from being treated as commit approval

## [2.1.0] — 2026-08-28

### Added
- Gate pre-flight enforcement on every git write operation
- Source-code version string scanning (XAML, HTML, UI templates, About dialogs)
