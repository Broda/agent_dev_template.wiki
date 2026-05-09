# /lab status
Report current mode plus brainstorming or development context.
## When To Use It
Use this to quickly see current mode, active idea signals, and workflow state.
## Availability
- Modes: Brainstorming mode, Development mode
- Wrapper: `./scripts/lab status`
- Backend intent: `/lab status`
## Syntax
```sh
./scripts/lab status
```
## Arguments
Required:
- None
Optional:
- None
## Files And Side Effects
- Files touched: no write
- Write behavior: `no-write` (read-only)
- Mutation scope: `none`
- Read-only safe: `true`
## Output And Exit Codes
- Output: human-readable status report on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "what's the current state?"
- "show me status"
- "where are we now?"
## Example
```sh
./scripts/lab status
```
## Related Commands
- [[/lab doctor|Command-doctor]]
- [[/lab audit|Command-audit]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
