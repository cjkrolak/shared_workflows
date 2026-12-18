# SonarQube Cloud monitoring

The `sonarqube-monitoring` action imports open and confirmed
SonarQube Cloud findings into the calling repository as GitHub issues. It
selects the requested impact severities, adds the `sonarqube` label, and
includes the rule, location, branch, and a link to the finding. It checks all
existing GitHub issues, including closed issues, for the SonarQube issue key
and does not create duplicates or reopen closed issues. It does not update or
close issues when findings change.

## Set up the calling repository

1. Enable GitHub Issues and configure a SonarQube Cloud project and analysis
   for the branch to monitor.
2. In the calling repository's **Settings → Secrets and variables → Actions**,
   add the repository variable `SONAR_PROJECT_KEY` with the SonarQube Cloud
   project key, and the repository secret `SONAR_TOKEN` with a SonarQube Cloud
   token authorized to browse the project.
3. Optionally set `SHARED_ACTION_BRANCH` as described in the
   [README](../README.md#select-the-shared-action-version).
4. Add a workflow such as `.github/workflows/sonarqube-monitoring.yml`:

```yaml
name: SonarQube monitoring
on:
  schedule:
    - cron: '0 13 * * 1'
  workflow_dispatch:
jobs:
  monitor:
    runs-on: ubuntu-latest
    permissions:
      issues: write
    concurrency:
      group: sonarqube-monitoring
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v7
        with:
          repository: cjkrolak/shared_workflows
          ref: ${{ vars.SHARED_ACTION_BRANCH || 'main' }}
          path: shared-workflows
          persist-credentials: false
      - uses: ./shared-workflows/actions/sonarqube-monitoring
        with:
          project_key: ${{ vars.SONAR_PROJECT_KEY }}
          branch: develop
          impact_severities: BLOCKER,HIGH
          sonar_token: ${{ secrets.SONAR_TOKEN }}
          github_token: ${{ github.token }}
```

The caller's `GITHUB_TOKEN` must be allowed to write issues, and Actions must
be enabled in the calling repository. No GitHub personal access token or
checkout of the calling repository is required. The schedule, manual
trigger, and concurrency group belong to the caller; scheduled workflows run
from its default branch. Use the same concurrency group for all monitoring
callers in a repository to avoid simultaneous imports.

`project_key`, `sonar_token`, and `github_token` are required.
`branch` defaults to `develop`;
`impact_severities` defaults to `BLOCKER,HIGH` and accepts a comma-separated
list of SonarQube Cloud impact severities (`BLOCKER`, `HIGH`, `MEDIUM`, `LOW`,
`INFO`). The list is an explicit filter, not a minimum threshold. This
workflow uses `https://sonarcloud.io` and does not target self-hosted
SonarQube Server. The existing reusable workflow remains available to callers
using a literal ref.
