# /lab review
Record review/gate.
## When To Use It
Use this to record a readiness gate before handoff, finalization, parking, or killing an idea.
## Availability
- Modes: Brainstorming mode
- Wrapper: `./scripts/lab review`
- Backend intent: `/lab review <idea-id>`
## Syntax
```sh
./scripts/lab review --idea-id <IDEA_ID> --result <RESULT> [--owner <OWNER>] [--session <SESSION>] [--summary <SUMMARY>] [--outcome <OUTCOME>] [--next-action <NEXT_ACTION>] [--no-sync]
```
## Arguments
Required:
- `--idea-id`
- `--result`
Optional:
- `--owner`
- `--session`
- `--summary`
- `--outcome`
- `--next-action`
- `--no-sync`
## Files And Side Effects
- Files touched: `sessions/*`, `IDEA_CATALOG.md`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "review this idea"
- "gate this idea"
- "is this ready?"
## Example
```sh
./scripts/lab review --idea-id reading-tracker --result pass --summary "Ready to finalize v1 scope"
```
## Related Commands
- [[/lab handoff|Command-handoff]]
- [[/lab finalize|Command-finalize]]
- [[/lab park|Command-park]]
- [[/lab kill|Command-kill]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
