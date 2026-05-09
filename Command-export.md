# /lab export
Generate an optional archival project summary.
## When To Use It
Use this when the idea packet needs a portable snapshot before handoff or finalization.
## Availability
- Modes: Brainstorming mode
- Wrapper: `./scripts/lab export`
- Backend intent: `/lab export <idea-id>`
## Syntax
```sh
./scripts/lab export --idea-id <IDEA_ID> [--no-sync]
```
## Arguments
Required:
- `--idea-id`
Optional:
- `--no-sync`
## Files And Side Effects
- Files touched: `exports/*`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "save a summary snapshot"
- "export a summary"
- "make a handoff summary"
## Example
```sh
./scripts/lab export --idea-id reading-tracker
```
## Related Commands
- [[/lab handoff|Command-handoff]]
- [[/lab finalize|Command-finalize]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
