# /lab audit
Validate integrity.
## When To Use It
Use this for a non-mutating governance scan across the current harness state.
## Availability
- Modes: Brainstorming mode, Development mode
- Wrapper: `./scripts/lab audit`
- Backend intent: `/lab audit`
## Syntax
```sh
./scripts/lab audit
```
## Arguments
Required:
- None
Optional:
- None
## Files And Side Effects
- Files touched: `scripts/validate-governance`
- Write behavior: `no-write` (read-only)
- Mutation scope: `none`
- Read-only safe: `true`
## Output And Exit Codes
- Output: governance validation summary on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "run audit"
- "validate the repo"
- "check governance"
## Example
```sh
./scripts/lab audit
```
## Related Commands
- [[/lab status|Command-status]]
- [[/lab doctor|Command-doctor]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
