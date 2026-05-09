# finalize-project

`./scripts/finalize-project` is the direct finalization wrapper. It calls the same finalization implementation exposed by [[/lab finalize|Command-finalize]].

## When To Use It
Use this when an idea is ready to become the development-mode project and you want the explicit finalization entrypoint rather than the `/lab` alias.

## Syntax
```sh
./scripts/finalize-project [--idea-id <id>] [--write-export] [--interactive]
```

## Options
- `--idea-id <id>` - finalize a specific idea.
- `--write-export` - write an export packet during finalization.
- `--interactive` - collect missing finalization values interactively.

## Side Effects
- Updates `MODE.md` to development mode.
- Writes `state/project-init.json`.
- Renders development governance docs from `.harness/development/templates/`.
- Moves root brainstorming history into `.harness/history/` as part of finalization.

## Related
- [[/lab finalize|Command-finalize]]
- [[/lab handoff|Command-handoff]]
- [[validate-governance|Tool-validate-governance]]
