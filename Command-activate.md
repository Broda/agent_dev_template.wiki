# /lab activate
Move to active.
## When To Use It
Use this when an idea is the current working focus and should get an active session trail.
## Availability
- Modes: Brainstorming mode
- Wrapper: `./scripts/lab activate`
- Backend intent: `/lab activate <idea-id>`
## Syntax
```sh
./scripts/lab activate --idea-id <IDEA_ID> [--title <TITLE>] [--owner <OWNER>] [--session <SESSION>] [--no-sync]
```
## Arguments
Required:
- `--idea-id`
Optional:
- `--title`
- `--owner`
- `--session`
- `--no-sync`
## Files And Side Effects
- Files touched: `ideas/_active.md`, `sessions/*`, `IDEA_CATALOG.md`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "make this active"
- "promote this idea"
- "work on this now"
## Example
```sh
./scripts/lab activate --idea-id reading-tracker --session reading-tracker-001
```
## Related Commands
- [[/lab capture|Command-capture]]
- [[/lab path-note|Command-path-note]]
- [[/lab decide|Command-decide]]
- [[/lab risk|Command-risk]]
- [[/lab review|Command-review]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
