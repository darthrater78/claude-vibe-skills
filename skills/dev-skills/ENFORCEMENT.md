# Enforcement checks

Session start reads only the "At session start" section below (the
disclosure and the keep-or-decline question). The whole file loads whenever a
check blocks something, or the user asks what the checks do. This is the full disclosure:
what the checks are, what they read, what each one blocks, how to decline them,
and what they cannot catch.

---

## What they are

Most of this skill is **instructions**: text Claude follows, which nothing
checks. The **enforcement checks** are different. They are a small program,
`checks/enforce.py` inside the skill folder, that **Claude Code runs on its
own** at fixed points:

| When | What Claude Code hands the checks |
|---|---|
| Before Claude runs a command, edits a file, or calls a GitHub, Gitea, Forgejo or GitLab tool | the command, the file path and the new text, or the tool's arguments |
| When Claude is about to end a reply | the reply text |
| After the user answers Claude's multiple-choice questions | the questions and the answers |

They **only read**: the payload above, the project's gate file
(`.dev-skills-gates.md`), a compose file that a `docker compose`
command is about to start, and the `[alias]` sections of your git config
(`~/.gitconfig`, `~/.config/git/config` and the repo's `.git/config`), so an
alias can't hide a git write. They answer **allow**, **deny** (the action doesn't
happen, and Claude sees why), **ask** (Claude Code asks the user), or **fix the
reply** (Claude has to correct the reply before it ends). **They never run a
command.** The one thing they write is a status marker in the system temp
folder (`dev-skills-enforcement-<user>/<session id>`), so the session banner can say
whether they are active.

**The hooks are one layer, not the only guardrail.** Every gate, approval and
rule in the skill applies whether or not they run. Claude follows those as
instructions, and the hooks add an automatic check that it did. So the status
is always worded **"Hook enforcement"**: `⚠️ Hook enforcement: not active`
means the instructions still apply without the automatic check, never "no
guardrails".

## Where they live, and when they're on

- **In the skill itself**: the `hooks:` block at the top of `SKILL.md`.
  Claude Code registers them when the skill loads and keeps them on until the
  session ends. There's nothing to install and no settings to edit. A session
  that never loads the skill has no checks, and no gates either.
- **They need Python 3** on the machine, found as `python3`, `python` or,
  on Windows, the `py -3` launcher. If Python 3 or the checks file is
  missing, `git`, `gh`, `glab`, `tea`, `gt` and `docker` shell commands and the forge MCP tools are **blocked**, not let through
  unchecked, and the banner says `⚠️ Hook enforcement: not active — instructions still apply`.
- **On Windows they run in Git Bash**, which Git for Windows installs and
  Claude Code finds by itself (or through `CLAUDE_CODE_GIT_BASH_PATH`). The
  hooks are pinned to bash, so without Git Bash Claude Code reports "requires
  bash but Git Bash was not found" and the banner shows them not active. The
  checks read and write UTF-8 whatever the Windows code page is, and they cover
  the PowerShell tool as well as Bash.
- **They find their own folder through `CLAUDE_PLUGIN_ROOT`**: the skill's
  folder for a hand-installed copy, the plugin's top folder for one synced
  from claude.ai, with the checks under `skills/dev-skills/`. The hooks try
  `checks/` there, then `skills/dev-skills/checks/` (verified on Claude Code
  2.1.353). A layout that matches neither fails closed as above, and the
  banner says so. They never fail silently.
- **Claude can't edit its way out.** Changes to the gate file that decline
  enforcement, approve host networking or waive a finding, and any edit to a
  Claude Code settings file or to the installed checks, go to the user as a
  permission prompt (check B5).

## At session start: disclose, then keep or decline

Every session, before the mode question, tell the user in a few lines, in the
first message that asks anything:

> 🛡️ **Enforcement checks** are on for this session: a small program in the
> skill folder that Claude Code runs on its own. It reads my commands, the
> files I edit, my replies and the gate file, and it only allows, denies or
> asks you. It never runs anything. It blocks git writes whose gates haven't
> passed, test containers not on your LAN IP, host networking you haven't
> approved, unpinned installs, unlabeled or ungated command blocks, loopback
> test URLs, and workflow edits that add an unpinned action or a `${{ }}` in a
> script. It asks you before a force-push or a system package install, and it
> flags questions you didn't answer. Full list: `ENFORCEMENT.md`.

