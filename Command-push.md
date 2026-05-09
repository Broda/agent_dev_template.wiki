# /lab push
Push the current branch to origin.
## When To Use It
Use this after a commit when local changes should be pushed to the configured remote.
## Availability
- Modes: Brainstorming mode, Development mode
- Wrapper: `./scripts/lab push`
- Backend intent: `/lab push`
## Syntax
```sh
./scripts/lab push
```
## Arguments
Required:
- None
Optional:
- None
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
- "push these changes"
- "push this branch"
- "publish the branch"
## Example
```sh
./scripts/lab push
```
## Related Commands
- [[/lab commit|Command-commit]]
- [[/lab sync|Command-sync]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
