# render-development-docs

`./scripts/render-development-docs` renders development-mode documentation from template files and project state.

## When To Use It
Run this after finalization state changes or template changes that affect generated development docs.

## Syntax
```sh
./scripts/render-development-docs
```

## Inputs
- `state/project-init.json`
- `.harness/development/templates/docs/`

## Outputs
Generated development docs such as roadmap, architecture, README, changelog, governance index, and related policy files.

## Related
- [[finalize-project|Tool-finalize-project]]
- [[validate-development|Tool-validate-development]]
