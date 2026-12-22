---
name: assess-pr-review
description: Assess the comments in the latest PR review round
---

Given a pull request, fetch the comments of its latest review round. You may use the GitHub MCP connector (if configured) or `gh` CLI to fetch the PR.

For each finding, assess whether it is valid and worth fixing. If it's worth fixing, suggest the correct, elegant, and long-term fix.

Do not make any code changes just yet. The user will review your suggestions before deciding whether to go ahead with implementing local code changes.

