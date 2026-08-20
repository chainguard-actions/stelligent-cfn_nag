<!-- markdownlint-disable -->

# Hardening Report: stelligent--cfn_nag/v0.8.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **stelligent--cfn_nag/v0.8.9** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Multiple workflow files use unpinned `uses:` references with mutable tags or branch names instead of full 40-character commit SHAs. Affected references: codeql-analysis.yml: actions/checkout@v2, github/codeql-action/init@v1, github/codeql-action/analyze@v1. gempush.yml: stelligent/cfn_nag/.github/workflows/tests-linting.yml@master, actions/checkout@v2, release-drafter/release-drafter@v5. github-action.yml: actions/checkout@master, stelligent/cfn_nag@master (×5), github/codeql-action/upload-sarif@v1. tests-linting.yml: actions/checkout@master (×2), ruby/setup-ruby@v1 (×2). vscode_remote_development.yml: actions/checkout@master.

Locations:

- `.github/workflows/codeql-analysis.yml:27`
- `.github/workflows/codeql-analysis.yml:31`
- `.github/workflows/codeql-analysis.yml:36`
- `.github/workflows/gempush.yml:11`
- `.github/workflows/gempush.yml:20`
- `.github/workflows/gempush.yml:31`
- `.github/workflows/github-action.yml:18`
- `.github/workflows/github-action.yml:20`
- `.github/workflows/github-action.yml:25`
- `.github/workflows/github-action.yml:30`
- `.github/workflows/github-action.yml:35`
- `.github/workflows/github-action.yml:41`
- `.github/workflows/github-action.yml:48`
- `.github/workflows/tests-linting.yml:20`
- `.github/workflows/tests-linting.yml:22`
- `.github/workflows/tests-linting.yml:43`
- `.github/workflows/tests-linting.yml:45`
- `.github/workflows/vscode_remote_development.yml:14`

### missing-permissions (severity: medium)

gempush.yml has no top-level `permissions:` key and the `release` job has no job-level `permissions:` block, granting default (potentially broad) permissions to the GITHUB_TOKEN.

Locations:

- `.github/workflows/gempush.yml:1`

### missing-permissions (severity: medium)

vscode_remote_development.yml has no top-level `permissions:` key and the `build` job has no job-level `permissions:` block, granting default (potentially broad) permissions to the GITHUB_TOKEN.

Locations:

- `.github/workflows/vscode_remote_development.yml:1`

### script-injection (severity: high)

Rule (a) violation: The 'Trigger cfn_nag for CodePipeline SAR publish' step in gempush.yml directly interpolates GitHub Actions expressions inside a `run:` shell command string. Offending lines: `-u "stelligent-releasebot:${{secrets.GITHUB_TOKEN}}"` and `https://api.github.com/repos/${{ env.docker_org }}/cfn-nag-pipeline/dispatches`. Any ${{ }} expression inside a run: block is subject to template substitution before the shell processes it, enabling script injection.

Locations:

- `.github/workflows/gempush.yml:40`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, missing-permissions, script-injection

**Notes:**

Fixed all findings across 5 workflow files:

1. **unpinned-uses**: Pinned all 18 unpinned action references to full 40-char commit SHAs with original tag/branch in comments:
   - actions/checkout@v2 → @0717577d45739eb3c851188b29f50ed6c0b2194e
   - actions/checkout@master → @61b9e3751b92087fd0b06925ba6dd6314e06f089
   - github/codeql-action/init@v1, analyze@v1, upload-sarif@v1 → @231aa2c8a89117b126725a0e11897209b7118144
   - release-drafter/release-drafter@v5 → @09c613e259eb8d4e7c81c2cb00618eb5fc4575a7
   - stelligent/cfn_nag@master → @8b5f03da74202ba323a145e9d037ddce6cab9dec
   - ruby/setup-ruby@v1 → @95ef2b042f9d7a56d8268cba8559e2842e2ad01b

2. **missing-permissions**: Added `permissions: contents: read` at top level to gempush.yml and vscode_remote_development.yml; added job-level `permissions: contents: write` to gempush.yml's release job.

3. **script-injection**: In gempush.yml's curl step, moved `${{secrets.GITHUB_TOKEN}}` and `${{ env.docker_org }}` into the step's `env:` block as `GH_TOKEN` and `DISPATCH_ORG`, then referenced them as plain shell variables in the run script.

