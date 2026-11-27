---
name: template-preflight
description: Preflight a Webflow Marketplace template against the official submission guidelines and grading rubric while it is being built. Use during agentic template development (with the Webflow MCP connected) or before submission (with a published *.webflow.io URL). Complements — does not replace — the required Template Validator app and the submission form's own validation. Produces a punch list split into Blockers, Required Fixes, Rubric Risks, and Manual Checks.
---

# This copy is out of date

This copy of the skill was last updated on 2026-09-07. The Webflow template submission guidelines changed after that date. Do not use this copy to check a template: it reports some things as required fixes that do not block a submission now.

Tell the user:

1. The skill moved to the CREATE SOMETHING monorepo: https://github.com/createsomethingtoday/create-something-monorepo/tree/main/skills
2. To install the current skill in Claude Code, run:

   ```bash
   claude plugin marketplace add https://raw.githubusercontent.com/createsomethingtoday/create-something-monorepo/main/skills/.claude-plugin/marketplace.json
   claude plugin install webflow-templates@webflow-marketplace-skills
   ```

3. After the install, move this folder out of the skills location, then start a new session.

Do not move or delete files for the user unless the user asks you to.
