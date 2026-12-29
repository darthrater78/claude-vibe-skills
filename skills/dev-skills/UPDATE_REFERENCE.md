# Update Reference

Loaded by the dev-skills skill **only when the version check finds this copy
behind the latest release** (`SESSION_START.md`, version check), before the
update choice is offered. Section numbers point at `SKILL.md`.

---

## The out-of-date callout

**When the version check finds this copy behind**, treat it like a failed
security gate, not an FYI. It is **the first thing in the first message**,
above any greeting and the banner, bracketed so it can't pass as routine output, with the versions at both
ends:

> 🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨
> **STOP — dev-skills is out of date: running v2026.10.12, latest is v2026.10.19.**
  >
> Gates run in this session may be missing fixes released since
> v2026.10.12. Release notes:
> https://github.com/darthrater78/claude-vibe-skills/releases
  >
> **How do you want to update?**
> 1. **I install it:** I download v2026.10.19 from the release and replace
>    this copy.
> 2. **You install it:** I give you one command to run.
> 3. **Continue on v2026.10.12** (outdated).
> 🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨

Offer only the options the install location allows (table below), and ask it in the first `AskUserQuestion` call.
Wait for an explicit answer before "What are we building?". If the user continues
anyway, carry `⚠️ outdated (v2026.10.12, latest v2026.10.19)` on every later
tracker display, status check, banner and handoff for the rest of the
session: loud once, then visibly present, never silently dropped.

Never build an install command from memory: the commands are below.

---

## Updating the skill — the install always comes whole from the release

The source is the latest tag's release asset,
`https://github.com/darthrater78/claude-vibe-skills/releases/download/v<latest>/dev-skills.skill`,
pinned to the version the check found, never `latest/` (which can move
between the check and the download) and never individual files patched from
the repo. The `.skill` file is a zip with the skill files at its root. Every
install **replaces the whole directory**: stale files from the old version
must not survive. It refuses any target whose last path component is not
`dev-skills`, so a wrong or empty `D` can never delete anything else. It **checks the `version:` line in the downloaded
`SKILL.md` before touching the installed copy**, so a failed download or
wrong asset leaves the old install in place (fail closed). **`gh attestation
verify` proves the file was built by this repo's release workflow.** It needs
`gh`, signed in: without it, say the origin can't be verified and let the user
choose whether to drop that line.

Where the skill is installed decides what can be offered. Read it from
this skill's base directory:

| Base directory | Installed by | Offer |
|---|---|---|
| `~/.claude/skills/dev-skills` | the user, by hand | 1, 2, 3 |
| `<repo>/.claude/skills/dev-skills` | the project | 1, 2, 3. The install changes tracked files, so it is a commit and goes through commit approval (`SKILL.md` Section 1) |
| a path containing `/skills/synced/` or `/plugins/synced/` | claude.ai sync (web, Desktop, CLI) | re-upload only: **Customize → Skills** on claude.ai. A local overwrite is replaced by the next sync. Option 1 becomes downloading the `.skill` file into the working directory for the user to upload |
| anything else (plugin, unknown) | unknown | 2 and 3, and name the path |

In a **remote container**, `~/.claude` dies with the container, so option 1
only lasts for this session: say so. A synced or project install is the
durable fix there.

**Option 1, Claude installs it** (bash; run it as one call after the user
picks it, with `D` set to this skill's base directory and `V` to the latest
version without the `v`):

```bash
V=2026.10.19 D="$HOME/.claude/skills/dev-skills"; t=$(mktemp -d) \
  && case "$D" in */dev-skills) ;; *) echo "refusing: $D is not a dev-skills dir" >&2; false ;; esac \
  && curl -fsSL -o "$t/dev-skills.skill" "https://github.com/darthrater78/claude-vibe-skills/releases/download/v$V/dev-skills.skill" \
  && gh attestation verify "$t/dev-skills.skill" --repo darthrater78/claude-vibe-skills \
  && unzip -q "$t/dev-skills.skill" -d "$t/new" \
  && grep -qx "version: $V" "$t/new/SKILL.md" \
  && rm -rf "$D" && mkdir -p "$(dirname "$D")" && mv "$t/new" "$D" \
  && grep -m1 '^version:' "$D/SKILL.md"; rm -rf "$t"
```

On a Windows host, run the PowerShell block below through the shell tool
instead. Report the installed version from the last line, not from the
command's exit status.

**Option 2, the user installs it:** one block for the user's shell (step 2;
ask it now if it has not been asked). The block carries no `cd`. For bash,
zsh, Git Bash, WSL, macOS and Termux, use the block above. For Windows
PowerShell and pwsh:

```powershell
$V='2026.10.19'; $D="$HOME\.claude\skills\dev-skills"; $t=Join-Path ([IO.Path]::GetTempPath()) "dev-skills-$V"; Remove-Item -Recurse -Force $t -ErrorAction SilentlyContinue; New-Item -ItemType Directory $t | Out-Null; Invoke-WebRequest -UseBasicParsing "https://github.com/darthrater78/claude-vibe-skills/releases/download/v$V/dev-skills.skill" -OutFile "$t\dev-skills.zip"; gh attestation verify "$t\dev-skills.zip" --repo darthrater78/claude-vibe-skills; $ok=($LASTEXITCODE -eq 0); if ($ok) { Expand-Archive "$t\dev-skills.zip" "$t\new" }; if ($ok -and (Split-Path $D -Leaf) -eq 'dev-skills' -and (Select-String -Path "$t\new\SKILL.md" -Pattern "^version: $V$" -Quiet)) { Remove-Item -Recurse -Force $D -ErrorAction SilentlyContinue; New-Item -ItemType Directory -Force (Split-Path $D -Parent) | Out-Null; Move-Item "$t\new" $D; Select-String -Path "$D\SKILL.md" -Pattern '^version:' | Select-Object -First 1 } else { Write-Error "Download is not a verified v$V; nothing was changed." }; Remove-Item -Recurse -Force $t -ErrorAction SilentlyContinue
```

(`Expand-Archive` only accepts a `.zip` name, hence the rename.) For a
project install, set `D` to the project's `.claude/skills/dev-skills`.

**After either option, the running session still has the old version
loaded.** Say so, and offer the choice: start a new session to load the new
version (a handoff summary, `SKILL.md` §5.6, if work is in flight), or carry
on here with the `⚠️ outdated` marker as for option 3.
