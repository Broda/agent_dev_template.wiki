# project-harness

`./scripts/project-harness` manages harness installs from the template. It is the command users reach for when creating or updating a project that uses this template.

## Commands
```sh
./scripts/project-harness new <path> [--origin <url>] [--no-git]
./scripts/project-harness update --dry-run [--source-path <template-checkout> | --source-commit <sha> | --release-version <version>]
./scripts/project-harness update --apply --source-path <template-checkout> --yes [--include-mixed]
./scripts/project-harness validate
```

## `new`
Creates a new harness-based project at the target path. Use `--origin` to configure a git remote and `--no-git` to skip git initialization.

## `update`
Compares or applies harness updates from a source checkout, commit, or release. Start with `--dry-run`; use `--apply --yes` only after reviewing the planned changes. `--include-mixed` opts into files that mix harness-owned and project-owned content.

## `validate`
Runs project-harness validation for the current checkout.

## Related
- [[validate-governance|Tool-validate-governance]]
- [[maintenance wrappers|Tool-maintenance-wrappers]]
