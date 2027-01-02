# MegaLinter shared configuration

The [MegaLinter](https://megalinter.io) settings that every Patchwork repository shares.

Add this line to the `.mega-linter.yml` of a repository:

```yaml
EXTENDS: https://raw.githubusercontent.com/nvuillam/megalinter-training-config/main/mega-linter-base.yml
```

A variable defined in the repository replaces the one of the shared file, lists included.

A change pushed to `main` applies to every repository at its next run.
