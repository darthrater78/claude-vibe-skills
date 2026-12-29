# Dependabot and SHA pin upkeep

Loaded on demand by the dev-skills skill, alongside `WORKFLOW_REFERENCE.md`,
**only when a repo needs a `.github/dependabot.yml`** (new workflows, or the
audit's missing-Dependabot finding), an existing one is missing an ecosystem,
Dependabot alerts are off, or a SHA pin has to be refreshed by hand. The workflow selection and audit
procedures, the review checklist and the template best practices stay in
`WORKFLOW_REFERENCE.md`.

---

## Keeping action SHAs current with Dependabot

**What it does:** Dependabot watches the versions your repo depends on — both
GitHub Action SHAs and application packages. When a new version is released it
opens a PR with the changelog linked. You review the PR, confirm CI passes, and
merge.

**Recommend adding this file to every project**, and **cover every ecosystem the
repo actually uses, not just `github-actions`.** An actions-only config is the
common mistake: the workflow pins stay current while the application's own
packages drift for months, which is exactly the backlog SKILL.md Section 4.1
exists to prevent. Each ecosystem needs its own `updates:` entry — Dependabot
does not infer them.

### `.github/dependabot.yml`

```yaml
version: 2
updates:
  # 1. GitHub Actions — keeps SHA pins and their version comments current
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    # Group all action updates into a single PR to reduce noise
    groups:
      actions:
        patterns:
          - "*"

  # 2. Application packages — one entry per ecosystem in the repo.
  #    Replace "npm" with the real one: pip, cargo, gomod, nuget, maven,
  #    gradle, bundler, composer, docker, terraform, swift, ...
  #    `directory` points at the folder holding the manifest/lockfile.
  #    swift: the folder with `Package.swift` or the `.xcodeproj`
  #    (Xcode-managed packages: github.com since 2026-03, GHES 3.22+).
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
    groups:
      # Patch and minor bumps ride together: one review, not one risk class.
      # A minor bump can still demand a major toolchain change — only a build
      # settles it. Group for review convenience, never as a risk judgement.
      minor-and-patch:
        update-types:
          - "minor"
          - "patch"
    # Majors stay ungrouped: each is a breaking change with its own gates.
```

**Security updates are a separate feature — this file does NOT configure
them.** `dependabot.yml` controls *version updates*: the scheduled "Bump X
from A to B" PRs above. Advisory-driven *security updates* are repository
settings, not a file: Dependabot alerts and Dependabot security updates
("Enabling Dependabot alerts", below). Both must be turned on, and once they are,
they work from the dependency graph for every ecosystem in the repo, whether
or not that ecosystem has an `updates:` entry here.

A repo with a perfect `dependabot.yml` and alerts left off is current but
unwatched: it gets version churn and zero CVE coverage, which reads as
security maintenance and is not — the "Bump X" PRs above never name a CVE or
GHSA identifier, because they can't; nothing was ever watching for one.
Claude cannot flip a repository setting, so when alerts are disabled
(`GET /repos/{owner}/{repo}/dependabot/alerts` returning `403`) this is a
Gate 3 finding to surface, not something to assume is handled because the
file looks right.

**Adaptation notes:**
- Change `interval` to `"monthly"` for less-active projects
- Remove the `groups` section if you prefer one PR per update (easier to review
  individually but more PRs)
- Add `reviewers:` to assign specific people to review these PRs
- For monorepos, add one entry per manifest location with different `directory:`
  values — a nested `package.json` or `requirements.txt` is invisible to a
  root-only entry
- `ignore:` a specific package only with a stated reason; it silences security
  PRs for it too

Its PRs update both the SHA and the version comment.

**Driving a Dependabot PR from an agent: comments don't work.** Posting
`@dependabot rebase` (or `merge`, `squash`) through the GitHub API or an MCP
tool does not trigger Dependabot — the `@` mention arrives with invisible
separators inserted (`·@·d·ependabot`) and Dependabot's own listener never
matches it. The comment posts successfully and nothing happens, which is the
dangerous part: it looks like it worked. Use `update_pull_request_branch`
(GitHub's own "Update branch" action) instead — it merges the base branch in
and fires the push event CI responds to, the same mechanical effect a
`@dependabot rebase` comment was trying to produce.

---

## Enabling Dependabot alerts

GitHub only. On another forge the watch is Renovate plus an offline
vulnerability database (`FORGE_REFERENCE.md`, onboarding step 7).

Alerts and security updates are **repository settings, not a file**, so Claude
cannot turn them on and adding `dependabot.yml` does not turn them on either.
When the alerts endpoint returns `403`, or no credential in the session can
reach it at all, that is an open finding — and an open finding blocks the
release, so the user needs steps they can actually follow, not "Settings →
Code security". Give them this, filled in with the real owner and repo:

> **Enable Dependabot so the scan can run** — about a minute.
>
> 1. Open `https://github.com/<OWNER>/<REPO>/settings/security_analysis`
>    (or: repo → **Settings** → **Advanced Security**, previously
>    **Code security and analysis**).
> 2. **Dependency graph** — if there is an *Enable* button, press it first.
>    Everything below reads from it. It is already on and not switchable for
>    public repos; private repos must turn it on explicitly.
> 3. **Dependabot alerts** → **Enable**. This is the half that finds CVEs.
> 4. **Dependabot security updates** → **Enable**. This opens a PR that fixes
>    an alert, rather than only telling you about it.
> 5. Check **Security** tab → **Dependabot** — it should list alerts, or say
>    there are none. A message that the feature is disabled means step 3 did
>    not take.
>
> Then tell me and I will re-run the check.

**Three cases that make this fail, and what to say about each:**

- **The toggle is greyed out** — the repo is owned by an organization whose
  settings control it. An org owner enables it at
  `https://github.com/organizations/<ORG>/settings/security_analysis`, which
  can apply to all repositories at once. The user may not be that person; say
  so rather than sending them round the loop again.
- **A private repo with no dependency graph** — step 2 is mandatory there.
  Alerts will silently find nothing until it is on.
- **"We have no dependencies, so this does not matter"** — check before
  agreeing. The dependency graph covers **GitHub Actions workflows**, so a
  repo with no package manifest at all still gets real advisory coverage for
  the actions it pins. A repo with a `.github/workflows/` directory has
  something to watch.

**Verify rather than take "done" for an answer.** Re-run
`GET /repos/{owner}/{repo}/dependabot/alerts`: `200` (even with an empty
array) means alerts are on, `403` means they are not. If no credential in the
session can reach that endpoint, say that plainly — the finding stays open on
the user's word alone, or they waive it. Do not mark it fixed from an
unverified "I turned it on".

---

## Updating action SHA pins

To find the current SHA for a version manually:

```bash
# Get the commit SHA for a specific version tag
git ls-remote https://github.com/actions/checkout.git 'refs/tags/v7.0.1*'   # use the ^{} line when there is one
```

When updating, always include the version comment:
```yaml
# Before:
- uses: actions/checkout@old-sha  # v7.0.0
# After:
- uses: actions/checkout@new-sha  # v7.0.1
```
