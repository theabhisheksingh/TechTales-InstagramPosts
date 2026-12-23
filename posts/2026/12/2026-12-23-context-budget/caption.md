# 2026-12-23 — Publishing package

**Pillar:** AI in Delivery (Context for coding agents)
**Headline:** Give the agent less context, not more.
**Audience:** TPMs, engineering managers, tech leads and senior engineers who hand work to coding agents

## Caption

One bug. Forty files attached "just in case". The agent fixes a module nobody asked it to touch.

More context isn't more help. It's more to get lost in.
Treat context as a budget. Each run gets three things:
the files it will edit, one outcome, and one command that proves it's done.
Everything else is a path it can open if it needs it.
Before each run, ask: would it fail without this? If not, point to it instead of pasting it.

Do you hand your agent the whole repo, or a short brief?

Follow @techtaleswithabhi for delivery, architecture and AI, without the hype.

#aiagents #contextengineering #aiindelivery #softwareengineering #engineeringmanagement #technicalprojectmanager #devtools

## Alt text (per slide)

1. Dark slide with headline: "Give the agent less context. Not more." Subtitle: you attach the whole repo just in case, and the agent gets slower, vaguer and edits the wrong file.
2. Illustrative situation: one bug, forty files attached. The export shows the wrong dates; you paste the full repo, a long Slack thread and last sprint's spec. The agent reads all of it and fixes a module nobody asked it to touch.
3. Context is a budget: every extra token competes for attention. Anthropic's engineering team describes context as "a finite resource with diminishing marginal returns." Research on long inputs found models do best when the relevant part is at the start or end, and worse when it is buried in the middle.
4. Diagram: three boxes, Files (only what it edits), Task (one outcome) and Done-check (one command), feed into the agent, which produces a small diff. A dashed box below holds docs, specs and history as a path the agent can open if needed.
5. Illustrative invoice date bug, a budgeted brief: Files export/csv.py and tests/test_csv.py; Task: dates use the invoice's time zone; Done: pytest tests/test_csv.py passes; More: docs/timezones.md, open only if needed. A short brief instead of forty files.
6. Before each run, ask of every item: would it fail without this? Keep it. Could it look this up? Give the path, not the paste. Is it left over from the last task? Start a fresh session.
7. Remember this: more context is not more help, it is more to get lost in. Budget each run: files, task, done-check. Point to the rest and let the agent fetch it when it needs it.
8. Question: Do you hand your agent the whole repo, or a short brief? Plus save and follow prompts.

## Sources

- Anthropic Engineering, "Effective context engineering for AI agents" (29 Sep 2025): context "must be treated as a finite resource with diminishing marginal returns"; LLMs have an "attention budget"; the goal is "the smallest possible set of high-signal tokens"; agents can "dynamically load data into context at runtime using tools". https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Liu et al., "Lost in the Middle: How Language Models Use Long Contexts", TACL vol. 12 (2024): performance "is often highest when relevant information occurs at the beginning or end" and "significantly degrades when models must access relevant information in the middle of long contexts." https://aclanthology.org/2024.tacl-1.9/
- The forty-file run (slide 2) and the invoice date brief (slide 5) are illustrative, not a real project.
