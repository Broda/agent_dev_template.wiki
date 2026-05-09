# /lab commit
Create an explicit git commit.
## When To Use It
Use this when harness workflow changes should be committed with the standard local git behavior.
## Availability
- Modes: Brainstorming mode, Development mode
- Wrapper: `./scripts/lab commit`
- Backend intent: `/lab commit [message]`
## Syntax
```sh
./scripts/lab commit [--message <MESSAGE>]
```
## Arguments
Required:
- None
Optional:
- `--message`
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
- "commit this milestone"
- "make a commit"
- "commit these changes"
## Example
```sh
./scripts/lab commit --message "Capture reading tracker scope"
```
## Related Commands
- [[/lab push|Command-push]]
- [[/lab sync|Command-sync]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
