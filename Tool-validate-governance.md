# validate-governance

`./scripts/validate-governance` is the direct validation wrapper for the current harness mode.

## When To Use It
Use this before committing template changes, after finalization, or whenever generated docs and harness invariants may have drifted.

## Syntax
```sh
./scripts/validate-governance
```

## What It Checks
- Current mode and required lifecycle files.
- Intent registry, wrapper launchers, and command contracts.
- Harness manifest and overwrite policy.
- Plugin skill mirrors and repo-scoped skill consistency.
- Template Python module size and boundary rules.
- Generated docs and placeholder hygiene where applicable.

## Related
- [[/lab audit|Command-audit]]
- [[project-harness|Tool-project-harness]]
- [[maintenance wrappers|Tool-maintenance-wrappers]]
