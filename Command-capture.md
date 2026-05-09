# /lab capture
Add idea intake.
## When To Use It
Use this at the start of brainstorming when a raw project idea should become a tracked candidate.
## Availability
- Modes: Brainstorming mode
- Wrapper: `./scripts/lab capture`
- Backend intent: `/lab capture <idea-id>`
## Syntax
```sh
./scripts/lab capture --idea-id <IDEA_ID> [--title <TITLE>] [--owner <OWNER>] [--problem <PROBLEM>] [--summary <SUMMARY>] [--scope <SCOPE>] [--constraints <CONSTRAINTS>] [--no-sync]
```
## Arguments
Required:
- `--idea-id`
Optional:
- `--title`
- `--owner`
- `--problem`
- `--summary`
- `--scope`
- `--constraints`
- `--no-sync`
## Files And Side Effects
- Files touched: `ideas/_inbox.md`, `IDEA_CATALOG.md`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "capture this idea"
- "save this idea"
- "log this idea"
## Example
```sh
./scripts/lab capture --idea-id reading-tracker --title "Reading Tracker CLI" --summary "Track books, status, and notes"
```
## Related Commands
- [[/lab activate|Command-activate]]
- [[/lab note|Command-note]]
- [[/lab handoff|Command-handoff]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
