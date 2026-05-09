# /lab finalize
Persist canonical state, append finalization history, and switch this repo into development mode.
## When To Use It
Use this to convert a selected brainstormed idea into development mode state and docs.
## Availability
- Modes: Brainstorming mode
- Wrapper: `./scripts/lab finalize`
- Backend intent: `/lab finalize [<idea-id>]`
## Syntax
```sh
./scripts/lab finalize [--idea-id <IDEA_ID>] [--write-export] [--interactive]
```
## Arguments
Required:
- None
Optional:
- `--idea-id`
- `--write-export`
- `--interactive`
## Files And Side Effects
- Files touched: `sessions/*`, `state/project-init.json`, `MODE.md`, `docs/*`, `IDEA_CATALOG.md`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "finalize this repo"
- "switch to development mode"
- "finalize this idea"
## Example
```sh
./scripts/lab finalize --idea-id reading-tracker --write-export
```
## Related Commands
- [[/lab handoff|Command-handoff]]
- [[/lab export|Command-export]]
- [[/lab status|Command-status]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
