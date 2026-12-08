# megalinter-training-config

Shared MegaLinter configuration for Patchwork repositories.

Add to a repository's `.mega-linter.yml`:

```yaml
EXTENDS:
  - https://raw.githubusercontent.com/nvuillam/megalinter-training-config/main/mega-linter-base.yml
```

Settings specific to a repository (flavor, version, excluded paths, native linters) stay in its own `.mega-linter.yml`.
