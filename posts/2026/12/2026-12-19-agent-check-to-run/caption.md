# 2026-12-19 — Publishing package

**Pillar:** AI in Engineering
**Headline:** Your agent says it's done. Make it prove it.
**Audience:** Senior engineers, tech leads, engineering managers and TPMs delegating real work to coding agents

## Caption

Your agent says it's done. Make it prove it.

A coding agent stops when the work looks done. Unless you give it something to run, that's the only signal it has.

You delegate a fix. The agent edits three files and replies: "Fixed. All tests pass." Did it run them? Which ones? Against which change? The message doesn't say. Without a check to run, you become the test suite, and every mistake waits until you happen to notice it.

A check is anything that comes back pass or fail: a test that reproduces the bug, a build's exit code, linter and type checker output, a script that diffs output against a fixture, a screenshot next to the mockup. If the agent can run it and read the result, it can close the loop itself: change, check, read the failure, fix, check again. It fails on its own time, not yours, and you only see work that already passes, with the evidence attached.

An illustrative example. Prompt A: "Fix the wrong dates in the invoice export." The agent adjusts the date format and replies "Fixed." Invoices raised just after midnight IST still show yesterday's date. Prompt B: "Write a test: an invoice raised at 00:30 IST on 1 March exports as 01-03. Confirm it fails, fix until it passes, run the full suite, show me the output." The test fails first, the agent finds the UTC conversion, fixes it, and the suite goes green. You review a diff and a log.

Match the check to the task:
- Bug fix: a failing test that reproduces it, first
- Refactor: the existing suite and type check, unchanged
- UI change: a screenshot beside the mockup
- Data migration: row counts and checksums on both sides
- Infra change: the plan or dry-run output
If you can't name the check, the task isn't ready to delegate.

Ask for evidence, not claims: the command it ran and the output it got. Write the check before the change. Keep the test, type and lint commands in the repo, where the agent reads.

Delegate the work. Keep the definition of done.

What check does your agent have to pass before it says "done"?

Follow @techtaleswithabhi for delivery, architecture and AI, without the hype.

#aiengineering #codingagents #softwareengineering #engineeringleadership #testing #devops #techlead #engineeringmanagement

## Alt text (per slide)

1. Dark slide headline: Your agent says it's done. Make it prove it. Subtitle: A coding agent stops when the work looks done. Unless you give it something to run, that's the only signal it has.
2. What "done" means to an agent: looks done is not the same as done. You delegate a fix; the agent edits three files and replies "Fixed. All tests pass." Did it run them? Which ones? Against which change? The message doesn't say. Without a check to run, you become the test suite, and every mistake waits until you happen to notice it.
3. A check, defined: anything that comes back pass or fail. If the agent can run it and read the result, it can close the loop itself: change, check, read the failure, fix, check again. Examples: test, a test that reproduces the bug; build, the build's exit code; lint and types, linter and type checker output; diff, a script comparing output to a fixture; screenshot, the rendered page next to the mockup.
4. Diagram of the verification loop: the agent fails on its own time, not yours. Edit the code, run check (pass or fail), decision Pass? If no, the agent reads the failure, fixes and runs again, looping back to edit. If yes, it produces evidence (command and output), and only then you review, with proof in hand. Not one lap of the loop needs you. Your attention moves from catching mistakes to judging work that already passes.
5. Illustrative example, invoice date bug: same bug, two prompts. Prompt A: "Fix the wrong dates in the invoice export." The agent adjusts the date format and replies "Fixed"; invoices raised just after midnight IST still show yesterday's date. Prompt B: "Write a test: an invoice raised at 00:30 IST on 1 March exports as 01-03. Confirm it fails, fix until it passes, run the full suite, show me the output." The test fails first, the agent finds the UTC conversion, fixes it, the suite goes green. You review a diff and a log.
6. Table, match the check to the task, decide the check before you delegate. Bug fix: a failing test that reproduces it, first. Refactor: existing suite and type check, unchanged. UI change: a screenshot beside the mockup. Data migration: row counts and checksums, both sides. Infra change: the plan or dry-run output. If you can't name the check, the task isn't ready to delegate.
7. Before you hand work to an agent: no check, no "done". Ask for evidence, not claims: the command it ran and the output it got. Write the check before the change: a test that fails first proves it tests the bug. Keep the commands in the repo: how to run tests, types and lint, written where the agent reads. Delegate the work. Keep the definition of done.
8. Question: What check does your agent have to pass before it says "done"? Tests, screenshots, something custom? Plus save and follow prompts.

## Sources

- Anthropic, "Best practices for Claude Code", section "Give Claude a check to run": "Claude stops when the work looks done. If it has nothing to run that tells it whether the work actually is done, 'looks done' is all it has to go on. In practice that makes you the test suite." It lists checks such as a test file, a build's exit code, a linter, a script that diffs output against a fixture and a browser screenshot next to the mockup, and advises asking for evidence ("the command it ran and its output"). https://code.claude.com/docs/en/best-practices
- The principle applies to any coding agent; slides use vendor-neutral wording.
- The invoice date bug on slide 5 is illustrative, not from a specific codebase. The task-to-check table on slide 6 is practical guidance, not data.
