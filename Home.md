# agent_dev_template Wiki

`agent_dev_template` is a two-phase project harness for agent-assisted work:

- brainstorming mode captures ideas, decisions, risks, research notes, sessions, and readiness signals.
- finalization turns one chosen idea into canonical development state and generated governance docs.
- development mode keeps implementation work tied to roadmap evidence, ADRs, validation, and release hygiene.

The repository remains the source of truth. This wiki is the readable guide for how the harness is intended to feel in day-to-day use.

## Start Here

- [[Example Workflow Session]] - a concrete simple-project walkthrough from idea capture to development work.
- Repository: https://github.com/Broda/agent_dev_template
- Stable entrypoints: `./scripts/lab`, `./scripts/finalize-project`, `./scripts/validate-governance`

## Core Files

- `MODE.md` tells agents which lifecycle rules are active.
- `AGENTS.md` dispatches agents to the matching repo-scoped skill or legacy contract.
- `.harness/commands/intent_registry.json` is the machine-readable command surface.
- `.harness/runtime/python/template_cli/` contains the repo-local harness implementation.
- `ideas/`, `sessions/`, `notes/`, and `exports/` stay at the root during brainstorming.
- `.harness/history/` stores archived brainstorming history after finalization.

