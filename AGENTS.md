# Repository Guidance

This repository contains shared GitHub Actions, including reusable workflows,
composite actions, and supporting files. Keep changes focused on creating,
maintaining, testing, or documenting those actions.

## YAML

- Treat YAML as the primary implementation format and follow the existing
  structure and conventions.
- Lint every changed YAML file with
  `yamllint --config-file .yamllint <changed-yaml-files>`.
- Fix reported lint errors and warnings before considering the change complete.
- Validate workflow and action syntax with available project checks.

## Tests

- Add or update tests when they help verify action behavior. A Python unit test
  suite may be used for this purpose; follow its existing conventions when
  present.
- Run the relevant tests and report any checks that could not be run.

## Documentation

- Document every action in `docs/` and keep its documentation in sync with its
  interface and behavior.
- Include a YAML example showing how a calling repository uses the action.
- Document any required repository variables and secrets, including their
  purpose and where they must be configured.
