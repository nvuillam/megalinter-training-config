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

The shared `mega-linter-base.yml` lists it in `PLUGINS`, so repositories extending the base run it without further setup.
