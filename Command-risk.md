# /lab risk
Record risk.
## When To Use It
Use this when an uncertainty or failure mode is important enough to revisit later.
## Availability
- Modes: Brainstorming mode
- Wrapper: `./scripts/lab risk`
- Backend intent: `/lab risk <idea-id>`
## Syntax
```sh
./scripts/lab risk --idea-id <IDEA_ID> [--risk-id <RISK_ID>] [--owner <OWNER>] [--session <SESSION>] [--statement <STATEMENT>] [--mitigation <MITIGATION>] [--contingency <CONTINGENCY>] [--probability <PROBABILITY>] [--impact <IMPACT>] [--no-sync]
```
## Arguments
Required:
- `--idea-id`
Optional:
- `--risk-id`
- `--owner`
- `--session`
- `--statement`
- `--mitigation`
- `--contingency`
- `--probability`
- `--impact`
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
- "risk: ..."
- "log this risk"
- "what could go wrong here?"
## Example
```sh
./scripts/lab risk --idea-id reading-tracker --statement "Import parsing may be brittle" --mitigation "Start with CSV only"
```
## Related Commands
- [[/lab decide|Command-decide]]
- [[/lab path-note|Command-path-note]]
- [[/lab review|Command-review]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
