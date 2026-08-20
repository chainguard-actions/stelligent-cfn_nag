<!-- markdownlint-disable -->

# Hardening Report: stelligent--cfn_nag/v0.8.10

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **stelligent--cfn_nag/v0.8.10** was hardened automatically. 9 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): In gempush.yml, the 'Trigger cfn_nag for CodePipeline SAR publish' run: block directly interpolates ${{secrets.GITHUB_TOKEN}} and ${{ env.docker_org }} as GitHub Actions expressions inside the shell command string. Any ${{ ... }} expression inside a run: block is a script-injection risk because the value is substituted into the shell command before the shell parses it. Offending lines: `-u "stelligent-releasebot:${{secrets.GITHUB_TOKEN}}"` and `https://api.github.com/repos/${{ env.docker_org }}/cfn-nag-pipeline/dispatches`.

Locations:

- `.github/workflows/gempush.yml:43`

### script-injection (severity: high)

Rule (b): In vscode_remote_development.yml, the 'docker login' run: block uses unquoted shell variable expansions $DOCKER_PASSWORD and $DOCKER_USER (sourced from secrets via env:). Unquoted expansions allow the shell to parse metacharacters from the values. Offending line: `echo $DOCKER_PASSWORD | docker login -u $DOCKER_USER --password-stdin`.

Locations:

- `.github/workflows/vscode_remote_development.yml:23`

### unpinned-uses (severity: high)

Multiple workflow files use mutable tag or branch refs instead of pinned 40-character SHA commit hashes, making them vulnerable to supply-chain attacks. Failing references:
- actions/checkout@v2
- github/codeql-action/init@v1
- github/codeql-action/analyze@v1

Locations:

- `.github/workflows/codeql-analysis.yml:27`

### unpinned-uses (severity: high)

Multiple workflow files use mutable tag or branch refs instead of pinned 40-character SHA commit hashes. Failing references:
- actions/checkout@v2
- release-drafter/release-drafter@v5

Locations:

- `.github/workflows/gempush.yml:16`

### unpinned-uses (severity: high)

Multiple workflow files use mutable tag or branch refs instead of pinned 40-character SHA commit hashes. Failing references:
- actions/checkout@master
- stelligent/cfn_nag@master (used 5 times)
- github/codeql-action/upload-sarif@v1

Locations:

- `.github/workflows/github-action.yml:17`

### unpinned-uses (severity: high)

Multiple workflow files use mutable tag or branch refs instead of pinned 40-character SHA commit hashes. Failing references:
- actions/checkout@master (used twice)
- ruby/setup-ruby@v1 (used twice)

Locations:

- `.github/workflows/tests-linting.yml:27`

### unpinned-uses (severity: high)

Workflow uses a mutable branch ref instead of a pinned 40-character SHA commit hash. Failing reference:
- actions/checkout@master

Locations:

- `.github/workflows/vscode_remote_development.yml:14`

### permissions (severity: medium)

missing-permissions: The workflow file has no top-level permissions: key and no job-level permissions: key on any of its jobs (tests-linting, release). This means the workflow runs with default (potentially broad) permissions.

Locations:

- `.github/workflows/gempush.yml:1`

### permissions (severity: medium)

missing-permissions: The workflow file has no top-level permissions: key and no job-level permissions: key on its only job (build). This means the workflow runs with default (potentially broad) permissions.

Locations:

- `.github/workflows/vscode_remote_development.yml:1`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses, permissions

**Notes:**

Fixed all 9 findings across 5 workflow files:

1. gempush.yml: (a) Moved ${{secrets.GITHUB_TOKEN}} and ${{ env.docker_org }} from run: shell string to step env: block, referencing as $GITHUB_TOKEN and $DOCKER_ORG. (b) Pinned actions/checkout@v2 and release-drafter/release-drafter@v5 to full SHAs. (c) Added top-level permissions: contents: write.

2. vscode_remote_development.yml: (a) Added double quotes around $DOCKER_PASSWORD and $DOCKER_USER in docker login command. (b) Pinned actions/checkout@master to full SHA. (c) Added top-level permissions: contents: read.

3. codeql-analysis.yml: Pinned actions/checkout@v2, github/codeql-action/init@v1, and github/codeql-action/analyze@v1 to full SHAs.

4. github-action.yml: Pinned actions/checkout@master, all 5 uses of stelligent/cfn_nag@master, and github/codeql-action/upload-sarif@v1 to full SHAs.

5. tests-linting.yml: Pinned both uses of actions/checkout@master and both uses of ruby/setup-ruby@v1 to full SHAs (file already had permissions: contents: read).

