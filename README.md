# SaltFlavoredLight .github

This repository provides shared GitHub community health files, issue and pull request templates, Dependabot configuration, and reusable CI workflows for SaltFlavoredLight repositories.

## Reusable workflows

- [Vite CI](.github/workflows/reusable-vite.yml) - installs dependencies, runs linting and tests, builds, and optionally deploys to GitHub Pages.
- [Astro CI](.github/workflows/reusable-astro.yml) - installs dependencies, runs linting and tests, builds, and optionally deploys to GitHub Pages.

### Call a reusable workflow

```yaml
name: Vite CI

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  ci:
    uses: SaltFlavoredLight/.github/.github/workflows/reusable-vite.yml@main
    with:
      deploy_pages: true
      node_version: "20"
```

Set `deploy_pages: false` if the workflow should only build and verify a project.

## Community files

- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md)
- [`CONTRIBUTING.md`](CONTRIBUTING.md)
- [`SECURITY.md`](SECURITY.md)
- [`SUPPORT.md`](SUPPORT.md)
- [Issue templates](.github/ISSUE_TEMPLATE/)
- [Pull request template](.github/pull_request_template.md)

