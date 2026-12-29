# Workflow linting template

Read this file only when creating or bumping `lint-workflows.yml`
(`WORKFLOW_REFERENCE.md` decides when).

A dedicated, fast, static-analysis-only workflow for the repo's own
`.github/workflows/**` files: YAML syntax, expression/context typos, job
dependency shape, and a shellcheck pass over `run:` blocks — all via
[`actionlint`](https://github.com/rhysd/actionlint), without waiting for the
app's own suite.

`actionlint` ships as a binary, not a GitHub Action, so it can't be pinned to
a commit SHA the usual way. Pin the version and verify the release's own
checksum before executing it — download an unpinned or unverified binary and
you're running someone else's code with this job's token:

```yaml
name: Lint workflows

on:
  push:
    branches: [main, master]
    paths:
      - '.github/workflows/**'
  pull_request:
    paths:
      - '.github/workflows/**'

permissions:
  contents: read

concurrency:
  group: lint-workflows-${{ github.ref }}
  cancel-in-progress: true

jobs:
  actionlint:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Download actionlint
        env:
          # Bumped by hand; checksum copied from the release's own
          # *_checksums.txt, not computed after the fact, so a tampered or
          # substituted binary is refused rather than silently trusted.
          ACTIONLINT_VERSION: 1.7.12
          ACTIONLINT_SHA256: 8aca8db96f1b94770f1b0d72b6dddcb1ebb8123cb3712530b08cc387b349a3d8
        run: |
          set -euo pipefail
          curl -fsSL -o actionlint.tar.gz \
            "https://github.com/rhysd/actionlint/releases/download/v${ACTIONLINT_VERSION}/actionlint_${ACTIONLINT_VERSION}_linux_amd64.tar.gz"
          echo "${ACTIONLINT_SHA256}  actionlint.tar.gz" | sha256sum -c -
          tar xzf actionlint.tar.gz actionlint

      - name: Run actionlint
        run: ./actionlint -color
```

**Adaptation notes:**
- Check [actionlint's releases page](https://github.com/rhysd/actionlint/releases)
  for the current version and its published `_checksums.txt` when bumping —
  never write the checksum from memory.
