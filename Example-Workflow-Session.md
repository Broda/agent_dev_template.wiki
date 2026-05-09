# Example Workflow Session

This page shows a small end-to-end harness session for a simple project idea: a local command-line reading tracker. The example is intentionally ordinary so the lifecycle mechanics are easy to see.

## Starting Point

The repository starts in brainstorming mode:

```sh
cat MODE.md
./scripts/lab status
```

Expected context:

- `MODE.md` says `Current mode: brainstorming`.
- `ideas/`, `sessions/`, `notes/`, and `exports/` are active root-level brainstorming folders.
- No implementation work starts yet; the goal is to capture intent clearly enough to finalize.

## 1. Capture The Idea

The user says:

> I want a tiny CLI that tracks books I am reading and shows what to read next.

The agent maps that to the lab capture flow:

```sh
./scripts/lab capture \
  --idea-id idea-reading-tracker \
  --title "Reading Tracker CLI"
```

Typical resulting files:

- `IDEA_CATALOG.md` gets a row for `idea-reading-tracker`.
- `ideas/_inbox.md` gets the first idea record.

The agent then activates the idea:

```sh
./scripts/lab activate --idea-id idea-reading-tracker
```

Typical result:

- The idea moves from `ideas/_inbox.md` to `ideas/_active.md`.
- The catalog status becomes `active`.

## 2. Add Session Detail

The user and agent discuss scope. The agent records durable session entries instead of relying on chat memory.

```sh
./scripts/lab path-note \
  --idea-id idea-reading-tracker \
  --title "MVP shape" \
  --summary "Add books, mark current chapter, list next unread book, and export a plain text summary."

./scripts/lab decide \
  --idea-id idea-reading-tracker \
  --chosen-option "Use Python with a JSON data file for the first version." \
  --rationale "The project is small, local-first, and should stay inspectable."

./scripts/lab risk \
  --idea-id idea-reading-tracker \
  --statement "The CLI can become overbuilt if tags, ratings, sync, and recommendations are added before the basic flow works."

./scripts/lab review \
  --idea-id idea-reading-tracker \
  --result conditional-pass \
  --summary "Ready to finalize if scope stays limited to the local CLI MVP."
```

Typical resulting files:

- `sessions/YYYY-MM-DD_idea-reading-tracker.md` contains path notes, decisions, risks, and review gates.
- `ideas/_active.md` links to the session.
- `IDEA_CATALOG.md` links to the session path.

## 3. Add A Research Note

The user asks whether the first version should use SQLite or JSON. The agent captures the decision context as a note:

```sh
./scripts/lab note \
  --topic "JSON versus SQLite for the reading tracker MVP" \
  --idea-id idea-reading-tracker \
  --summary "JSON keeps the first version portable and easy to inspect." \
  --fact "SQLite is a reasonable later option if querying or migrations become important." \
  --question "When does search/filter complexity justify moving away from JSON?" \
  --tags "storage,mvp,cli"
```

Typical resulting files:

- `notes/YYYY-MM-DD_note-0001-json-versus-sqlite-for-the-reading-tracker-mvp.md`
- `NOTES_CATALOG.md`

During brainstorming, notes stay at the root because they are active project-discovery material.

## 4. Check Finalization Readiness

Before switching modes, the agent checks what is missing:

```sh
./scripts/lab doctor --idea-id idea-reading-tracker
```

If the idea is ready, the agent can compile source sessions into canonical state:

```sh
./scripts/lab handoff --idea-id idea-reading-tracker --check
./scripts/lab handoff --idea-id idea-reading-tracker
```

Typical result:

- `state/project-init.json` is hydrated with project name, purpose, stack, commands, scope, risks, and artifact references.
- The handoff session is recorded under `sessions/`.

For this example, the final state might define:

- project type: CLI tool
- language: Python
- build command: `python3 -m py_compile src/*.py`
- run command: `python3 src/reading_tracker.py --help`
- test command: `python3 -m unittest discover -s tests -v`
- persistence: JSON file

## 5. Finalize Into Development Mode

The user says:

> Finalize this and start development.

The agent runs:

```sh
./scripts/finalize-project --idea-id idea-reading-tracker --write-export
```

Finalization does four important things:

- writes finalized canonical state to `state/project-init.json`
- renders development docs such as `README.md`, `docs/PROJECT_CONTEXT.md`, `docs/ROADMAP.md`, and `docs/ARCHITECTURE.md`
- switches `MODE.md` to `Current mode: development`
- moves brainstorming history into `.harness/history/`

After finalization, the history paths look like:

```text
.harness/history/IDEA_CATALOG.md
.harness/history/NOTES_CATALOG.md
.harness/history/ideas/
.harness/history/sessions/
.harness/history/notes/
.harness/history/exports/
```

The root is now cleaner for implementation:

```text
docs/
state/
scripts/
.harness/
README.md
CHANGELOG.md
MODE.md
```

## 6. Start Development Work

In development mode, the agent reads governance docs first:

```sh
cat MODE.md
sed -n '1,220p' docs/GOVERNANCE_INDEX.md
sed -n '1,220p' docs/PROJECT_CONTEXT.md
sed -n '1,220p' docs/ROADMAP.md
```

Then the agent implements the first small slice, for example:

- add `src/reading_tracker.py`
- add `tests/test_reading_tracker.py`
- support `add`, `progress`, and `next` commands
- store data in a local JSON file

After implementation, the agent runs the project commands from `state/project-init.json` and `docs/PROJECT_CONTEXT.md`:

```sh
python3 -m py_compile src/*.py
python3 src/reading_tracker.py --help
python3 -m unittest discover -s tests -v
./scripts/validate-governance
./scripts/validate-development
```

When the slice is complete, the agent records evidence in the roadmap:

```sh
./scripts/lab evidence \
  --task "Create the initial reading tracker CLI" \
  --command "python3 -m unittest discover -s tests -v" \
  --result "passed" \
  --note "Build, help smoke, unit tests, and governance validation passed."
```

Development notes still use the same command:

```sh
./scripts/lab note \
  --topic "CLI parsing follow-up" \
  --summary "Argparse is enough for the first version; no third-party CLI framework needed."
```

Because the repository is now in development mode, note files are written under `.harness/history/notes/` and indexed in `.harness/history/NOTES_CATALOG.md`.

## What This Demonstrates

- Brainstorming folders are intentionally visible while the idea is still being shaped.
- Handoff makes finalization state-driven instead of chat-driven.
- Finalization archives discovery history under `.harness/history/` so the root can focus on implementation.
- Development work starts from generated governance docs and records verification evidence as it goes.
