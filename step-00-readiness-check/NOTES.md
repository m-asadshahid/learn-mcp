# Step 00 notes: Are You Ready? Readiness Check

I'm using **OpenCode** for this bootcamp.

## Tool versions

- Node.js: v26.8.2
- npm: 11.19.1
- git: 2.55.0.windows.5
- npx cf: 1.2.0

## Readiness checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | Yes | Read the diff in GitHub Desktop (red and green lines): the first check was blank before, and now shows Passed = Yes. Committed and pushed to my fork. |
| 2. The terminal | Yes | Ran `node`, `npm`, `git` and `npx cf` version checks. Set `$env:STOCKROOM_ENV = "dev"` in PowerShell; `echo $env:STOCKROOM_ENV` printed `dev`. In a new tab it printed nothing because the variable was stored in the first tab's session, not the new one. |
| 3. Reading TypeScript | No | Skipped for now |
| 4. HTTP, JSON and APIs | No | Skipped for now |
| 5. SQL basics | No | Skipped for now |
| 6. Keeping secrets safe | No | Skipped for now |
| 7. Working with Claude in a Claude project | Yes | Using OpenCode |

## Reflection

- What I learned: I learned how to read a diff, commit and push my work in GitHub Desktop, and how environment variables work in PowerShell (`$env:STOCKROOM_ENV = "dev"` stores a value only in that session, and `echo` prints it back).
- What was hard, and how I got past it: The environment variable command failed in Command Prompt with a filename syntax error; I learned I was in cmd instead of PowerShell and switched to PowerShell. TypeScript was new to me since I only know basic Python, so I paused the check to read the Agent Factory chapters before retaking it.
- What I will learn next on my own: Read the chapters for the skipped checks (TypeScript, HTTP/JSON, SQL basics and keeping secrets safe), retake them, and then start Step 01 to build my first remote MCP server on Cloudflare.