Then ask, in the same `AskUserQuestion` call as the mode question: **"Keep the
enforcement checks on for this session?"** with the options `Keep them on`
and `Decline for this session`. It's all or nothing, with no recommendation
label. When the probe says `enforcement=NOT-ACTIVE`, don't ask. Say that
they aren't running and why, and that the session relies on instructions
only.

- **Keep:** nothing to do. The banner shows `Hook enforcement: ✅ active`.
- **Decline:** add `Hook enforcement: declined (<date>)` under the `Mode:` row with
  the Edit tool. Claude Code asks the user to confirm that line (check B5),
  so the user confirms the decline in Claude Code's own dialog, and Claude
  can't write it on its own. Every check then stands down, except B5 itself.
  The banner and every tracker show `⚠️ Hook enforcement: declined — instructions
  still apply`.
- **Per session**, like the mode. A new session asks again, and a row left
  over from an earlier session is overwritten, not inherited.
- **Unanswered** is asked again, like the mode. It never defaults.

## The checks

### A. Commands Claude runs

**A1. Test containers publish on the LAN IP only.**
`docker run`/`create`/`compose up|create|run|start` is denied when a published
port is on `127.0.0.1`, `localhost`, `0.0.0.0`, `::1` or no IP at all (a bare
`-p 8080:8080`, or `-P`), or on an IP that is not the host's own LAN address
(the source address of its default route), including a Docker bridge such as
`172.17.0.1` and any public IP. A port using `$HOST_IP` passes only when the
same command sets `HOST_IP` with the documented recipe (`ip -4 route get
1.1.1.1` on Linux, `ipconfig getifaddr en0` on macOS, `Find-NetRoute -RemoteIPAddress 1.1.1.1` on Windows, from
PowerShell or through `powershell.exe` in Git Bash). Compose files are read for `ports:` (short and
long syntax). No published ports passes.

**A2. Host networking needs the user's permission.** `--network host`,
`--net=host` or `network_mode: host` is denied unless the gate file has
`Host network: <container> approved <date> — <reason>`, which only gets there
through the B5 prompt.

**A9. Test containers don't outlive the session.** A container with a
restart policy (`--restart always|unless-stopped|on-failure`, or compose
`restart:` other than `no`) that also bind-mounts from a temp folder
(`/tmp`, `/var/tmp`, the system temp dir, including Claude's `/tmp/claude-*`
scratchpads) is denied. A reboot wipes the temp folder, Docker restarts the
container, and it recreates the missing folder as root, which then breaks
Claude Code's own temp directory. Temp mounts with `--rm` or no restart
policy pass, and so do restart policies with mounts outside temp. Linux hosts
only: Windows doesn't clear `%TEMP%` at boot.

**A10. Temp-folder mounts are never root's.** A bind mount under a temp
folder is denied when the container doesn't run as the user (no
`--user "$(id -u):$(id -g)"`, no `PUID`+`PGID`), when the folder doesn't
exist yet (Docker would create it as root) unless an earlier `mkdir -p` in
the same command creates it, or when it exists but belongs to someone else.
A container that has to run as root mounts from outside temp, for example
`/opt/docker/<name>-test/`. Linux hosts only: Docker Desktop on Windows
creates a missing mount folder as the Windows user. Mounts outside temp, `--mount` sources (Docker
refuses a missing one instead of creating it) and named volumes pass.

**A12. Test containers are labeled, and leftovers are found.** A container
Claude starts needs `--label dev-skills.test="$CLAUDE_CODE_SESSION_ID"`, and a
compose stack runs as `-p dev-skills-test-<name>` (or labels its services).
A permanent service the user asked for passes without it: its compose file
sits under `/opt/docker/<name>/` (not `<name>-test/`) or labels its services
`dev-skills.permanent`, so the sweep never finds it. The compose file is
read before the command runs, so one written in the same call isn't there
yet: write it first. Every session start lists labeled containers an earlier session left behind,
and Claude hands the user a block to remove them before new work. That
matters because a session that crashes or is cut off never reaches its own
cleanup. The checks never remove anything themselves.

