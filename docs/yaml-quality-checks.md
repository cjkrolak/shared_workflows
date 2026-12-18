# YAML quality checks

This repository provides two GitHub composite actions:

- [yamllint](../actions/yamllint/action.yml) checks YAML using the calling
  repository's `.yamllint` configuration.
- [yaml-formatter](../actions/yaml-formatter/action.yml) checks YAML
  formatting and commits `yamlfix` changes to same-repository branches when a
  write-capable token is provided. Otherwise it only checks formatting. Fork
  pull requests are always check-only.

## Reuse in another repository

Optionally set `SHARED_ACTION_BRANCH` as described in the
[README](../README.md#select-the-shared-action-version), then add a caller
workflow under `.github/workflows/`:

```yaml
name: YAML quality
on:
  pull_request:
  push:
    branches: [develop, main]
jobs:
  lint:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          repository: cjkrolak/shared_workflows
          ref: ${{ vars.SHARED_ACTION_BRANCH || 'main' }}
          path: shared-workflows
          persist-credentials: false
      - uses: ./shared-workflows/actions/yamllint
  format:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    concurrency:
      group: yaml-formatter-${{ github.head_ref || github.ref_name }}
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v7
        with:
          repository: cjkrolak/shared_workflows
          ref: ${{ vars.SHARED_ACTION_BRANCH || 'main' }}
          path: shared-workflows
          persist-credentials: false
      - uses: ./shared-workflows/actions/yaml-formatter
        with:
          yaml_formatter_token: ${{ secrets.YAML_FORMATTER_TOKEN }}
```

The calling repository must include a `.yamllint` configuration for the lint
action. Each action checks out the calling repository into `caller`, separate
from the shared action checkout, and runs its checks there. The formatter uses
yamlfix defaults. If formatting fails, the
formatter checks the issue and exits unsuccessfully unless a
`yaml_formatter_token` is provided. With that secret, it formats and pushes
changes; repository rules or branch protection must permit the push.

### Create the formatter token

Create a fine-grained personal access token for the account that is allowed to
push to the calling repository:

1. In GitHub, open **Settings → Developer settings → Personal access tokens →
   Fine-grained tokens**, then select **Generate new token**.
2. Select the calling repository as the only repository this token can access,
   and set an expiration.
3. Grant **Contents: Read and write** and **Workflows: Read and write**. The
   Workflows permission is needed when formatting changes workflow files.
4. Generate the token, then immediately copy it. GitHub only displays the
   token once.
5. In the calling repository, open **Settings → Secrets and variables →
   Actions → New repository secret**. Name it `YAML_FORMATTER_TOKEN` and paste
   the token as its value.
6. Pass that repository secret to the action as shown above.

The secret is optional: without it, the formatter only checks and never pushes.
Fork pull requests always remain check-only and do not receive this secret.
Keep the token private, grant access only to the calling repository, and
replace it before it expires. A classic personal access token can be used
instead, but it requires the `repo` and `workflow` scopes.

The existing reusable workflow entry points remain available with literal refs.
