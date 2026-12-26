# Skills

Reusable agent skills for starting and growing new codebases. They are not tied to any project, language or framework.

| Skill | Use it to |
|-------|-----------|
| [architecture](skills/architecture/SKILL.md) | Decide which folder or layer code belongs in, and what may depend on what |
| [domain-driven-design](skills/domain-driven-design/SKILL.md) | Model the business domain: language, bounded contexts, aggregates, events |

## Install

This repo is a Claude Code plugin called `dev-stack`. Run one of these in a terminal, then start a new Claude Code session.

For the current project only, from its root:

```bash
claude plugin marketplace add jbuijgers/skills --scope project && claude plugin install dev-stack@jbuijgers --scope project
```

This writes to `.claude/settings.json`. Commit that file to share the plugin with everyone who works on the project.

Globally, for all your projects:

```bash
claude plugin marketplace add jbuijgers/skills && claude plugin install dev-stack@jbuijgers
```

To get the latest version, add `--scope project` to the second command if you installed it for one project:

```bash
claude plugin marketplace update jbuijgers && claude plugin update dev-stack@jbuijgers
```

For other agents, such as Codex or Cursor, copy the skills in with `npx skills add jbuijgers/skills`.

## Credits

`domain-driven-design` is adapted from [wondelai/skills](https://github.com/wondelai/skills) (version 1.4.0), under its [MIT license](skills/domain-driven-design/LICENSE).
