# Variant C

Optional indirect-dependency fixture.

Direct dependency under test:

- `axios@^0.21.0`

Extra dependency included to produce a transitive case:

- `mkdirp@0.5.0`

That lockfile pulls in transitive `minimist@0.0.8`.
