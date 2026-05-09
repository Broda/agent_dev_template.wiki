# sync-plugin-skills

`./scripts/sync-plugin-skills` copies repo-scoped skills into the packaged plugin mirror.

## When To Use It
Run this after editing `.agents/skills/*/SKILL.md` so `.harness/plugins/project-lifecycle-lab/skills/` stays aligned with the repo-local skill definitions.

## Syntax
```sh
./scripts/sync-plugin-skills
```

## Related
- [[maintenance wrappers|Tool-maintenance-wrappers]]
- [[validate-governance|Tool-validate-governance]]
