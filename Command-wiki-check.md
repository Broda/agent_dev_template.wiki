# /lab wiki-check
Verify user-facing changes are paired with wiki updates when enabled.
## When To Use It
Use this before or after wiki rendering to verify wiki configuration and expected output.
## Availability
- Modes: Development mode
- Wrapper: `./scripts/lab wiki-check`
- Backend intent: `/lab wiki-check`
## Syntax
```sh
./scripts/lab wiki-check
```
## Arguments
Required:
- None
Optional:
- None
## Files And Side Effects
- Files touched: sibling wiki checkout status
- Write behavior: `no-write` (read-only)
- Mutation scope: `none`
- Read-only safe: `true`
## Output And Exit Codes
- Output: human-readable status report on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "check wiki sync"
- "verify the wiki is current"
- "check wiki drift"
## Example
```sh
./scripts/lab wiki-check
```
## Related Commands
- [[/lab wiki-render|Command-wiki-render]]
- [[/lab status|Command-status]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
