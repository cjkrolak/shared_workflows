# Black formatter

The [Black formatter](../actions/black-formatter/action.yml) checks Python
files and Jupyter notebooks using Black and the calling repository's
`pyproject.toml` configuration. When a write token is supplied, it formats
and pushes changes for same-repository pull requests, branch pushes, and
manual branch runs. Without a token, it only checks and fails if formatting
is needed. Fork pull requests, tag pushes, and other events are always
check-only; their checkout never uses the write token.

On a push to `develop`, the formatter pushes a new `black-format-*` branch
and opens a pull request against `develop` instead of pushing directly.
Other supported branch events push to the source branch. Repository rules and
branch protection must permit these operations.

## Reuse in another repository

Optionally set the calling repository's `SHARED_ACTION_BRANCH` variable as
described in the [README](../README.md#select-the-shared-action-version).
Add a workflow under `.github/workflows/`:

```yaml
name: Black formatter
on:
  push:
    branches: [develop, 'feature/**', 'bugfix/**', 'hotfix/**']
  pull_request:
    branches: [develop]
jobs:
  format:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    concurrency:
      group: black-formatter-${{ github.head_ref || github.ref_name }}
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v7
        with:
          repository: cjkrolak/shared_workflows
          ref: ${{ vars.SHARED_ACTION_BRANCH || 'main' }}
          path: shared-workflows
          persist-credentials: false
      - uses: ./shared-workflows/actions/black-formatter
        with:
          black_formatter_token: ${{ secrets.BLACK_FORMATTER_TOKEN }}
```

For write access, create a fine-grained personal access token limited to the
calling repository with **Contents: Read and write** and **Pull requests: Read
and write** permissions. Configure it as `BLACK_FORMATTER_TOKEN` under the
calling repository's **Settings → Secrets and variables → Actions → Secrets**.
The pull request permission is needed for `develop` pushes. Omit the input
and secret for check-only operation. GitHub does not normally pass repository
secrets to workflows from forks.

## Reusable workflow

Alternatively, call the reusable workflow with a literal ref:

```yaml
jobs:
  format:
    uses: cjkrolak/shared_workflows/.github/workflows/black-formatter.yml@main
    secrets:
      black_formatter_token: ${{ secrets.BLACK_FORMATTER_TOKEN }}
```

The secret is optional. Reusable workflow `uses` references cannot contain
`SHARED_ACTION_BRANCH`; use the composite action example to select a ref.
