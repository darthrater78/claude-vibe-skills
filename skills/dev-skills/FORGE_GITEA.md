# Gitea and Forgejo Reference

Loaded with `FORGE_REFERENCE.md` when the forge is Gitea or Forgejo, once
per session. That file has the shared rules (scope, tags on the user's yes,
onboarding). This one has the commands. Forgejo is a Gitea fork with the
same API under `/api/v1` and the same `tea` CLI; differences are marked.

---

## Login, CA, token

- **CLI: one of two.** Run `gt auth status`. If it works, use **`gt`** (Gitea
  28 and newer) for the session: it takes `gh`'s commands and flags, so use the
  table's `gh` column with `gt` in place of `gh`. Otherwise, and always on
  Forgejo, use **`tea`** and the right-hand column. `tea` is archived: on Gitea
  28+ offer `gt` once.
- **Login:** the user runs `gt auth login --host https://<host>`, or `tea login
  add --name <host> --url https://<host>`, and enters the token at the prompt.
  Outside a clone, name the repo: `gt … --repo <owner>/<repo>`, or `tea …
  --login <name> --repo <owner>/<repo>`.
- **Token scopes:** `write:repository` (PRs, merges, releases, tags,
  branches) and `read:user` (tea's login check). Add `write:package` only when
  CI or Claude pushes images to the forge's registry.
- **REST calls** (when tea has no command for it) read the token from
  `~/.netrc` (mode `600`: `machine <host> login <user> password <token>`) through
  `curl -n`, so it never appears on a command line or in a URL: Gitea 29
  ignores `?token=` and answers as if logged out. Below, `$A` stands for
  `https://<host>/api/v1/repos/<owner>/<repo>`.
- **Private CA:** both CLIs are Go programs, so they trust `SSL_CERT_FILE=<ca.pem>`.
  Never use `tea login add --insecure`.

## The `gh` commands, mapped

| Step | `gh` | Gitea / Forgejo |
|---|---|---|
| Repo, fork, mirror (step 1a) | `gh repo view --json …` | `curl -n -sS $A` → `fork`, `parent.full_name`, `mirror`, `default_branch`, `permissions` |
| Open the PR (Gate 5) | `gh pr create` | `tea pr create --base <default> --head <branch> --title "…" --description "…"` |
| PR state | `gh pr view <n> --json state` | `curl -n -sS $A/pulls/<n>` → `state`, `merged`, `merge_commit_sha` |
| CI on a commit | `gh pr checks` / `gh run list --commit` | `curl -n -sS $A/commits/<sha>/status` → `state` (`pending`, `success`, `failure`, `error`) and `statuses[]` |
| Watch CI | `gh pr checks --watch` / `gh run watch` | poll that status every 20s until it isn't `pending`, then require `success` (below) |
| Runs on a commit | `gh run list --commit` | `curl -n -sS "$A/actions/runs?head_sha=<sha>"` → `workflow_runs[].status`, `conclusion` (a 404 on older versions: the Actions tab) |
| Runner online | (GitHub-hosted) | `curl -n -sS $A/actions/runners` → `runners[].status`, `labels`; then `/orgs/<o>/actions/runners`, `/user/actions/runners` |
| Merge (Gate 6) | `gh pr merge <n> --merge` | `tea pr merge <n> --style merge` |
| Merge and delete the branch | `--delete-branch` (the user's) | `curl -n -sS -X POST $A/pulls/<n>/merge -H 'Content-Type: application/json' -d '{"Do":"merge","delete_branch_after_merge":true}'`: asked (`FORGE_REFERENCE.md`) |
| Delete a merged branch | (the user's) | `git push origin --delete <branch>`: asked. Not needed when the repo deletes merged branches itself (Settings, below) |
| List PRs | `gh pr list --state all` | `curl -n -sS "$A/pulls?state=all"`: without `state`, Gitea 29 lists only open ones |
| Release (manual path) | `gh release create` | `tea releases create --tag v<V> --target <sha> --title v<V> --note "…"` |
| Release exists | `gh release view <tag>` | `curl -n -sS $A/releases/tags/<tag>` |
| Edit release notes | `gh release edit` | `tea releases edit <tag> --note "…"` |
| Delete a release | `gh release delete` | `tea releases delete <tag>`: asked, plus approval in chat (Recovery) |
| Secrets present | `gh secret list` | Settings → Actions → Secrets: `https://<host>/<owner>/<repo>/settings/actions/secrets` |
| Cancel a run | `gh run cancel` | the run's page → **Cancel** (Actions tab), or the user does it |
| Attestation | `gh attestation verify` | none: verify the artifact's SHA-256 against the checksum file the release workflow publishes |

**A status with no `statuses[]` means no CI ran on that commit, which is not a
pass** (§2, "Absence of a verdict"). Check the runner first.

**The CI wait, as one chained call** (needs `jq`):

```bash
s=pending; for i in $(seq 1 90); do s=$(curl -n -sS "$A/commits/$sha/status" | jq -r '.state + (if (.statuses|length)==0 then "-empty" else "" end)'); [ "$s" = pending ] || [ "$s" = pending-empty ] || [ "$s" = -empty ] || break; sleep 20; done; echo "ci=$s"; [ "$s" = success ]
```

The tag is created from the confirmed merge SHA with plain `git tag v<V>
<sha> && git push origin v<V>` (`SHIP_REFERENCE.md`, step 3), which is asked.
**`tea releases create` on a tag that doesn't exist creates it**, so on the
manual path push the tag first and create the release on it: that keeps the
tag a separate, asked step.

## Actions: what differs from GitHub Actions

`WORKFLOW_REFERENCE.md`'s templates and checklist apply, with these changes:

- **Folder:** `.gitea/workflows/`. Forgejo reads `.forgejo/workflows/`
  (and `.gitea/workflows/` when that one is missing). The B8 checks read
  all three.
- **Runners:** `runs-on:` must match a label a registered runner
  (`act_runner` / `forgejo-runner`) offers. Check that one is online with
  the "Runner online" call above, or under Settings → Actions → Runners (repo,
  org or site level) when the API returns 404. A label no runner
  offers leaves the job waiting forever, which looks like `pending`.
- **Where `uses:` resolves:** the instance's `[actions] DEFAULT_ACTIONS_URL`
  is `github` (fetch from github.com) or `self` (fetch from this forge).
  With no internet, mirror each action into the forge (an `actions`
  organisation: `actions/checkout`, …) and either set `self` or write the
  full URL: `uses: https://<host>/actions/checkout@<40-char sha>`. **The SHA
  pin still applies** (B8), and the SHA must exist in the mirror. Re-sync the
  mirror before re-pinning (`WORKFLOW_DEPENDABOT.md`, the `ls-remote` lookup
  runs against the mirror's URL).
- **Images and packages:** `container:` and `services:` images come from the
  forge's registry (`<host>/<owner>/<image>:<version>`) or a local proxy when
  runners are offline. Pin them by version, as on GitHub.
- **Token:** the job token is `${{ secrets.GITEA_TOKEN }}` (`GITHUB_TOKEN`
  also works). Keep `permissions:` in every workflow: it is enforced from Gitea 1.26. Older releases and
  some Forgejo ones ignore it, so also keep secrets out of jobs that PRs from
  forks trigger.
- **By version** (`curl -sS https://<host>/api/v1/version`):

  | Gitea | What works |
  |---|---|
  | 1.26 | `concurrency:`, `permissions:` |
  | 1.27 | job summaries (`GITHUB_STEP_SUMMARY`), job `continue-on-error` |
  | 28 | `max-parallel`, "require code-owner review" in branch protection |
  | 29 | OIDC (`id-token: write`) in place of a stored cloud key; merge queue; `pull_request` CI runs on the test merge, not the branch head |

- **`pull_request_target` runs the default branch's workflow** from Gitea 29,
  whatever the PR targets, and `actions/checkout` with no `ref:` checks out the
  default branch. It holds secrets: never check out the PR's code in it.
- **Not available:** artifact attestations and GitHub-only actions
  (`github/codeql-action`, `actions/attest*`). Use a checksum file as the
  release's integrity check, and Trivy or osv-scanner in place of CodeQL's
  dependency half.

## Links (Gate 1, checks 5–6)

- Repo: `https://<host>/<owner>/<repo>`
- Release notes: `https://<host>/<owner>/<repo>/releases/tag/v<VERSION>`
- A folder (`SCOPED_REPO.md`): `https://<host>/<owner>/<repo>/src/branch/<default>/<path>`

## Settings the user changes

Claude doesn't change these: hand over the path with the host filled in. Offer
the first three once per repo, at onboarding or the first release:

- **Delete merged branches automatically:** Settings → Repository →
  Advanced Settings → "Delete pull request branch after merge by default". On for new
  repos from Gitea 29, off for older ones. It ends the branch-deletion prompts.
- **Immutable releases** (29): Settings → Repository → Advanced Settings →
  "Enable release immutability". A published release keeps its tag, commit and
  files, so nobody can swap them. Files can't be added after publishing, so
  upload them to a draft and then publish it. A wrong tag can't be reused, only
  superseded by the next version. Not for pull mirrors.
- **An expiry date on access tokens** (29), and a separate token per tool.
- Branch protection: Settings → Branches. Protected tags: Settings → Tags.
  Push mirrors: Settings → Repository → Mirror settings.