**A4. Gates before git writes.** A Bash or PowerShell command containing `git commit`,
anything else that writes a commit (`git merge`, `cherry-pick`, `revert`, `am`,
except `--ff-only`, `--no-commit`, `--squash` and `--abort`; a `git pull` of a
branch other than the one checked out, except `--ff-only` and `--rebase`),
`git push`, `gh pr create|merge|update-branch`, `gh release create|edit|upload`,
`gh repo sync <repo>`, `glab mr create|merge|rebase`, `glab release create|upload`,
`tea pr|pulls create|merge`, `tea releases create|edit`, the same `gh` forms through Gitea's `gt`,
or a merge, release, pull or merge request, branch update or contents write
through `gh api`, `glab api`, or `curl`/`wget` to a forge API (`api.github.com`,
or `/api/v1/repos/` or `/api/v4/projects/` anywhere in the URL), even behind `env`, `sudo`, `VAR=…`, `bash -c`, `eval`, `$( )`, `cd … &&`
or `;`, is checked against the gate file. So is the PowerShell and Windows
spelling of each: a git alias that expands to one (from `-c alias.…` or your
git config, shell `!` aliases included), `git.exe` or a full path to it, `&`, `iex`/`Invoke-Expression`,
`pwsh`/`powershell -Command` or `-EncodedCommand`, `cmd /c`,
`Start-Process` (with its `-WorkingDirectory`), and a `Set-Location` into
another repo. A heredoc or here-string (`<<<`) fed to a shell is checked as
commands. Any other heredoc is data: a quoted one (`python3 - <<'EOF'`) is
not read, and an unquoted one is read only for `$( )`. Plain forge CLI help
(`gh release create --help`, no other flag or variable) passes. The gates it needs:
- commit, a PR branch update, or a push to a non-default branch: **SECURITY**,
  which also passes as `⏳ open — 0 Critical, 0 High, …` (Medium and Low don't
  stop a work commit; the `0 Critical, 0 High` is read from the row's first line)
- opening a PR: **VERSION, BUILD, SECURITY, DOCS**, and the SECURITY row must
  say `0 open`
- a merge, **turning on auto-merge** (a merge that later runs unchecked), a
  release or an edit to one, or **any write that lands on the default branch**
  (`master`, `HEAD:master`, `feat:master`, a bare `git push` while on it, a
  `gh api` or MCP contents write to it or with no `branch`):
  those plus **RELEASE**, and the SECURITY row must say `0 open`

**No dev version reaches the default branch.** Any write that lands on it (a
push, a merge, a `gh api` merge) is denied while the working tree declares a
pre-release version: `1.2.0-dev.1`, `-alpha`, `-beta`, `-rc`, `-pre`,
`-preview`, `-SNAPSHOT`, or PEP 440's `1.2.0.dev1`, `a1`, `b1`, `rc1`. It reads
`VERSION`, `package.json`, `pyproject.toml`, `Cargo.toml`,
`app/build.gradle(.kts)` `versionName`, `custom_components/*/manifest.json`, and
the newest version heading in `CHANGELOG.md`. Dev builds stay on their feature
branch (`WORKFLOW_DEVRELEASE.md`); set the final version, then merge. Gates
passing don't lift it.

**A merge with no publishing intent** (`SKILL.md` §2) passes with VERSION,
RELEASE and SHIP marked `➖ no publishing intent`, but only while the file reads
`Track: work commit`, and only on those three rows. While either holds, a tag,
a tag push or a GitHub release is denied: a release runs all six gates.

A gate passes only when **its own row**, the line that starts with its emoji
and name (`🔒 SECURITY`), has ✅ or ➖ **on that line**. `Previous:`,
`Standards:` and evidence lines never count. In a repo that builds a Docker
image, `.exe` or `.apk`, a ✅ BUILD needs a `handoff` note, and a merge needs
`test artifact:` (plus `test creds` for Docker) on the BUILD row. A
work-commit merge can carry `test artifact: n/a — no app code changed`
instead; the release track can't. In a fork,
every `gh` write must name the fork with `--repo` and every push must name
`origin`, tags included. GitHub MCP tools are checked the same way, whatever the server is
named: `create_pull_request`, `merge_pull_request`, `enable_pr_auto_merge`,
`create_release`, `push_files`, `create_or_update_file`, `delete_file` and
`update_pull_request_branch`. Gitea, Forgejo and GitLab MCP servers are checked
the same way (a server name containing `gitea`, `forgejo` or `gitlab`), with
their names for the same writes: `create_merge_request`,
`merge_merge_request`, `accept_merge_request`, `create_file`, `update_file`,
`create_commit`, `update_release`. Other MCP servers never start the checks.

**A contributor in a shared repo doesn't merge or publish.** While the gate
file has a `Role: contributor — owns …` row (`SCOPED_REPO.md`), every merge,
write to the default branch, tag and release is denied, whether run or
presented, whatever the gate rows say. A PR, a branch push and commits pass on
their usual gates.

**A5. No git writes until the mode is chosen.** A `Mode:` row that is
missing, `unchosen`, or anything but `manual`/`semi-autonomous` denies A4's
commands.

**A6. Tags and ref deletions are the user's.** `git tag <name>`, pushing a
tag, `--tags`, `--delete`, `:ref`, `gh pr merge --delete-branch`,
`gh release delete` (a draft this session created included), and `gh api` ref
creation or deletion are denied in both modes. So are `glab mr merge
--remove-source-branch`, `glab mr create --remove-source-branch`, `glab
release delete`, `tea pulls clean`, `tea branches delete`, `tea releases delete`, a forge API call
that creates a tag, deletes a branch, deletes a release or merges with
`delete_branch_after_merge` / `should_remove_source_branch` set, and the MCP
tools `create_tag`, `delete_tag`, `delete_branch`, `delete_ref` and
`delete_release`. Listing tags and deleting a local tag pass.

**On a self-hosted forge they ask instead.** When git's config puts `origin`
on a host that isn't a public service (GitHub, GitLab.com, Bitbucket,
Codeberg, …), or the gate file has `Forge: gitea|forgejo|gitlab …`
(`FORGE_REFERENCE.md`), Claude may run them,
and each one asks the user in Claude Code's prompt. A tag still needs every
gate through RELEASE, and is still denied on the work-commit track.

