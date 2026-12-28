# Vaikaparts pecunia

Check what the word pecunia means. Ouhh, maybe you have to discover what
language it is first X).

## Versioning

Only merged pull requests to `prepproduction` and `production` trigger release versioning. PR titles use Conventional Commits: `feat!` or `BREAKING CHANGE` selects a major version, `feat` a minor version, and other types a patch. Merges to `prepproduction` create immutable `vX.Y.Z-beta.N` tags; promotions to `production` create the stable `vX.Y.Z` tag and GitHub Release. The former `preprod` branch has been renamed to `prepproduction`.
