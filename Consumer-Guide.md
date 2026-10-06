This page explains how to add `The-Adult-In-The-Room/ci-workflows` to your repository.

## Prerequisites

Your repo must expose these npm scripts and files:

- `.nvmrc` — Node version used by `setup-node`
- `npm run verify` — typecheck, lint, format, unit tests
- `npm run build` — production build
- `npm run test:e2e:acceptance` — acceptance e2e suite
- `npm run test:e2e:smoke` — post-merge smoke e2e suite
- `npm run test:e2e:regression` — scheduled regression suite against production

## Add the PR gate (`verify.yml`)

Create `.github/workflows/ci.yml` in your consumer repo:

```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  verify:
    name: CI
    uses: The-Adult-In-The-Room/ci-workflows/.github/workflows/verify.yml@v2.0.0
    secrets: inherit
    with:
      run-lighthouse: true
```

> Replace `v2.0.0` with the latest immutable semver tag. Never pin to a branch.

## Add post-merge smoke tests

```yaml
name: Smoke

on:
  push:
    branches: [main]

jobs:
  smoke:
    uses: The-Adult-In-The-Room/ci-workflows/.github/workflows/smoke.yml@v2.0.0
    secrets: inherit
```

## Add scheduled regression tests

```yaml
name: Regression

on:
  schedule:
    - cron: "0 6 * * 1" # Mondays at 06:00 UTC
  workflow_dispatch:

jobs:
  regression:
    uses: The-Adult-In-The-Room/ci-workflows/.github/workflows/regression.yml@v2.0.0
    secrets: inherit
    with:
      production-url: "https://your-production-url.example.com"
```

## Add Dependabot auto-merge

```yaml
name: Dependabot Auto-Merge

on:
  pull_request:
    branches: [main]

jobs:
  auto-merge:
    uses: The-Adult-In-The-Room/ci-workflows/.github/workflows/dependabot-auto-merge.yml@v2.0.0
    secrets: inherit
```

## Dependabot configuration

Create `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    groups:
      ci-workflows:
        patterns:
          - "The-Adult-In-The-Room/ci-workflows/*"
      actions:
        patterns:
          - "actions/*"
        exclude-patterns:
          - "The-Adult-In-The-Room/ci-workflows/*"
```

## Branch protection

Require the `CI / verify` check to pass before merging.

## Inputs reference

See each workflow file in `.github/workflows/` for the full list of `workflow_call` inputs. Common ones:

- `verify.yml`: `run-lighthouse` (boolean, default `false`)
- `regression.yml`: `production-url` (string, required)

## Need help?

Open an issue in `The-Adult-In-The-Room/ci-workflows` (not your consumer repo) if the reusable workflow contract changes or checks fail unexpectedly.
