# /lab wiki-render
Render friendly github wiki pages when wiki support is enabled.
## When To Use It
Use this in development mode to render development docs into the configured GitHub wiki checkout.
## Availability
- Modes: Development mode
- Wrapper: `./scripts/lab wiki-render`
- Backend intent: `/lab wiki-render`
## Syntax
```sh
./scripts/lab wiki-render
```
## Arguments
Required:
- None
Optional:
- None
## Files And Side Effects
- Files touched: sibling wiki checkout
- Write behavior: `write` (writes project files)
- Mutation scope: `external-wiki`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "generate the wiki"
- "update the wiki pages"
- "render wiki docs"
## Example
```sh
./scripts/lab wiki-render
```
## Related Commands
- [[/lab wiki-check|Command-wiki-check]]
- [[/lab evidence|Command-evidence]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
