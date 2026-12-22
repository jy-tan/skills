---
name: pr
description: Draft a pull request description based on current changes. 
---
 
Perform a `git diff main` or similar to view the current changes.
 
Next, provide an excellent pull request title and description based on the changes.
 
Title:
 
- It should follow conventional commit style (no scopes unless explicitly requested).
- Allowed prefixes: `feat`, `fix`, `ci`, `test`, `refactor`, `perf`, `build`, `chore`, `docs`, `style`, `dev` (for developer tooling support).
 
Description:
 
- If showing component interaction, control flow, or data flow, use Mermaid diagram(s) in the summary section. Skip this if it does not apply.
- Discuss key design decisions and tradeoffs.
- It should be concise but sufficiently clear and informative.
- If there PR consists of multiple clusters of changes, group them into meaningful clusters and use separate subsections for each. They should be mutually exclusive and collectively exhaustive.
- If our conversation has nuances or important context for decisions made, include that in your description.
 
Format:
 
    ```markdown
    ### Summary
 
    { summary }
 
    ### Changes
 
    { subsections of changes, bullet points within each }
    ```
 
    You may wish to add more sections if necessary.
 
Output the markdown snippet only. I will copy it manually. Do not create a commit or push any changes.

