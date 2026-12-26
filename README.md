# Skills

Reusable agent skills for starting and growing new codebases. They are not tied to any project, language or framework.

| Skill | Use it to |
|-------|-----------|
| [architecture](skills/architecture/SKILL.md) | Decide which folder or layer code belongs in, and what may depend on what |
| [coding-style](skills/coding-style/SKILL.md) | Write classes that take and return functional types such as Result, Task and Maybe |
| [domain-driven-design](https://github.com/wondelai/skills/tree/5702729f134fbaeb290d59ef438f561826affcb1/domain-driven-design) | Model the business domain: language, bounded contexts, aggregates, events |
| [clean-architecture](https://github.com/wondelai/skills/tree/5702729f134fbaeb290d59ef438f561826affcb1/clean-architecture) | Keep business rules independent of frameworks, databases and delivery |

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
claude plugin marketplace update jbuijgers && claude plugin update dev-stack@jbuijgers --scope project && claude plugin update domain-driven-design@jbuijgers --scope project && claude plugin update clean-architecture@jbuijgers --scope project
```

For a global install:

```bash
claude plugin marketplace update jbuijgers && claude plugin update dev-stack@jbuijgers && claude plugin update domain-driven-design@jbuijgers && claude plugin update clean-architecture@jbuijgers
```

Updating a project install doesn't add skills that became part of `dev-stack` later. If one is missing, first update the marketplace and `dev-stack`, then install it once, for example:

```bash
claude plugin install clean-architecture@jbuijgers --scope project
```

For other agents, such as Codex or Cursor, copy the skills in:

```bash
npx skills add jbuijgers/skills && npx skills add wondelai/skills --skill domain-driven-design clean-architecture
```

## External skills

`domain-driven-design` and `clean-architecture` are made by [wondelai](https://github.com/wondelai/skills) (MIT). They aren't copied here: installing `dev-stack` also installs them from their repo, pinned to one commit (version 1.6.0 of both). To move to a newer version, review their changes and update `sha` in [marketplace.json](.claude-plugin/marketplace.json), and the links in the table above.
