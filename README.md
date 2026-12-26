# Skills

Reusable agent skills for starting and growing new codebases. They are not tied to any project, language or framework.

| Skill | Use it to |
|-------|-----------|
| [architecture](skills/architecture/SKILL.md) | Decide which folder or layer code belongs in, and what may depend on what |
| [domain-driven-design](skills/domain-driven-design/SKILL.md) | Model the business domain: language, bounded contexts, aggregates, events |

## Install

From the root of the codebase that should use them:

```bash
npx skills add jbuijgers/skills
```

Add `--skill architecture` to install only one.

## Credits

`domain-driven-design` is adapted from [wondelai/skills](https://github.com/wondelai/skills) (version 1.4.0), under its [MIT license](skills/domain-driven-design/LICENSE).
