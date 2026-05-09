# render-intent-docs

`./scripts/render-intent-docs` regenerates the human-readable command docs from the intent registry.

## When To Use It
Run this after editing `.harness/commands/intent_registry.json` so generated command references stay aligned with the machine-readable command surface.

## Syntax
```sh
./scripts/render-intent-docs
```

## Outputs
- `.harness/commands/COMMANDS.md`
- `.harness/commands/CONVERSATIONAL_MODE.md`

## Related
- [[Command Reference|Command-Reference]]
- [[validate-governance|Tool-validate-governance]]
