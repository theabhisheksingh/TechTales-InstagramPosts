# 2026-12-28 — Publishing package

**Pillar:** Delivery Leadership (Postmortems)
**Headline:** Blameless doesn't mean causeless.
**Audience:** TPMs, engineering managers, tech leads and senior engineers who run or attend incident reviews

## Caption

Root cause: "human error." Action item: "Be more careful."

Nobody was blamed. Nothing changed. It will happen again.
Blameless is where a postmortem starts, not where it ends.
Swap "who made the mistake?" for "what made it reasonable at the time?"
The answers are conditions: tools, defaults, runbooks, signals.
Write action items against those. You can't fix people. You can fix systems.

What's the most common action item in your postmortems? A few words is enough.

Follow @techtaleswithabhi for delivery, architecture and AI, without the hype.

#postmortem #incidentmanagement #engineeringmanagement #technicalprojectmanager #sre #blamelessculture #softwaredelivery

## Alt text (per slide)

1. Dark slide with headline: "Blameless doesn't mean causeless." Subtitle: "Nobody is to blame" is where the postmortem starts, not where it ends.
2. Illustrative postmortem: root cause "human error", action item "be more careful". Nobody was blamed, nothing changed, and it will happen again.
3. Change the question. Not "Who made the mistake?" Ask "What made the mistake reasonable at the time?"
4. Illustrative diagram, "Dig past the person": what happened (ran the cleanup on production) leads, via "why did it make sense?", to conditions (both terminals looked the same, the script never asked to confirm, the runbook step was out of date), which lead to actions on the system (production banner, confirm step, fixed runbook).
5. Illustrative rewrites of action items from people to systems: "be more careful" becomes "confirm before prod deletes"; "double-check the config" becomes "validate config in the pipeline"; "retrain the engineer" becomes "fix the runbook and link it from the alert".
6. Three questions to ask in the room: What did you see, and what did you expect? Who else could have made the same call? Does any action item ask a person to try harder?
7. Remember this: "Human error" is a starting point, not a cause. Ask why the action made sense at the time. You can't fix people; you can fix systems.
8. Question: What's the most common action item in your postmortems? A few words is enough. Plus save and follow prompts.

## Sources

- Google, *Site Reliability Engineering*, Chapter 15 "Postmortem Culture: Learning from Failure" (John Lunney and Sue Lueder): a blameless postmortem focuses on identifying contributing causes without indicting any individual or team, assumes everyone involved had good intentions, and states "You can't 'fix' people, but you can fix systems and processes" (basis for slide 7). https://sre.google/sre-book/postmortem-culture/
- John Allspaw, "Blameless PostMortems and a Just Culture", Etsy Code as Craft, 22 May 2012: "The action made sense to the person at the time they took it"; engineers describe actions, effects observed, expectations, assumptions and their understanding of the timeline (basis for slides 3 and 6); engineers are not "off the hook" with a blameless process. https://www.etsy.com/codeascraft/blameless-postmortems
- The postmortem on slide 2, the incident in the slide 4 diagram and the action-item rewrites on slide 5 are illustrative, not a real project.
