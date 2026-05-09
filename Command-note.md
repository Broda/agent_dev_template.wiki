# /lab note
Create research note from prior gathered context or explicit topic.
## When To Use It
Use this for research, facts, links, questions, and reusable context in either lifecycle mode.
## Availability
- Modes: Brainstorming mode, Development mode
- Wrapper: `./scripts/lab note`
- Backend intent: `/lab note <topic-or-ref>`
## Syntax
```sh
./scripts/lab note --topic <TOPIC> [--source <SOURCE>] [--idea-id <IDEA_ID>] [--tags <TAGS>] [--summary <SUMMARY>] [--summary-file <SUMMARY_FILE>] [--detail <DETAIL>] [--details-file <DETAILS_FILE>] [--fact <FACT>] [--facts-file <FACTS_FILE>] [--question <QUESTION>] [--questions-file <QUESTIONS_FILE>] [--link <LINK>] [--links-file <LINKS_FILE>] [--no-sync]
```
## Arguments
Required:
- `--topic`
Optional:
- `--source`
- `--idea-id`
- `--tags`
- `--summary`
- `--summary-file`
- `--detail`
- `--details-file`
- `--fact`
- `--facts-file`
- `--question`
- `--questions-file`
- `--link`
- `--links-file`
- `--no-sync`
## Files And Side Effects
- Files touched: `notes/*`, `NOTES_CATALOG.md`
- Write behavior: `write` (writes project files)
- Mutation scope: `project-files`
- Read-only safe: `false`
## Output And Exit Codes
- Output: human-readable command result on stdout
- `0` - success
- `1` - runtime or validation failure
- `2` - usage, mode, or registry error
## Natural Language Triggers
- "save that info in notes"
- "save a note on <topic>"
- "save that research"
## Example
```sh
./scripts/lab note --topic "Open Library API" --idea-id reading-tracker --summary "Useful for ISBN metadata lookup" --tags "research,api"
```
## Related Commands
- [[/lab capture|Command-capture]]
- [[/lab path-note|Command-path-note]]
- [[/lab evidence|Command-evidence]]
## Source
- Registry: `.harness/commands/intent_registry.json`
- Wrapper implementation: `scripts/lab`
