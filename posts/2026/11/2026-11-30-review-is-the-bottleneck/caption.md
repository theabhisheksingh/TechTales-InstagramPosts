# 2026-11-30 — Publishing package

**Pillar:** AI in Engineering
**Headline:** AI made writing code cheap. Reviewing it didn't get cheaper.
**Audience:** Engineering managers, TPMs, tech leads, senior engineers and founders rolling out AI coding agents

## Caption

AI made writing code cheap. Reviewing it didn't get cheaper.

If output goes up and review capacity stays flat, you haven't sped up delivery. You've moved the queue.

With coding agents, more code arrives and the same people read it. Pull requests get bigger and more frequent. The author understands less of their own diff, because they didn't type most of it. So the reviewer is often the first person to read every line, and they still have their own work to do.

This is the theory of constraints: a system moves at the speed of its slowest step. Speeding up any other step doesn't ship more; it only grows the pile in front of the slow one. For most teams adopting AI, the slow step is no longer writing code. It is understanding and approving it.

So make each review cheaper. The author owns the diff: if you can't explain a line, it isn't ready for review. Keep PRs small enough to read in one sitting. Review the tests first and let CI check the rest. Tier review by risk: auth, payments and migrations get two humans, docs and config get one. And limit work in progress: finish reviewing before you start more agent tasks.

Then change what you track. Stop celebrating lines written, PRs opened and tasks "done" by agents. Start watching time to first review, PRs waiting, and reverts and rework.

Where is the queue on your team right now: writing, review, or release? And did adopting AI move it?

Follow @techtaleswithabhi for delivery, architecture and AI, without the hype.

#aiinengineering #codereview #engineeringmanagement #softwaredelivery #theoryofconstraints #developerproductivity #tpm #engineeringleadership

## Alt text (per slide)

1. Dark slide headline: AI made writing code cheap. Reviewing it didn't get cheaper. Subtitle: if output goes up and review capacity stays flat, you haven't sped up delivery, you've moved the queue.
2. What changes with coding agents: more code arrives, the same people read it. Pull requests get bigger and more frequent. The author understands less of their own diff because they didn't type most of it. So the reviewer is often the first person to read every line, and they still have their own work to do.
3. Theory of constraints: a system moves at the speed of its slowest step. Speeding up any other step doesn't ship more, it only grows the pile in front of the slow one. For most teams adopting AI, the slow step is no longer writing code; it is understanding and approving it.
4. Diagram titled Speed up the wrong step, and the queue just moves. Before: write by a person, review by a person, ship by pipeline, with a short queue of two items before review. With coding agents: write by agent, faster, highlighted in blue; review still by a person; ship by pipeline; a long queue of twelve items waits for the same reviewers. Footer: the team ships at the speed of its slowest step.
5. Illustrative example, a team adopts coding agents: busier than ever, shipping about the same. Month 1: PRs opened per week jumps and everyone feels faster. Month 2: PRs wait days for review and seniors spend afternoons reading diffs. Month 3: reviews turn into skims and a bug ships that two people approved. Writing got faster; delivery didn't, and quality got worse.
6. Make each review cheaper, five steps. 01 The author owns the diff: if you can't explain a line, it isn't ready for review. 02 Keep PRs small: split agent output into changes a person can read in one sitting. 03 Review tests first: check they describe the intent, let CI check the rest. 04 Tier by risk: auth, payments and migrations get two humans, docs and config get one. 05 Limit work in progress: finish reviewing before you start more agent tasks.
7. Measure the queue, not the output: change what you track. Stop celebrating lines written, PRs opened, tasks done by agents. Start watching time to first review, PRs waiting, reverts and rework. If review is the constraint, protect it; everything else can wait for it.
8. Question: Where is the queue on your team right now? Writing, review, or release, and did adopting AI move it? Plus save and follow prompts.

## Sources

- Evergreen engineering-delivery practice; no statistics are cited.
- "A system moves at the speed of its slowest step" summarises the theory of constraints introduced by Eliyahu M. Goldratt in *The Goal* (1984): https://www.tocinstitute.org/theory-of-constraints.html
- The three-month team timeline on slide 5 and the before/after queue sizes in the slide 4 diagram are illustrative, not measured data from a real team.