**A13. Installs are pinned.** The pinned form for each tool is in
`SECURITY_REFERENCE.md`, "Pin every install".
- **Denied:** a command that names an unpinned package (npm, pnpm, Yarn, Bun,
  npx and `dlx`, `npm create`, pip, uv, uvx, pipx, Poetry, conda, Cargo, Go,
  gem, Composer, dotnet, winget, choco, scoop, PowerShell modules, `helm`
  remote charts, `gh` and VS Code extensions, `claude mcp add … -- npx`), one
  that runs a download unchecked (`curl … | sh`, `bash <(curl …)`,
  `irm … | iex`), and a `docker run|create|pull` of an image with no version
  in its tag and no digest. Installs inside `docker run` and `docker exec`
  count too.
- **Asks:** installing from a file already on disk that has unpinned entries (a
  requirements file, a Dockerfile, a compose file), and a system package
  manager (apt, dnf, brew, apk, pacman, …) changing this machine.
- **Passes:** locked installs (`npm ci`, a bare `npm install`, `uv sync`), local
  paths, a version held in a variable, `npx` of a binary the project installed
  or locked, `--pull=never`, and an image tagged by a `docker build` in the
  same command.

**A14. A force-push asks.** `--force`, `-f`, `--force-with-lease` and a
`+refspec` to a branch ask the user each time, after the push has passed its
gates (A4). A forced tag push is A6's.

### B. Files Claude edits

**B5. The gate file, settings and the checks go through the user.** An edit
to `.dev-skills-gates.md` that **adds** any of these lines asks the
user, showing the lines:
- `Hook enforcement: declined`
- `Host network: … approved`
- `test artifact: n/a` (a merge that skips the test artifact, Gate 2)
- `banner ➖` (a pre-release without the README dev banner, Gate 1)
- `Forge: gitea|forgejo|gitlab` (it lets Claude run tags and ref deletions, A6)
- `Retro tag: <tag>` (the previous release's tag without this release's gates, C2)
- removing a `Role: contributor` row, or adding a folder to it (adding the row
  passes, because it only narrows what the session may do)
