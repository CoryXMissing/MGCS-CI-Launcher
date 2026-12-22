# MGCS CI Launcher

This repository provides a **public GitHub-hosted runner** for manually checking the private MGCS V100.1 development branch.

- Source repository: `CoryXMissing/-MGCS-Survival-Game` (private)
- Source branch: `v100.1-development`
- Workflow: **MGCS V100.1 Private Source Regression**
- Trigger: manual only (`workflow_dispatch`)
- Runner: standard `ubuntu-latest` hosted runner
- Permissions: launcher repository contents read-only; private source checkout uses a dedicated read-only token.
- No private source, build package, or diagnostic artifact is uploaded by this workflow.

## One-time setup

Create a fine-grained personal access token on GitHub with access limited to the private `-MGCS-Survival-Game` repository and **Contents: Read-only** permission. Add it to this repository as an Actions secret named:

`MGCS_SOURCE_READ_TOKEN`

Do not paste the token into chat, commit it, or place it in workflow text.

Then open **Actions → MGCS V100.1 Private Source Regression → Run workflow**.

## Security notes

The workflow runs code from the private source repository on a public-repository runner. It is manual-only and does not publish artifacts or test logs, but code executed during a run could still access the runner's network. Only run reviewed source revisions, and keep the token read-only and repository-scoped. The checkout action does not persist the token in Git configuration.

## Billing

GitHub documents standard hosted runners in public repositories as free and unlimited. This workflow uses `ubuntu-latest`, not a larger runner.
