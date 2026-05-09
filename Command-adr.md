# /lab adr
Create the next sequential development adr.
## When To Use It
Use this in development mode when a technical decision should be recorded as an ADR.
## Availability
- Modes: Development mode
- Wrapper: `./scripts/lab adr`
- Backend intent: `/lab adr <title>`
## Syntax
```sh
./scripts/lab adr --title <TITLE> --decision <DECISION> [--context <CONTEXT>] [--consequence <CONSEQUENCE>] [--alternative <ALTERNATIVE>] [--status <STATUS>] [--deciders <DECIDERS>] [--supersedes <SUPERSEDES>] [--date <DATE>]
```
## Arguments
Required:
- `--title`
- `--decision`
Optional:
- `--context`
- `--consequence`
- `--alternative`
- `--status`
- `--deciders`
- `--supersedes`
- `--date`
## Files And Side Effects
- Files touched: `docs/adr/ADR-XXXX-*.md`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "write an ADR"
- "record this architecture decision"
- "capture this decision as an ADR"
## Example
```sh
./scripts/lab adr --title "Use SQLite for local storage" --decision "Store reading data in SQLite" --context "The first release is local-first"
```
## Related Commands
- [[/lab evidence|Command-evidence]]
- [[/lab note|Command-note]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
