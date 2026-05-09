# /lab path-note
Append exploration note to current session file.
## When To Use It
Use this for exploration branches, deferred options, and why a path was taken or parked.
## Availability
- Modes: Brainstorming mode
- Wrapper: `./scripts/lab path-note`
- Backend intent: `/lab path-note <idea-id>`
## Syntax
```sh
./scripts/lab path-note --idea-id <IDEA_ID> --title <TITLE> [--summary <SUMMARY>] [--deferred <DEFERRED>] [--session <SESSION>] [--no-sync]
```
## Arguments
Required:
- `--idea-id`
- `--title`
Optional:
- `--summary`
- `--deferred`
- `--session`
- `--no-sync`
## Files And Side Effects
- Files touched: `sessions/*`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "save path note"
- "record this branch"
- "note why we deferred that"
## Example
```sh
./scripts/lab path-note --idea-id reading-tracker --title "Deferred sync" --summary "Cloud sync is useful, but not required for v1" --deferred "true"
```
## Related Commands
- [[/lab activate|Command-activate]]
- [[/lab decide|Command-decide]]
- [[/lab risk|Command-risk]]
- [[/lab handoff|Command-handoff]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
