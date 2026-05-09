# /lab sync
Perform explicit commit plus push sync.
## When To Use It
Use this for the harness sync path that combines local workflow sync behavior behind one command.
## Availability
- Modes: Brainstorming mode, Development mode
- Wrapper: `./scripts/lab sync`
- Backend intent: `/lab sync [message]`
## Syntax
```sh
./scripts/lab sync [message and git sync args]
```
## Arguments
Required:
- None
Optional:
- `message and git sync args`
## Files And Side Effects
- Files touched: git metadata and working tree
- Write behavior: `git` (runs git workflow operations)
- Mutation scope: `git`
- Read-only safe: `false`
## Output And Exit Codes
- Output: git command progress and result on stdout/stderr
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "sync the repo"
- "commit and push this"
- "sync these changes"
## Example
```sh
./scripts/lab sync
```
## Related Commands
- [[/lab commit|Command-commit]]
- [[/lab push|Command-push]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
