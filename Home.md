Welcome to the convox wiki!

## Release Process

1. Create a `staging` branch from the latest `master`.
2. Review and merge your PR into the `staging` branch.
3. Once all PRs for the release are merged, create a PR against `master` from the `staging` branch.
4. Create an RC release from the `staging` branch.
5. On your local machine, pull the `staging` branch and run the following:
   ```
   VERSION=<version>rc1 make release
   ```
6. In the GitHub Actions page, a release workflow will start running. Once the release task is complete, you can use that `version` to test the release.
7. For a prod release, merge `staging` into `master`. Then, on your local machine, pull the latest `master` and run:
   ```
   VERSION=<version> make release
   ```
8. Once the GitHub Actions workflow run is complete, write the patch notes and mark the release as latest.
