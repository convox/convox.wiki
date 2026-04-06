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

## Local dev workflow

1. export VERSION={your own descriptive release name} i.e. export VERSION=edlocaldev
2. make release (creates a release for you through GitHub actions.  Give it a few minutes, can check the progress on GitHub.)
3. convox rack update {release name} -r {local rack name} i.e convox rack update edlocaldev -r dev
4. export IMAGE=convox/convox:{release name} && export RACK={rack name} i.e. export IMAGE=convox/convox:edlocaldev && export RACK=dev
5. Make local code changes
6. make dev  (builds your updated code, pushes the image, restarts your local Rack components
7. Check and test your Rack for your updates. Go to #5 and repeat as necessary.
