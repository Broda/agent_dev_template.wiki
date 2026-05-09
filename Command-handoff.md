# /lab handoff
Compile brainstormed idea and session details into canonical draft state before finalization.
## When To Use It
Use this to prepare or check the structured packet that finalization consumes.
## Availability
- Modes: Brainstorming mode
- Wrapper: `./scripts/lab handoff`
- Backend intent: `/lab handoff [<idea-id>]`
## Syntax
```sh
./scripts/lab handoff [--idea-id <IDEA_ID>] [--check] [--no-sync]
```
## Arguments
Required:
- None
Optional:
- `--idea-id`
- `--check`
- `--no-sync`
## Files And Side Effects
- Files touched: `state/project-init.json`, `sessions/*`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "prepare the handoff"
- "make sure nothing gets lost"
- "distill this idea for finalization"
## Example
```sh
./scripts/lab handoff --idea-id reading-tracker --check
```
## Related Commands
- [[/lab review|Command-review]]
- [[/lab export|Command-export]]
- [[/lab finalize|Command-finalize]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
