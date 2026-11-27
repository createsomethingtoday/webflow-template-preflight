# Webflow Template Preflight (moved)

This repository is archived. The skill is now maintained in the CREATE SOMETHING monorepo, with a sample task, an answer key and a measured result:

https://github.com/createsomethingtoday/create-something-monorepo/tree/main/skills

## Install the current skill (Claude Code)

```bash
claude plugin marketplace add https://raw.githubusercontent.com/createsomethingtoday/create-something-monorepo/main/skills/.claude-plugin/marketplace.json
claude plugin install webflow-templates@webflow-marketplace-skills
```

If you cloned this repository into `~/.claude/skills/template-preflight`, move that folder out of `~/.claude/skills` after you install the plugin. If you keep the two copies, the agent can use the old rules.

For other agents, copy the `template-preflight` folder from the link above into the skills location of your agent.

## Why it moved

The copy in this repository was last updated on 2026-09-07. The Webflow template submission guidelines changed after that date. In a test on 2026-11-26, this copy reported three things as required fixes that do not block a submission now: a sitemap, the meta description length, and noindex on the Style Guide page. The results are in [evals/results/2026-11-26.md](https://github.com/createsomethingtoday/create-something-monorepo/blob/main/skills/evals/results/2026-11-26.md).

The files in this repository stay as they were, for reference. `SKILL.md` now tells the agent that this copy is out of date.

This is an independent CREATE SOMETHING tool. It is not an official Webflow validator.
