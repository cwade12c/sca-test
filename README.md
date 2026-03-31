# sca-test

Small public repo for validating GitHub-hosted Dependabot behavior across a few npm repository shapes.

## Variants

- `sca-test-vara`: npm manifest only, no lockfile
- `sca-test-varb`: same manifest plus `package-lock.json`
- `sca-test-varc`: lockfile-backed variant with a second dependency to make transitive behavior easier to inspect

## Core test input

- direct dependency: `axios@^0.21.0`
- expected lockfile resolution: `axios@0.21.4`

The worktree branches are intended to be pushed separately so each branch can be inspected in GitHub with the same repository history and branch topology.

## Default branch note

GitHub-hosted Dependabot version updates read `.github/dependabot.yml` from the repository default branch.

This repo's default branch should keep a config that targets:

- `sca-test-vara`
- `sca-test-varb`
- `sca-test-varc`

That lets you keep one public repo and test each variant branch without repeatedly changing the default branch.
