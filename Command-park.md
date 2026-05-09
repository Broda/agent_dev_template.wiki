# /lab park
Move idea to parked state.
## When To Use It
Use this when an idea should remain available but is no longer active.
## Availability
- Modes: Brainstorming mode
- Wrapper: `./scripts/lab park`
- Backend intent: `/lab park <idea-id>`
## Syntax
```sh
./scripts/lab park --idea-id <IDEA_ID> [--owner <OWNER>] [--reason <REASON>] [--no-sync]
```
## Arguments
Required:
- `--idea-id`
Optional:
- `--owner`
- `--reason`
- `--no-sync`
## Files And Side Effects
- Files touched: `ideas/_parked.md`, `IDEA_CATALOG.md`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "park this"
- "pause this idea"
- "put this on hold"
## Example
```sh
./scripts/lab park --idea-id reading-tracker --reason "Waiting on product direction"
```
## Related Commands
- [[/lab capture|Command-capture]]
- [[/lab activate|Command-activate]]
- [[/lab kill|Command-kill]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
