# GitHub Workflows for Sleeping King Studios

Reusable GitHub Actions workflows.

## Defined Workflows

### Build And Deploy Pages

Workflow for deploying Jekyll sites to GitHub pages.

```yml
name: Deploy Jekyll site to Pages

on:
  push: {}
  pull_request: {}
  workflow_dispatch: {}

permissions:
  contents: read
  pages: write
  id-token: write

# Allow only one concurrent deployment, skipping runs queued between the run in-progress and latest queued.
# However, do NOT cancel in-progress runs as we want to allow these production deployments to complete.
concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build-and-deploy-pages:
    uses: ./.github/workflows/build-and-deploy-pages.yml
    with:
      deploy-branch: 'main'
      ruby-version: '3.3'

```

Builds and deploys the Jekyll application in the current repository.

Internally, this workflow runs two steps:

- `build` generates the Jekyll application, ensuring that there are no errors during the build process. This step runs on all branches and pull requests. If the build is successful and the branch is authorized to deploy to `github-pages`, uploads the build artifact.
- `deploy` triggers the deployment to `github-pages`. This step only runs for the authorized branch (see `deploy-branch`, below).

#### Parameters

deploy-branch
: The branch for the repository authorized to deploy to `github-pages`. Optional, defaults to `'main'`.

ruby-version
: The version of Ruby used to generate the site.
