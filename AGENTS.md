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
- Expose shared logic as composite actions so callers can check out this
  repository using `${{ vars.SHARED_ACTION_BRANCH || 'main' }}` as the ref and
  invoke the action by a literal local path. Keep reusable workflow entry
  points compatible and backed by the same implementation.
- For file-specific checks, trigger on pull requests targeting `develop` with
  relevant path filters, and run checks only when relevant files were added or
  modified. Keep the checks repository-wide rather than restricting them to
  changed files. Apply equivalent gating to reusable workflow callers.

## Tests

- Add or update tests when they help verify action behavior. A Python unit test
  suite may be used for this purpose; follow its existing conventions when
  present.
- Run the relevant tests and report any checks that could not be run.

## Documentation

- Document every action in `docs/` and keep its documentation in sync with its
  interface and behavior.
- Include a YAML example showing how a calling repository uses the action.
- Show the variable-selected checkout and `main` fallback in caller examples;
  never put expressions in a `uses` reference.
- Document any required repository variables and secrets, including their
  purpose and where they must be configured.
