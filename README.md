# Variant B

This branch is the lockfile-backed version of Variant A.

It contains:

- `package.json`
- `package-lock.json`
- `.github/dependabot.yml`

The manifest range is still `axios@^0.21.0`, while the lockfile should resolve that to `axios@0.21.4`.