- a new or changed waiver clause: the text from "waive" to the next `;`,
  `·`, `|`, `)` or line end, so `🔕 waived 2026-09-26 by user: …` and
  `(…; waived M1)` both count. The clause is compared, not the whole line:
  editing other evidence on a line that already carries an approved waiver
  passes, while widening it (`waived M1` → `waived M1 M2`) or adding another
  asks.

**Gate rows and the `Mode:` line pass without asking, in both modes.** The
mode is the user's answer to the session-start question, and a gate passing
is shown on the tracker and backed by the commit approval (and, in
semi-autonomous mode, the pre-tag report). A prompt for each would ask the
user to approve bookkeeping they already approved. A gate row that adds a
waiver still asks, because of the waiver. For an Edit or Write to the
session's own gate file (the root of the repo it runs in or opened in) the
check answers `allow`, so Claude Code's own edit prompt doesn't fire either. A
gate file that is a symlink, or another repo's, is left to Claude Code.

Other gate-file edits (⏳, evidence, a new session's ⬜ rows) pass. Any edit to
a Claude Code `settings.json`/`settings.local.json` (`/` or Windows `\`
paths) or to the installed checks folder asks. A shell command that looks
like it writes a settings file or the checks asks, including PowerShell's
`Set-Content`/`Out-File`/`Copy-Item` family, their aliases and
`[IO.File]::` writes.

**A shell command never writes the gate file.** It asks when
it deletes or empties the file (`rm`, `git rm` without `--cached`,
`Remove-Item`, `find -delete`, `: >`, `truncate`), writes it with one of the
lines above in the command (a waiver clause, `Hook enforcement: declined`,
`Host network: … approved`, `test artifact: n/a`, `banner ➖`, `Forge:`,
`Retro tag:`), or writes it from text the
command doesn't show (`cp`/`mv` onto it, `git checkout`/`restore` of it, a
redirect from `cat <file>`, `base64 -d`, `git show` or escape codes), since
those can't be checked for waivers. Any other shell write to it (a redirect,
`tee`, `sed -i`, a script that opens it for writing, the PowerShell
equivalents) is denied with a pointer to Edit/Write: it would pass here and
then stop at Claude Code's own Bash prompt, while an Edit goes through
unasked. Reads, copies of it elsewhere, and commands that only name the file
(the session-start probe, an ignore entry, `git rm --cached`,
`git stash`) pass.

**B6. The gate file stays out of local commits.** A `git add` that names
`.dev-skills-gates.md`, or force-adds `.`, `-A` or `.claude/` (where a
pre-2.40.0 copy may still sit), is
denied on a local session. Every session rewrites the file, so a committed
copy leaves the tree dirty and blocks `git checkout`. A remote container
(`CLAUDE_CODE_REMOTE` set, as Claude Code on the web does) may stage it,
because its copy dies with the container.

**B7. Handoffs stay local unless the user says otherwise.** Locally the
handoff is committed to the local-only ref `refs/dev-skills/handoff`, which
passes. A `git add` of `.dev-skills-handoff.md` (or an old `.claude/handoffs/`)
onto a branch, or a push of `refs/dev-skills/…`, asks the user on a local
session, so it only leaves the machine when they approve. A remote container
does both freely, because its copy dies with the container.

**B8. Workflow edits meet the workflow checklist's mechanical rules.** A
Write or Edit to `.github/workflows/*.yml` (or `.yaml`, or the same under
`.gitea/` or `.forgejo/`, or a composite action's `action.yml` under their
`actions/`) is **denied** when it
adds one of these (deny and ask are what B8 does with an edit; each finding's
severity is `WORKFLOW_REFERENCE.md`'s scale, which the weekly audit reports):
- a `uses:` not pinned to a 40-character commit SHA (a version tag or a
  branch like `@main`), or a `docker://` one without an `@sha256:` digest. Local
  actions (`./…`) pass, and so does `hacs/action`, the one documented exception (Template best
  practices, Security);
- `${{ }}` inside a `run:` script, one-line or block, comment lines included,
  since Actions substitutes it before the shell reads the line. Pass the
  value through `env:`. A `${{ }}` in a YAML comment outside the script
  passes;
- an unpinned install in a `run:` script (A13's denied list; the runner's own
  apt or brew passes), or a `container:`/`services:` image with no version;
- an `actions/checkout` step without `persist-credentials:`. An explicit
  `persist-credentials: true` passes, because a job that pushes needs it and
  said so;
- repeated work (`WORKFLOW_REFERENCE.md`, "Efficiency"): `push` on every
  branch plus `pull_request`, the same install, build or test command twice in
  one job, or a PR workflow that installs npm or pip dependencies with no
  cache. Conditional steps, and jobs that change directory, aren't compared.
  A repeat inside a script a step calls is the audit's to find.

It **asks** when an edit adds: no
`permissions:` block anywhere in the file, a job without `timeout-minutes`
(a job that calls a reusable workflow can't set one, so it passes), or a job
whose `run:` calls `./gradlew` before any step in **that job** validates the
wrapper jar (`gradle/actions/wrapper-validation`, or `setup-gradle` without
`validate-wrappers: false`). Each job is its own runner, so validation in
another job doesn't count.

Only problems the edit *adds* count, compared with the file on disk, so
fixing one thing in an old, unhardened workflow isn't blocked by everything
else wrong with it. A new file is checked in full.

**B9. A contributor edits only the folder they own.** While the gate file has
`Role: contributor — owns <path>[, <path>]` (`SCOPED_REPO.md`), a Write or Edit
to a file in the repo outside those folders **asks** the user. That includes
a sibling with the same prefix (`billing-old/` when `billing/` is owned), and
root files like `.gitignore`. The gate file and the handoff pass. So do files
outside the repo, such as the scratchpad.

**B10. An edit doesn't add unpinned software.** A Write or Edit is denied when
it adds, to a `Dockerfile`, a `FROM` with no version or a `RUN` that A13 would
deny; to a compose file, an `image:` with no version (a service with `build:`
passes); to a `requirements*.txt`, a line without `==`; to a `package.json`, a
dist-tag, `*` or a git source without a commit SHA; to a
`.pre-commit-config.yaml`, a `rev:` that isn't a full commit SHA (`pre-commit
autoupdate --freeze` writes them). Only what the edit adds
counts, as in B8.

### C. Claude's replies

**C1. No loopback or bridge test URLs.** An `http(s)://` URL to `localhost`,
`127.x`, `0.0.0.0`, `[::1]` or `172.17–19.x` in the reply must be replaced with
the LAN URL that `curl` reached.

**C2. Presented git blocks obey the gates.** A code block with a git write is
checked exactly like A4 and A5, because presenting a command is performing it.
A tag creation or push in a presented block also needs every gate
through RELEASE ✅, so it can't be handed over before the merge is confirmed.
The exception is the previous release's missing tag (`RELEASE_GATES.md`,
Gate 1, item 7): a gate-file row `Retro tag: <tag>` lets that tag's block
through on either track, when its version is in `CHANGELOG.md` and isn't the
one being released. A forced tag or push (`-f`, `--force`, `+ref`) is never
covered. A pre-release tag (`v1.2.0-dev.1`, `-rc`, …) also needs a `banner` note on the
VERSION row (`RELEASE_GATES.md`, Gate 1).

**C3. Run blocks are labeled.** A code block labeled `▶️ RUN THIS`, or one
with a `gh` command or a git command that changes something (`add`, `commit`,
`push`, `pull`, `checkout`, `merge`, `tag`, …), needs the lines below. A block
of reads only (`git status`, `log`, `diff`, `fetch`, `ls-remote`) is left
alone unless it is labeled. When a reply is sent back for C3, C5 or C7, the
message includes the block shape to copy.
- `### ▶️ RUN THIS — <what it does>` directly above it
- `# ════════ ▶️ START: <what>` as its first line (a leading `!`, Claude
  Code's run-in-session prefix, is dropped before any check, so a `! git …`
  line is still read as a git write)
- `# ════════ ⏹️ END` as its last line
- `### ⏹️ END` directly below it

With more than one run block, each label says `block N of M`. Blocks inside a
`>` quote count. A block labeled `📄 FOR READING — don't run` is exempt.

**C4. No `cd` in run blocks** (nor `Set-Location`, `sl`, `pushd`, `chdir`).
Blocks assume the terminal is already in the repo. A block fenced as
`powershell` is read as PowerShell, so a git write inside `if ($?) { … }` is
still checked.

**C5. The gate tracker appears above the first run block.**

**C7. "No need to reply" appears under the last run block**, or words that
mean it ("you don't need to reply"). A reply that asks the user something
after the block (a line ending in `?`, or starting "Tell me", "Let me know",
"Reply with") is exempt: it does need an answer.

A reply is sent back for fixing at most twice per user message. The third
time it goes through with a visible warning listing what's still wrong, so a
check that misfires can't trap the session. The count starts over with each
new reply, on every Claude Code version. Each send-back makes Claude write the
reply again, so it costs a full reply's output: the block shape in the
message is there to make the first fix the last one.

### D. The user's answers

**D1. Never proceed on an unanswered question.** After a multiple-choice
question, any question with no answer adds a notice to what Claude sees:
re-ask it, and don't pick a default. An answer typed in the user's own words
adds a notice to respond to it before acting. This can't block: the answers
have already arrived.

## What they can't catch

- **Judgment:** whether the track is right, whether a ➖ N/A reason is real,
  finding severity, whether docs match behavior, code quality. These stay
  instructions.
- **Whether "yes" meant commit approval.** Commit approval stays an
  instruction.
- **Commands the user runs.** C2–C7 check what Claude hands over. What the
  user actually pastes is theirs.
- **Anything while declined**, apart from B5.
- **A shell write to the gate file the patterns don't recognise** (a script
  file run by path, an editor in batch mode). B5 reads the command, not the
  result. Edit/Write stays the rule for the gate file.
- **A gate file that is already tracked.** B6 stops it being staged by name,
  but once an earlier commit tracks it, `git add -A` or `git commit -a` picks
  up its changes. Session start untracks it (`SESSION_START.md`).
- **Aliases from config files the checks don't read**: the system config
  (`/etc/gitconfig`) and anything pulled in through `include.path`.
- **Most of the workflow checklist.** B8 reads workflow YAML line by line
  and covers only the rules a line can prove. Release gates, a secret written
  to disk before a dependency install, whether a pin resolves to its tag,
  are the workflow audit's job, and a
  workflow written from the shell isn't seen at all.
- **A merge of a PR that isn't checked out.** The dev-version check (A4)
  reads the working tree, so `gh pr merge 12` from a different branch checks
  that branch's version, not the PR's. Merge from the PR's branch, or let
  the release workflow's tag/version check catch it.
- **Shell writes outside an owned folder** (B9 reads Edit and Write only),
  and a forge API write sent any other way than `gh`, `glab`, `curl` or `wget`
  (a script, `httpie`, a language's HTTP library).
- **Every way to install something.** A13 knows the tools it lists. A script
  file run by path, a `Makefile` target, a package's own install script, a
  range in `package.json` or `pyproject.toml` with no lockfile, a variable that
  holds `latest`, and a tag republished with other contents all pass. The
  integrity audit (`DEPENDENCY_AUDIT.md`) covers what's already there.
- **`.gitlab-ci.yml`.** B8 reads Actions syntax only; GitLab CI is audited by
  hand (`FORGE_GITLAB.md`).
- **Whether a gate row is honest.** Gate rows and the `Mode:` line pass
  without a prompt (B5), so the git-write checks trust what the file says.

## When a check crashes

A git, gh, glab, tea, gt, docker or forge call is denied. Anything else goes
through, with a visible warning that it was **not checked**. Pass the warning
to the user: every later command may be unchecked too.

## When a check blocks

Treat it as the gate it is: run what's missing, then retry. **Never** reword a
command to slip past a check, split it to hide an operation, write the gate
file from the shell, or ask the user to decline enforcement to get something
through. If a check looks wrong, say so, show the command and the reason, and
let the user decide.

## Always on, outside the skill (optional)

To run the checks in every session on a machine, whether or not the skill is
loaded, add the same three entries to `~/.claude/settings.json`, with the
installed skill's absolute path in place of `${CLAUDE_PLUGIN_ROOT}`. See
`hooks/README.md` in the repository. This is opt-in and not required.
