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
