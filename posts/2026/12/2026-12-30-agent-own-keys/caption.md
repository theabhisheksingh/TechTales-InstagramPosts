# 2026-12-30 — Publishing package

**Pillar:** AI in Delivery (Agent access)
**Headline:** Give the agent its own keys, not yours.
**Audience:** TPMs, engineering managers, tech leads, platform and DevOps engineers setting up coding or automation agents

## Caption

The agent needs repo access, so you paste your personal token. It works. That's the problem.

An agent can do whatever its credential allows, not just what you asked.
Your token can push to main, read every repo and never expire. The task was one failing test.
Give the agent its own identity instead, scoped on four edges:
who (its own name), what (only the actions the task needs), where (one repo), how long (expires with the task).
Then the logs show the agent, and you can revoke it without locking yourself out.

Your agent runs on which key: yours, a shared one, or its own?

Follow @techtaleswithabhi for delivery, architecture and AI, without the hype.

#aiagents #leastprivilege #devsecops #engineeringmanagement #technicalprojectmanager #platformengineering #mcp

## Alt text (per slide)

1. Dark slide with headline: "Give the agent its own keys. Not yours." Subtitle: The agent needs repo access, so you paste your personal token. It works. That's the problem.
2. Illustrative situation: the task is to fix one failing test, but the pasted token can also push to main, read every repo in the org, change settings and work until you revoke it. The task was small; the access wasn't.
3. Blast radius: an agent can do whatever its key allows, not what you asked. OWASP calls this excessive agency: too much functionality, too many permissions, too much autonomy.
4. Diagram, "Scope every key on four edges": Who — its own identity, not your login. What — only the actions this task needs. Where — one repo, one environment. How long — expires when the task ends.
5. Illustrative comparison of your token versus the agent's token: who — you versus test-fix-bot; what — admin versus code and pull requests; where — every repo versus one repo; how long — until revoked versus one hour. Note: GitHub App installation tokens work this way, with chosen repos, chosen permissions, and expiry after an hour.
6. Checklist before the run: If this key leaked tonight, could I live with it? Do the logs show the agent's name, not mine? Can I revoke it without breaking my own access?
7. Remember this: The agent's reach is its credential's reach. Scope it: who, what, where, how long. Your personal token is for you, nothing else.
8. Question: Your agent runs on which key: yours, a shared one, or its own? One word is enough. Plus save and follow prompts.

## Sources

- OWASP Top 10 for LLM Applications 2025, "LLM06:2025 Excessive Agency": root causes are excessive functionality, excessive permissions and excessive autonomy; mitigations include limiting the permissions extensions are granted to other systems "to the minimum necessary" and executing actions in the user's own security scope (basis for slide 3). https://genai.owasp.org/llmrisk/llm062025-excessive-agency/
- GitHub Docs, "Authenticating as a GitHub App installation": installation access tokens expire one hour after they are generated, and can be limited to specific repositories and narrower permissions via the `repositories`/`repository_ids` and `permissions` parameters (basis for the note on slide 5). https://docs.github.com/en/enterprise-cloud@latest/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation
- Model Context Protocol, "Security Best Practices": token passthrough is forbidden and MCP servers "MUST NOT accept any tokens that were not explicitly issued for the MCP server"; recommends a progressive, least-privilege scope model and warns that broad scopes expand blast radius and mask audit trails (background for slides 4 and 6). https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices
- The failing-test scenario on slide 2, the token comparison on slide 5 (including the name "test-fix-bot") and the checklist on slide 6 are illustrative, not a real project.
