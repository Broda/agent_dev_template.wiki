# Command Reference
This section is the user-facing command map for the harness template. It summarizes the stable scripts and `/lab` subcommands so users can understand behavior without reading implementation files under `.harness/`.
The `/lab` command pages are derived from `.harness/commands/intent_registry.json`; parser help and wrapper-tool notes are included where the registry does not describe a direct script.
## Stable Entrypoints
- `./scripts/lab` - canonical lifecycle CLI for brainstorming and development commands.
- `./scripts/finalize-project` - direct finalization wrapper for converting a selected idea into development mode.
- `./scripts/validate-governance` - direct full governance validation wrapper.
- `./scripts/project-harness` - scaffold, validate, and update harness-based projects.
- `./scripts/render-intent-docs`, `./scripts/render-development-docs`, `./scripts/sync-plugin-skills`, and validation wrappers - template-maintenance helpers.
## `/lab` Commands
### Brainstorming lifecycle
- [[/lab capture|Command-capture]] - add idea intake.
- [[/lab activate|Command-activate]] - move to active.
- [[/lab decide|Command-decide]] - record decision.
- [[/lab risk|Command-risk]] - record risk.
- [[/lab path-note|Command-path-note]] - append exploration note to current session file.
- [[/lab note|Command-note]] - create research note from prior gathered context or explicit topic.
- [[/lab review|Command-review]] - record review/gate.
- [[/lab handoff|Command-handoff]] - compile brainstormed idea and session details into canonical draft state before finalization.
- [[/lab export|Command-export]] - generate an optional archival project summary.
- [[/lab finalize|Command-finalize]] - persist canonical state, append finalization history, and switch this repo into development mode.
- [[/lab park|Command-park]] - move idea to parked state.
- [[/lab kill|Command-kill]] - move idea to killed state.
### Inspection and validation
- [[/lab status|Command-status]] - report current mode plus brainstorming or development context.
- [[/lab doctor|Command-doctor]] - explain finalize-readiness and source evidence.
- [[/lab audit|Command-audit]] - validate integrity.
- [[/lab wiki-check|Command-wiki-check]] - verify user-facing changes are paired with wiki updates when enabled.
### Development governance
- [[/lab evidence|Command-evidence]] - mark a roadmap task complete and record verification evidence.
- [[/lab adr|Command-adr]] - create the next sequential development ADR.
- [[/lab wiki-render|Command-wiki-render]] - render friendly GitHub Wiki pages when wiki support is enabled.
- [[/lab wiki-check|Command-wiki-check]] - verify user-facing changes are paired with wiki updates when enabled.
- [[/lab note|Command-note]] - create research note from prior gathered context or explicit topic.
### Git sync
- [[/lab commit|Command-commit]] - create an explicit git commit.
- [[/lab push|Command-push]] - push the current branch to origin.
- [[/lab sync|Command-sync]] - perform explicit commit plus push sync.
## Direct Wrapper Tools
- [[finalize-project|Tool-finalize-project]] - Direct wrapper for finalization.
- [[validate-governance|Tool-validate-governance]] - Full harness governance validation.
- [[project-harness|Tool-project-harness]] - Scaffold, update, and validate harness installs.
- [[render-intent-docs|Tool-render-intent-docs]] - Regenerate command documentation from the intent registry.
- [[render-development-docs|Tool-render-development-docs]] - Render development docs from project state and templates.
- [[validate-brainstorming|Tool-validate-brainstorming]] - Brainstorming-mode validation.
- [[validate-development|Tool-validate-development]] - Development-mode validation.
- [[lab-note|Tool-lab-note]] - Direct note capture convenience wrapper.
- [[lab-sync|Tool-lab-sync]] - Direct sync convenience wrapper.
- [[sync-plugin-skills|Tool-sync-plugin-skills]] - Sync repo-scoped skills into the packaged plugin mirror.
- [[maintenance wrappers|Tool-maintenance-wrappers]] - Grouped overview of renderer, validator, note, sync, and plugin-skill helpers.
