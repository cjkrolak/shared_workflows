# SonarQube Cloud monitoring

The reusable `sonarqube-monitoring` workflow imports open and confirmed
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
3. Add a workflow such as `.github/workflows/sonarqube-monitoring.yml`:

```yaml
name: SonarQube monitoring
on:
  schedule:
    - cron: '0 13 * * 1'
  workflow_dispatch:
jobs:
  monitor:
    permissions:
      issues: write
    uses: cjkrolak/shared_workflows/.github/workflows/sonarqube-monitoring.yml@main
    with:
      project_key: ${{ vars.SONAR_PROJECT_KEY }}
      branch: develop
      impact_severities: BLOCKER,HIGH
    secrets:
      sonar_token: ${{ secrets.SONAR_TOKEN }}
```

The caller's `GITHUB_TOKEN` must be allowed to write issues, and Actions must
be enabled in the calling repository. No GitHub personal access token or
checkout is required. The schedule and manual trigger belong to the caller;
scheduled workflows run from its default branch.

`project_key` and `sonar_token` are required. `branch` defaults to `develop`;
`impact_severities` defaults to `BLOCKER,HIGH` and accepts a comma-separated
list of SonarQube Cloud impact severities (`BLOCKER`, `HIGH`, `MEDIUM`, `LOW`,
`INFO`). The list is an explicit filter, not a minimum threshold. This
workflow uses `https://sonarcloud.io` and does not target self-hosted
SonarQube Server. Runs in the same calling repository are serialized to
prevent duplicate issue creation.

Use a protected release tag or commit SHA instead of `@main` when a pinned
version is required.
