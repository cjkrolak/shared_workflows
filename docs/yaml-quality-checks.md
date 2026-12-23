# YAML quality checks

This repository provides two GitHub composite actions:

- [yamllint](../actions/yamllint/action.yml) checks YAML using the calling
  repository's `.yamllint` configuration.
- [yaml-formatter](../actions/yaml-formatter/action.yml) checks YAML
  formatting and commits `yamlfix` changes for same-repository pull requests,
  branch pushes, and manual branch runs when a write-capable token is provided.
  Otherwise it only checks formatting.

The examples run on pull requests into `develop` that add or modify `.yml` or
`.yaml` files. Both checks scan all YAML files in the calling repository.
The composite actions can also be used on other events if a caller deliberately
configures them.

The [relevant-changes](../actions/relevant-changes/action.yml) action provides
the additional added/modified check: set its required `file_type` input to
`yaml` or `python`, and run the check when its `changed` output is `true`.
It returns `false` outside pull requests into `develop` and requires only
read access to repository contents. GitHub path filters can also start a
workflow for deleted files; this action skips the check for deletion-only PRs.

## Reuse in another repository

Optionally set `SHARED_ACTION_BRANCH` as described in the
[README](../README.md#select-the-shared-action-version), then add a caller
workflow under `.github/workflows/`:

```yaml
name: YAML quality
on:
  pull_request:
    branches: [develop]
    paths: ['**/*.yml', '**/*.yaml']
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
      - uses: ./shared-workflows/actions/relevant-changes
        id: changes
        with:
          file_type: yaml
      - uses: ./shared-workflows/actions/yamllint
        if: steps.changes.outputs.changed == 'true'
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
      - uses: ./shared-workflows/actions/relevant-changes
        id: changes
        with:
          file_type: yaml
      - uses: ./shared-workflows/actions/yaml-formatter
        if: steps.changes.outputs.changed == 'true'
        with:
          yaml_formatter_token: ${{ secrets.YAML_FORMATTER_TOKEN }}
```

The calling repository must include a `.yamllint` configuration for the lint
action; you can start with this repository's [configuration](../.yamllint).
Each action checks out the calling repository into `caller`, separate from the
shared action checkout, and runs its checks there. The formatter uses yamlfix
defaults. Without `yaml_formatter_token`, it fails when formatting is needed.
With that secret, it formats and pushes changes on the supported branch events;
repository rules or branch protection must permit the push. Fork pull requests,
tag pushes, scheduled runs, and other events are check-only even if a token is
provided. The write token is not used for their checkout.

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
GitHub does not normally pass repository secrets to workflows from forks.
Keep the token private, grant access only to the calling repository, and
replace it before it expires. A classic personal access token can be used
instead, but it requires the `repo` and `workflow` scopes.

## Reusable workflows

The workflows in this repository run the same composite actions for relevant
pull requests into `develop`. Other repositories may also call them as reusable
workflows, with a literal ref and matching caller-side path filters:

```yaml
name: YAML quality
on:
  pull_request:
    branches: [develop]
    paths: ['**/*.yml', '**/*.yaml']
jobs:
  lint:
    uses: cjkrolak/shared_workflows/.github/workflows/yamllint.yml@main
  format:
    uses: cjkrolak/shared_workflows/.github/workflows/yaml-formatter.yml@main
    secrets:
      yaml_formatter_token: ${{ secrets.YAML_FORMATTER_TOKEN }}
```

The formatter secret is optional here too; omit `secrets` for check-only use.
Reusable workflow calls cannot use `SHARED_ACTION_BRANCH` in `uses`; use the
composite action example above to select a ref with that variable.
