# Dependency Integrity Audit

Loaded on demand by the dev-skills skill: at **Gate 3 on the release track**
in a project with dependencies, and when the user asks for it ("audit my
dependencies", "is this still the real code", a compromised-package scare).
Section numbers point at `SKILL.md`.

---

A CVE audit asks "is this version known to be bad?". This one asks **"is what
we have the code its publisher released?"** Four questions, each with its own
blind spot, so one passing never stands in for another:

| Question | Catches | Misses |
|---|---|---|
| 1. Is everything pinned? | a version nobody chose | a pinned bad version |
| 2. Is the lockfile honest? | a swapped URL or hash | a bad release locked in good faith |
| 3. Is the installed code what the lockfile names? | files edited after install | anything wrong upstream |
| 4. Did the publisher release it, and is it known malware? | a forged or malicious release | a new one nobody has reported |

**Read-only.** Work in a temp copy outside the repo, with install scripts off
(`--ignore-scripts`): a compromised package runs in its install script. Never
"fix" a mismatch by reinstalling over it, which destroys the evidence.

## 1. Pinned

List what `SECURITY_REFERENCE.md`, "Pin every install", would flag across
**every** place that installs: manifests, lockfile present and committed,
`Dockerfile`/compose images, workflow `run:` steps and tool `version:` inputs,
setup scripts, README install steps, `.pre-commit-config.yaml` revs, and MCP
servers in `.mcp.json` (`npx -y <pkg>` runs whatever is newest at every start).

## 2. The lockfile

**Same version, different hash: treat as tampering until explained.** A
published version never changes. Look through the lockfile's history, for the
ecosystem's hash field (`integrity`, `checksum`, `sha256`, `h1:`):

```bash
git log -p --format='%h %ad %an' --date=short -- package-lock.json   # or yarn.lock, uv.lock, Cargo.lock, go.sum …
```

**Every entry comes from the expected registry and carries a hash.** For npm,
this prints each one that doesn't:

```bash
jq -r '.packages|to_entries[]|select(.key!="" and (.value.link|not) and (.value.inBundle|not))
  |select(((.value.resolved//"")|startswith("https://registry.npmjs.org/")|not) or (.value.integrity|not))
  |"\(.key) \(.value.resolved)"' package-lock.json
```

A private registry is fine when the project's config names it. An extra index
beside the public one (`--extra-index-url`) is a finding: a public package
with the private one's name can win. So are switched-off checks:
`GOSUMDB=off`, `GONOSUMDB`, `GOINSECURE`, `--trusted-host`,
`strict-ssl=false`.

## 3. The installed code

**Signature checks don't read the files on disk.** `npm audit signatures`
still passes after a file in `node_modules` is edited, so compare the tree:

| Ecosystem | Check |
|---|---|
| npm | clean install and diff (below) |
| pnpm, Yarn, uv, Composer | the same, with the locked install from "Pin every install" |
| Yarn (Berry) | also `yarn install --immutable --check-cache`: refetches and compares checksums |
| Python | the hash check below, in the project's own environment |
| Go | `go mod verify`; a `vendor/` folder: `go mod vendor` in a temp copy, then diff |
| .NET | `dotnet restore --locked-mode` in a temp copy; `dotnet nuget verify --all <nupkg>` |
| Rust | `cargo fetch --locked` with an empty `CARGO_HOME` checks every checksum; vendored: `cargo vendor` in a temp copy, then diff |
| Vendored or copied-in code | download the release it claims to be, then diff |

```bash
t=$(mktemp -d) && cp package.json package-lock.json "$t"/ && { [ ! -f .npmrc ] || cp .npmrc "$t"/; } \
  && (cd "$t" && npm ci --ignore-scripts --no-audit --no-fund >/dev/null) && diff -rq "$t/node_modules" node_modules
```

Expected differences: `.package-lock.json`, `.cache`, files a build or
install script made (`build/Release/`, a downloaded binary). Account for each
one by name; a changed `.js` file in a package with no install script is a
finding. Workspaces: copy the whole tree without `node_modules`.

```python
# run with the project's own interpreter: each file against its install record
import base64, hashlib, importlib.metadata as m
n = bad = 0
for d in m.distributions():
    n += 1
    for f in d.files or []:
        if f.hash:
            p = f.locate()
            h = base64.urlsafe_b64encode(hashlib.new(f.hash.mode, p.read_bytes()).digest()).rstrip(b"=").decode() if p.exists() else "missing"
            if h != f.hash.value:
                bad += 1; print("CHANGED", d.metadata["Name"], f)
print(f"{n} packages, {bad} changed files")
```

It trusts the record, which sits beside the files. When it matters, also
diff against a clean install from the lockfile.

## 4. The publisher

- **Known malware:** `osv-scanner scan source -r .` reads the lockfiles. A
  `MAL-` ID is a package published as malware, not a bug: 🚨 Critical.
- **npm:** `npm audit signatures`; pnpm: `pnpm audit signatures`. A package
  that had a provenance attestation and lost it in a newer release is worth a
  look: that is what a stolen publish token looks like.
- **PyPI:** `pypi-attestations verify pypi --repository <repo URL> <file URL>`
  for the packages that publish attestations. Many don't: absence isn't a
  finding.
- **GitHub release binaries:** `gh attestation verify <file> --repo <owner/repo>`,
  or the release's checksum file.
- **Images:** the digest in use against the registry's for that tag
  (`docker buildx imagetools inspect <image:tag>`). A version tag whose digest
  moved was rebuilt or replaced: find out which.
- **Actions:** each SHA resolves to the tag in its comment
  (`WORKFLOW_REFERENCE.md`, checklist).
- **Who publishes it now:** for a direct dependency updated since the last
  audit, a new maintainer or a repo that no longer matches the package page
  gets named to the user.

## Findings

| Finding | Severity |
|---|---|
| A `MAL-` advisory, a same-version hash change, or an installed file that differs with no explanation | 🚨 Critical |
| A failed signature or attestation, a lock entry from an unexpected host, integrity checks switched off | ⚠️ High |
| No lockfile, a lock entry with no hash, an unpinned install, an extra public index | 📝 Medium |

**On a Critical, stop**: no install, build or test, since each can run the
code. Keep the files, tell the user which machines and CI jobs installed it
and since when, and that every credential those could read needs rotating.

They follow the finding lifecycle (`SKILL.md` §4.7). A question no tool here
could answer is reported as unchecked, never as passed. Evidence line, under
the `🔒 SECURITY` row:

```
  deps: npm 412 — pinned ✅ · lockfile ✅ · installed ✅ 0 changed · signatures ✅ 412, 0 MAL (2026-12-29 @ a1b2c3d)
```

**Offer a release-age delay** once, when the project has none: malicious
releases are mostly caught within days. npm `min-release-age=7` (days,
`.npmrc`), pnpm `minimumReleaseAge` (minutes), uv `exclude-newer`, pip
`--uploaded-prior-to P7D`, Dependabot `cooldown`. A security fix is the
exception, taken the same day.
