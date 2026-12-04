# reservoir-data/actions

Shared reusable GitHub Actions workflows for `reservoir-data` repos.

## `required-checks.yml`

Wraps [`re-actors/alls-green`](https://github.com/re-actors/alls-green) as a reusable
workflow, so a single "CI required checks" branch-protection rule can depend on a
matrix/conditional pipeline without listing every individual job.

### Usage

```yaml
jobs:
  # ... your other jobs (build, test, lint, etc.) ...

  ci:
    name: CI required checks
    if: always()
    needs:
    - build
    - test
    - lint
    uses: reservoir-data/actions/.github/workflows/required-checks.yml@main
    with:
      jobs: ${{ toJSON(needs) }}
      # Optional: comma-separated job names allowed to be skipped/failed.
      allowed-skips: build,test
```

Pin to a tagged release instead of `@main` once one exists, for reproducibility.

## `test-python.yml`

Full CI for Singer taps/targets using the `src/` layout with tox + uv: change
detection, build & verify, a test matrix over the package's supported Python
versions, static analysis, an optional pre-commit run, and a final
**CI required checks** job (alls-green) that aggregates everything.

Build and test are skipped when no runtime files changed, except on `schedule`
and `workflow_dispatch`, which always run.

### Usage

Triggers, concurrency and cron stay in the caller. Name the job `ci` so the
required check is consistently `ci / CI required checks` in every repo.

```yaml
name: Test

on:
  push:
    branches: [main]
  pull_request:
  merge_group:
  schedule:
  - cron: "0 10 * * *"
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions: {}

jobs:
  ci:
    uses: reservoir-data/actions/.github/workflows/test-python.yml@main
    permissions:
      contents: read
      pull-requests: read
    secrets: inherit
    # with:
    #   max-parallel: 1        # default; raise for APIs without rate limits
    #   pre-commit: true       # also run prek
    #   runtime-paths: |       # override files that trigger build/test
    #     src/**
    #     tests/**
```

### Secrets

With `secrets: inherit`, every secret named `<REPO_NAME>_*` (repo name
upper-cased, dashes as underscores, e.g. `TAP_BITLY_TOKEN` for `tap-bitly`) is
exported to the test job as an environment variable. Set `secrets-prefix` to
override the prefix.

### Required check

Require **`ci / CI required checks`** in branch protection / the org ruleset.
Do not require individual matrix jobs.
