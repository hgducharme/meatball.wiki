Commits to shared branches (e.g. main) or pull requests to shared branches will trigger the continuous integration (CI) pipeline.

The CI pipeline runs consists of two checks:

1. a linter
2, a test suite

The CI pipeline will use Github Actions to spin up a Docker container for each check. Developers should have access to run the exact same CI checks locally, so there are `Makefile` commands to run both the linter and the test suite using the same `Dockerfile`s. The motivation to use Docker inside of Github Actions is because I can't even get my own machine to download `cppcheck` through homebrew (my machine is too old), so running the linter in a Docker container locally allows me to satisfy the requirement of being able to run the same checks on my machine.