# /lab doctor
Explain finalize-readiness and source evidence.
## When To Use It
Use this when a brainstorming workspace may be incomplete, stale, or inconsistent.
## Availability
- Modes: Brainstorming mode
- Wrapper: `./scripts/lab doctor`
- Backend intent: `/lab doctor [<idea-id>]`
## Syntax
```sh
./scripts/lab doctor [--idea-id <IDEA_ID>]
```
## Arguments
Required:
- None
Optional:
- `--idea-id`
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
- "why is finalize blocked?"
- "what exactly is missing before finalize?"
- "show me where finalize is getting values from"
## Example
```sh
./scripts/lab doctor --idea-id reading-tracker
```
## Related Commands
- [[/lab status|Command-status]]
- [[/lab audit|Command-audit]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
