# Skills

Reusable agent skills for starting and growing new codebases. They are not tied to any project, language or framework.

| Skill | Use it to |
|-------|-----------|
| [architecture](skills/architecture/SKILL.md) | Decide which folder or layer code belongs in, and what may depend on what |
| [domain-driven-design](https://github.com/wondelai/skills/tree/5702729f134fbaeb290d59ef438f561826affcb1/domain-driven-design) | Model the business domain: language, bounded contexts, aggregates, events |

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

To get the latest versions for a project install, from its root:

```bash
claude plugin marketplace update jbuijgers && claude plugin update dev-stack@jbuijgers --scope project && claude plugin update domain-driven-design@jbuijgers --scope project
```

For a global install:

```bash
claude plugin marketplace update jbuijgers && claude plugin update dev-stack@jbuijgers && claude plugin update domain-driven-design@jbuijgers
```

If a project installed `dev-stack` before `domain-driven-design` became a plugin of its own, run `claude plugin install domain-driven-design@jbuijgers --scope project` once after updating.

For other agents, such as Codex or Cursor, copy the skills in:

```bash
npx skills add jbuijgers/skills && npx skills add wondelai/skills --skill domain-driven-design
```

## External skills

`domain-driven-design` is made by [wondelai](https://github.com/wondelai/skills) (MIT). It isn't copied here: installing `dev-stack` also installs it from their repo, pinned to one commit (version 1.6.0). To move to a newer version, review their changes and update `sha` in [marketplace.json](.claude-plugin/marketplace.json), and the link in the table above.
