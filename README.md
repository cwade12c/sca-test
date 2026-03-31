# Variant C

This optional branch keeps the same direct axios test but adds a second dependency intended to produce a small indirect dependency case.

Dependencies:

- `axios@^0.21.0`
- `mkdirp@0.5.0`

`mkdirp@0.5.0` pulls in `minimist` transitively, which makes this branch useful when comparing direct updates against indirect lockfile-driven findings.
