# YAML quality checks

This repository provides two GitHub Actions workflows:

- [yamllint](../.github/workflows/yamllint.yml) checks YAML using the calling
  repository's `.yamllint` configuration.
- [yaml-formatter](../.github/workflows/yaml-formatter.yml) checks YAML
  formatting and commits `yamlfix` changes to same-repository branches when a
  write-capable token is provided. Otherwise it only checks formatting. Fork
  pull requests are always check-only.

## Reuse in another repository

Add a caller workflow under `.github/workflows/` and invoke the workflows with
`jobs.<job_id>.uses`:

```yaml
name: YAML quality
on:
  pull_request:
  push:
    branches: [develop, main]
jobs:
  lint:
    uses: cjkrolak/shared_workflows/.github/workflows/yamllint.yml@develop
  format:
    uses: cjkrolak/shared_workflows/.github/workflows/yaml-formatter.yml@develop
    permissions:
      contents: read
    secrets:
      yaml_formatter_token: ${{ secrets.YAML_FORMATTER_TOKEN }}
```

The calling repository must include a `.yamllint` configuration for the lint
workflow. The formatter uses yamlfix defaults. If formatting fails, the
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
6. Pass that repository secret to the reusable workflow as shown above.

The secret is optional: without it, the formatter only checks and never pushes.
Fork pull requests always remain check-only and do not receive this secret.
Keep the token private, grant access only to the calling repository, and
replace it before it expires. A classic personal access token can be used
instead, but it requires the `repo` and `workflow` scopes.

When referencing these workflows from another repository, use a protected
release tag or commit SHA instead of `@develop` if you need a stable version.
