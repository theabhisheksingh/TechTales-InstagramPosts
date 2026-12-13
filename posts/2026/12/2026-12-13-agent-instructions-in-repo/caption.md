# 2026-12-13 — Publishing package

**Pillar:** AI in Engineering
**Headline:** Stop correcting the agent in chat. Correct it in the repo.
**Audience:** Engineering managers, tech leads, architects, senior engineers and TPMs rolling out AI coding agents across a team

## Caption

Stop correcting the agent in chat. Correct it in the repo.

You fixed it on Monday. On Tuesday, your teammate's agent made the same mistake.

That's not the model being careless. Each new session starts with an empty context window. Where tools do remember, that memory is usually per user or per machine, not per team. So ten engineers end up with ten differently-taught agents, and every lesson stays in someone's chat history.

The fix is to treat agent instructions like code: a file in the repo that the agent reads at the start of every session. AGENTS.md is an open format for exactly this, described as "a README for agents" and now stewarded by the Agentic AI Foundation under the Linux Foundation. Some tools use their own file (Claude Code uses CLAUDE.md and can also read AGENTS.md). A chat fix reaches one session, is never reviewed and disappears. A repo file reaches every session and every engineer, goes through a pull request, and is versioned in git.

The loop is simple. The agent repeats a mistake. A reviewer spots the pattern. One line goes into the file through a PR. Every future session loads it. Corrected it twice? Write it down.

What earns a line: commands the agent can't guess, non-obvious conventions, where things live, known traps. What doesn't: anything the linter already enforces, generic advice like "write clean code", secrets, and long essays. Keep it short and specific; longer files get diluted.

One caution: these files are context, not a guardrail. Instructions guide; permissions enforce. A hard rule belongs in hooks and access controls.

Your agents are only as consistent as what the team writes down.

What's the one correction you keep giving your AI agent? That's the first line of your team's file.

Follow @techtaleswithabhi for delivery, architecture and AI, without the hype.

#aiengineering #softwareengineering #engineeringleadership #developerproductivity #aiagents #codingagents #devops #tpm

## Alt text (per slide)

1. Dark slide headline: Stop correcting the agent in chat. Correct it in the repo. Subtitle: You fixed it on Monday. On Tuesday, your teammate's agent made the same mistake.
2. Why the mistake comes back: a correction in chat helps one person, once. Sessions start fresh: each new session begins with an empty context window. Memory is personal: where tools remember, it is usually per user or per machine, not per team. Ten engineers, ten agents, each taught differently by hand. The lesson stays in someone's chat history; the team never learns it.
3. Instructions as code: give the agent a README of its own. A table compares a chat fix with a repo file. Reach: one session versus every session and every engineer. Reviewed: never versus in a pull request. History: gone versus versioned in git. Owner: nobody versus the code owners. Note: AGENTS.md is an open format for this, now under the Linux Foundation; some tools use their own file, like CLAUDE.md.
4. Diagram titled Every repeated mistake becomes one line: a four-step loop. 01 Agent repeats a mistake, same fix second time. 02 Reviewer spots the pattern, in review not in chat. 03, highlighted in blue, one line in AGENTS.md, merged through a PR. 04 Every session loads it, every engineer's agent, which loops back to step 01. Footer: corrected it twice? Write it down.
5. Illustrative payments service example: short, specific, and earned. A sample AGENTS.md with sections Build and test (make test, unit, about 2 minutes; make test-int, needs Docker), Conventions (money is integer paise, never float; new endpoints go in /api/v2) and Never (edit anything under /generated; add a dependency without an ADR). Every line is here because someone corrected the agent twice.
6. What earns a line, and what doesn't. Put in: commands it can't guess, non-obvious conventions, where things live, known traps. Keep out: what the linter already enforces, "write clean code", secrets and credentials, long essays. Instructions guide, permissions enforce: the file is context, not a guardrail; a hard rule belongs in hooks and access controls.
7. Takeaways: treat agent instructions like code. Review it: changes go through a pull request. Prune it: a stale instruction misleads every session. Keep it short: specific lines get followed, long files get diluted. Your agents are only as consistent as what the team writes down.
8. Question: What's the one correction you keep giving your AI agent? That's the first line of your team's file. Plus save and follow prompts.

## Sources

- AGENTS.md official site: https://agents.md/ (open format for guiding coding agents, "a README for agents"; stewarded by the Agentic AI Foundation under the Linux Foundation; recommended contents such as build and test commands, code style and security considerations; nearest file in the directory tree takes precedence).
- Claude Code docs, "How Claude remembers your project": https://code.claude.com/docs/en/memory (each session begins with a fresh context window; project CLAUDE.md is shared with the team via source control; Claude Code can read AGENTS.md; auto memory is machine-local; CLAUDE.md is context, not enforced configuration, and hard blocks belong in hooks or permission settings; specific, concise instructions are followed more consistently, with a target of under 200 lines per file).
- The payments-service AGENTS.md on slide 5 is illustrative. The four-step correction loop and the "corrected it twice" rule of thumb are this post's framing. No statistics are cited.
