# Mise Upgrade

Opens a pull request that updates `.tool-versions` using `mise upgrade --bump --minimum-release-age 3d`.
Releases less than 3 days old are ignored.

The workflow fails if the repository has no `.tool-versions` file.

## Usage

Create `.github/workflows/mise-upgrade.yaml` in the calling repository:

```yaml
name: Mise Upgrade

on:
  schedule:
    - cron: "0 6 * * MON"
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

jobs:
  mise-upgrade:
    uses: guardian/.github/.github/workflows/mise-upgrade.yaml@v1
```

Replace `v1` with the [latest release](https://github.com/guardian/.github/releases) (or pin to a commit SHA).

## Requirements

- The caller must grant `contents: write` and `pull-requests: write`; a reusable workflow cannot be given more permissions than its caller.
- Enable **Settings → Actions → General → Workflow permissions → Allow GitHub Actions to create and approve pull requests**.
- PRs created with `GITHUB_TOKEN` do not trigger other workflows, so CI will not run on them automatically.

## Behaviour

The workflow pushes to a fixed `mise-upgrade` branch (force-pushed on each run) and opens a PR if none is already open.
