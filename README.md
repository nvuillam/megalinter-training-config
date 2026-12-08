# megalinter-training-config

Shared MegaLinter configuration for Patchwork repositories.

Add to a repository's `.mega-linter.yml`:

```yaml
EXTENDS:
  - https://raw.githubusercontent.com/nvuillam/megalinter-training-config/main/mega-linter-base.yml
```

Settings specific to a repository (flavor, version, excluded paths, native linters) stay in its own `.mega-linter.yml`.

## Hackathon plugin

[mega-linter-plugin-hackathon](mega-linter-plugin-hackathon/hackathon.megalinter-descriptor.yml) adds the `HACKATHON_GREP` linter, which reports every line containing `HACKATHON-TODO`.

Add to a repository's `.mega-linter.yml`:

```yaml
PLUGINS:
  - https://raw.githubusercontent.com/nvuillam/megalinter-training-config/main/mega-linter-plugin-hackathon/hackathon.megalinter-descriptor.yml
```
