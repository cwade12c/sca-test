# sca-test

Small public repo for validating GitHub-hosted Dependabot behavior across a few npm repository shapes.

## Variants

- `variants/vara`: npm manifest only, no lockfile
- `variants/varb`: same manifest plus `package-lock.json`
- `variants/varc`: lockfile-backed variant with a second dependency to make transitive behavior easier to inspect

## Core test input

- direct dependency: `axios@^0.21.0`
- expected lockfile resolution: `axios@0.21.4`

## Layout

All three fixtures live on the repository default branch in separate directories so GitHub-hosted Dependabot can discover and monitor them from one public repo without relying on `target-branch`.

This makes it easier to compare:

- manifest-only npm behavior
- lockfile-backed npm behavior
- a direct-plus-transitive case in the same repository
