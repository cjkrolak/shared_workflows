# shared_workflows
Shared workflows used in multiple repositories.  Refer to docs folder for detailed documentation on each shared action.

Main branch contains stable versions of the shared actions.

Develop branch contains latest versions of the shared actions, Develop branch versions may not be fully tested and may contain bugs.

## Select the shared action version

In the calling repository, optionally create the Actions repository variable
`SHARED_ACTION_BRANCH` under **Settings → Secrets and variables → Actions →
Variables**. Set it to a trusted branch, tag, or commit SHA containing the
desired actions. If unset, callers use `main`. For example:

```yaml
steps:
  - uses: actions/checkout@v7
    with:
      repository: cjkrolak/shared_workflows
      ref: ${{ vars.SHARED_ACTION_BRANCH || 'main' }}
      path: shared-workflows
      persist-credentials: false
  - uses: ./shared-workflows/actions/yamllint
```

The selected ref runs code with the caller's permissions and any secrets passed
to the action. Use a protected ref or a full commit SHA. See the
[YAML checks](docs/yaml-quality-checks.md),
[Black formatter](docs/black-formatter.md), and
[SonarQube monitoring](docs/sonarqube-monitoring.md) guides for complete
workflows. Existing reusable workflow callers remain supported, but GitHub
requires a literal ref in `jobs.<job_id>.uses`; the variable-based approach
uses composite actions instead.
