# YAML quality checks

This repository provides two GitHub Actions workflows:

- [yamllint](../.github/workflows/yamllint.yml) checks YAML using the calling
  repository's `.yamllint` configuration.
- [yaml-formatter](../.github/workflows/yaml-formatter.yml) checks YAML
  formatting and commits `yamlfix` changes to same-repository branches. For
  fork pull requests, it only checks formatting and does not attempt to push.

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
      contents: write
```

The calling repository must include a `.yamllint` configuration for the lint
workflow. The formatter uses yamlfix defaults. The formatter needs
`contents: write` permission to push fixes; repository rules or branch
protection must also permit that push.

No secrets are required by default. If the default `GITHUB_TOKEN` cannot push
because of repository rules, configure an optional `yaml_formatter_token`
secret in the calling repository and pass it to the formatter job with
`secrets`:

```yaml
format:
  uses: cjkrolak/shared_workflows/.github/workflows/yaml-formatter.yml@develop
  permissions:
    contents: write
  secrets:
    yaml_formatter_token: ${{ secrets.yaml_formatter_token }}
```

The token must have permission to write contents in that repository. Fork pull
requests remain check-only and do not receive this secret.

When referencing these workflows from another repository, use a protected
release tag or commit SHA instead of `@develop` if you need a stable version.
