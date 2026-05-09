# /lab evidence
Mark a roadmap task complete and record verification evidence.
## When To Use It
Use this in development mode to attach validation output to roadmap or task progress.
## Availability
- Modes: Development mode
- Wrapper: `./scripts/lab evidence`
- Backend intent: `/lab evidence <task>`
## Syntax
```sh
./scripts/lab evidence --task <TASK> --command <COMMAND> --result <RESULT> [--note <NOTE>] [--no-complete]
```
## Arguments
Required:
- `--task`
- `--command`
- `--result`
Optional:
- `--note`
- `--no-complete`
## Files And Side Effects
- Files touched: `docs/ROADMAP.md`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "record this as evidence"
- "mark this task done"
- "save verification for this task"
## Example
```sh
./scripts/lab evidence --task "MS1.T1" --command "python3 -m unittest discover -s .harness/tests" --result "pass" --note "Governance regression suite passed"
```
## Related Commands
- [[/lab adr|Command-adr]]
- [[/lab note|Command-note]]
- [[/lab wiki-render|Command-wiki-render]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
