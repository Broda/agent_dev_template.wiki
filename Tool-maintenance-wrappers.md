# Maintenance Wrappers

These scripts are mostly for template maintainers, but they are useful to understand because they keep generated docs, validation, and plugin mirrors in sync.

## Documentation Renderers
```sh
./scripts/render-intent-docs
./scripts/render-development-docs
```

`render-intent-docs` regenerates `.harness/commands/COMMANDS.md` and `.harness/commands/CONVERSATIONAL_MODE.md` from `.harness/commands/intent_registry.json`.

`render-development-docs` renders development documentation templates from `.harness/development/templates/` using `state/project-init.json`.

## Validation Wrappers
```sh
./scripts/validate-brainstorming
./scripts/validate-development
./scripts/validate-governance
```

Use the mode-specific validators when diagnosing one side of the lifecycle. Use `validate-governance` for the normal full check.

## Convenience Wrappers
```sh
./scripts/lab-note
./scripts/lab-sync
./scripts/sync-plugin-skills
```

`lab-note` calls the same implementation as [[/lab note|Command-note]]. `lab-sync` calls the same implementation as [[/lab sync|Command-sync]]. `sync-plugin-skills` copies repo-scoped skill changes into the packaged plugin mirror under `.harness/plugins/project-lifecycle-lab/skills/`.

## Related
- [[Command Reference|Command-Reference]]
- [[validate-governance|Tool-validate-governance]]
- [[project-harness|Tool-project-harness]]
