# 2026-12-25 — Publishing package

**Pillar:** Delivery Leadership (Definition of done)
**Headline:** Done includes the boring parts.
**Audience:** TPMs, engineering managers, tech leads and senior engineers who decide when work counts as finished

## Caption

Friday: "It's done." Monday: "Who owns this?"

The code was finished. The work wasn't.
"It works" means merged, tested, demoed.
"It can be run" means someone gets alerted, knows what to do, and can undo it.
Write four lines into your definition of done: monitoring, runbook, docs, rollback.
Size them into the estimate. Ask to see them in review. If they're missing, it isn't done.

Which of the four does your team skip most? One word is enough.

Follow @techtaleswithabhi for delivery, architecture and AI, without the hype.

#definitionofdone #engineeringmanagement #technicalprojectmanager #agile #sre #softwaredelivery #devops

## Alt text (per slide)

1. Dark slide with headline: "Done includes the boring parts." Subtitle: the feature shipped, then something broke, and nobody knew how to undo it.
2. Illustrative situation: Friday, "It's done." Monday, "Who owns this?" Error rates climb, no alert fired, there is no runbook, and nobody is sure the change can be rolled back. The code was finished; the work wasn't.
3. Two kinds of done. "It works": merged, tested, demoed. "It can be run": watched, explained, reversible. Only the second one is safe to hand to the people on call.
4. Diagram: Merged leads into a group of four gates (Monitoring: an alert someone sees; Runbook: what to do when it fires; Docs: what changed, for whom; Rollback: tried, not assumed), which lead to Done.
5. Illustrative definition of done, four checkbox lines added to every story: dashboard and alert routed to the on-call channel; runbook (symptom, check, fix) linked from the alert; release note and support doc updated; rollback or flag-off tested in staging.
6. Make it stick: 1. Estimate it; the boring parts are part of the size, not extra. 2. Ask in review: "Show me the alert and the rollback." 3. Don't half-close; if it's not met, it isn't done and shouldn't be reported as done.
7. Remember this: "It works" is not "it can be run". Write the boring parts into done: monitoring, runbook, docs, rollback. Size them in and check them in review.
8. Question: Which of the four does your team skip most? Monitoring, runbook, docs or rollback, one word in the comments. Plus save and follow prompts.

## Sources

- The 2020 Scrum Guide, "Commitment: Definition of Done": the Definition of Done is a formal description of the state of the Increment when it meets the quality measures required for the product; "The moment a Product Backlog item meets the Definition of Done, an Increment is born"; an item that does not meet it cannot be released or presented at the Sprint Review and returns to the Product Backlog (basis for slide 6, point 3). https://www.scrumguides.org/scrum-guide.html
- Google, *Site Reliability Engineering*, Appendix E "Launch Coordination Checklist": includes monitoring and alerting ("Monitoring internal state, monitoring end-to-end behavior, managing alerts"), "Standard operating procedures for this service", and "Release process, repeatable builds, canaries under live traffic, staged rollouts" as launch items (background for the four gates). https://sre.google/sre-book/launch-checklist/
- The Friday/Monday situation (slide 2) and the four-line definition of done (slide 5) are illustrative, not a real project.
