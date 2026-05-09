# /lab decide
Record decision.
## When To Use It
Use this when a choice, tradeoff, or direction should be preserved with rationale.
## Availability
- Modes: Brainstorming mode
- Wrapper: `./scripts/lab decide`
- Backend intent: `/lab decide <decision-slug>`
## Syntax
```sh
./scripts/lab decide --idea-id <IDEA_ID> [--decision-id <DECISION_ID>] [--owner <OWNER>] [--session <SESSION>] [--decision-level <DECISION_LEVEL>] [--situation <SITUATION>] [--chosen-option <CHOSEN_OPTION>] [--rationale <RATIONALE>] [--constraints <CONSTRAINTS>] [--no-sync]
```
## Arguments
Required:
- `--idea-id`
Optional:
- `--decision-id`
- `--owner`
- `--session`
- `--decision-level`
- `--situation`
- `--chosen-option`
- `--rationale`
- `--constraints`
- `--no-sync`
## Files And Side Effects
- Files touched: `sessions/*` and optionally `.harness/brainstorming/docs/adr/*`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "decision: ... because ..."
- "we should do X"
- "record this decision"
## Example
```sh
./scripts/lab decide --idea-id reading-tracker --chosen-option "Use SQLite" --rationale "It keeps the first version local and easy to ship"
```
## Related Commands
- [[/lab activate|Command-activate]]
- [[/lab risk|Command-risk]]
- [[/lab path-note|Command-path-note]]
- [[/lab review|Command-review]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
