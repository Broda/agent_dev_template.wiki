# /lab kill
Move idea to killed state.
## When To Use It
Use this when an idea should be explicitly closed with rationale.
## Availability
- Modes: Brainstorming mode
- Wrapper: `./scripts/lab kill`
- Backend intent: `/lab kill <idea-id>`
## Syntax
```sh
./scripts/lab kill --idea-id <IDEA_ID> [--owner <OWNER>] [--reason <REASON>] [--no-sync]
```
## Arguments
Required:
- `--idea-id`
Optional:
- `--owner`
- `--reason`
- `--no-sync`
## Files And Side Effects
- Files touched: `ideas/_killed.md`, `IDEA_CATALOG.md`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "kill this"
- "drop this idea"
- "archive this as dead"
## Example
```sh
./scripts/lab kill --idea-id reading-tracker --reason "Superseded by a better idea"
```
## Related Commands
- [[/lab capture|Command-capture]]
- [[/lab park|Command-park]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
