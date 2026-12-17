# Step 00: Readiness Check — NOTES

## Tool Versions

| Tool | Version |
|------|---------|
| Node.js | v25.2.1 |
| npm | 11.6.2 |
| Git | 2.43.0.windows.1 |
| Wrangler | 4.17.1 |

## Seven Checks

| Check | Passed? | What I Read |
|-------|---------|-------------|
| 1. Git and GitHub | ✅ Yes | Forked panaversity/learn-mcp, cloned to local machine via GitHub Desktop, verified remotes: origin → RabiaFS18/learn-mcp, upstream → panaversity/learn-mcp |
| 2. The terminal | ✅ Yes | Ran node, npm, git --version in PowerShell; set $env:STOCKROOM_ENV = "dev" and read it back with echo; understood that a new terminal window loses the variable because it was not persisted |
| 3. Reading TypeScript | ✅ Yes | Read checkStock function; (1) quantity 2.5 fails .int() validation → { ok: false, message: "sku and a positive whole quantity are required" }; (2) await pauses execution until fetch resolves its promise; (3) 404 makes res.ok false → { ok: false, message: "Stock service answered 404" } |
| 4. HTTP, JSON and APIs | ✅ Yes | Called GitHub API with Invoke-RestMethod; status 200, Content-Type application/json; charset=utf-8, default_branch "main"; a missing repo would return 404 |
| 5. SQL basics | ✅ Yes | WHERE o.total > 100 removes order 12 (total 50) before grouping, leaving Lahore Traders with no rows; Karachi Foods orders 300 + 200 = 500; result is one row: Karachi Foods \| 500 |
| 6. Keeping secrets safe | ✅ Yes | .gitignore lines 12-14 exclude .dev.vars and .dev.vars.* but keep .dev.vars.example; NEON_URL is read locally from .dev.vars, in production from `cf workers secrets update NEON_URL`; if a real key is pushed, rotate it first (revoke old key, generate new one) — deleting the commit is not enough on a public repo |
| 7. Working with Claude in a Claude project | ✅ Yes | Used Kiro IDE (free plan workaround) with learn-mcp folder open; instructed agent never to commit or push; reviewed and approved every command before execution |

## Reflection

**What I learned:** How to verify a full development environment from scratch — checking tool versions, environment variables, git remotes, and secret handling all from the terminal. I also learned to read TypeScript functions and predict their output without running them.

**What was hard and how I got past it:** Wrangler was not installed initially and the `npx wrangler` command timed out waiting for confirmation. I fixed it by running `npm install -g wrangler` to install it globally. Also, `curl` on Windows PowerShell runs a different command, so I used `Invoke-RestMethod` instead for the HTTP check.

**What I will learn next on my own:** How Cloudflare Workers are structured and deployed, and how the MCP protocol works at the HTTP level — both needed for Step 01.
