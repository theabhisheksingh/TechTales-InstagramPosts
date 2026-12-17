# 2026-12-17 — Publishing package

**Pillar:** Product & Startups
**Headline:** Don't automate a process you've never run by hand.
**Audience:** Founders, product managers, TPMs and engineering leads deciding what to build first in a new product or internal workflow

## Caption

Don't automate a process you've never run by hand.

Until someone has done the job, the workflow you're building is a guess. Code just makes the guess expensive.

It happens for understandable reasons. Building is the fun part, and doing it by hand feels like a step backwards. A spreadsheet and a person on a call don't demo well. So the design encodes steps nobody has actually performed yet. Then real users arrive, and the steps were wrong.

Paul Graham put it in Do Things That Don't Scale (2013): "you can sometimes get away with doing by hand things that you plan to automate later." Doing it yourself first shows you what to build, so you're not guessing. Stripe's founders took it literally: instead of sending a beta link, they'd say "Right then, give me your laptop" and set people up on the spot.

Think of it as a ladder. 01 by hand, you, per user. 02 a doc anyone can run, once the steps repeat. 03 a script for the stable steps, once they stop changing. 04 a self-serve product, once volume hurts. Move up only when the step below starts to hurt.

An illustrative example: a B2B team plans a self-serve import wizard, estimated at six weeks. Instead, the founder imports the first ten customers' spreadsheets by hand, on a call, and logs what broke and how long it took. By week three there's a pattern: most files fail on the same three things. Dates, duplicates, merged cells. They script a cleaner for those three and keep the odd files manual. The log became the spec. The six-week wizard became a one-week script.

Running the manual phase on purpose:
1. Log every run. Steps, time taken, what surprised you. That log is your spec.
2. Agree the exit trigger up front. "When this takes five hours a week, we script it."
3. Automate the most repeated step first, not the whole flow.
4. Keep a person on the edge cases. Automate the common path, route the odd ones out.
One exception: money, security and compliance get real controls from day one.

Manual isn't unprofessional; it's research that already serves a customer. Automate what's stable, not what's planned.

Build the machine after you've been the machine.

What did your team automate before anyone ran it by hand, and what did the first real users do differently?

Follow @techtaleswithabhi for delivery, architecture and AI, without the hype.

#productmanagement #startups #mvp #saas #founders #automation #productdevelopment #engineeringleadership #techlead

## Alt text (per slide)

1. Dark slide headline: Don't automate a process you've never run by hand. Subtitle: Until someone has done the job, the workflow you're building is a guess. Code just makes the guess expensive.
2. Why teams automate first: the code gets written before the job is understood. Instinct: building is the fun part, doing it by hand feels like a step backwards. Optics: a spreadsheet and a person on a call don't demo well. Guesswork: so the design encodes steps nobody has actually performed yet. Then real users arrive, and the steps were wrong.
3. Quote from Paul Graham, Do Things That Don't Scale, 2013: "You can sometimes get away with doing by hand things that you plan to automate later." Doing it yourself first shows you what to build, so you're not guessing. Stripe's founders took it literally: instead of sending a beta link, they'd say "Right then, give me your laptop" and set people up on the spot.
4. Diagram, the automation ladder: climb one step at a time. Four rising steps. 01 Hand, you per user, start here. 02 Doc anyone can run, when steps repeat. 03 Script for stable steps, when steps stop changing. 04 Product, self-serve, when volume hurts. Move up only when the step below starts to hurt.
5. Illustrative B2B onboarding example: the wizard they didn't build. The plan was a self-serve import wizard estimated at six weeks. Week 1: the founder imports the first ten customers' spreadsheets by hand, on a call. Week 2: every import goes in a log of what broke and how long it took. Week 3: a pattern, most files fail on the same three things: dates, duplicates, merged cells. Week 4: they script a cleaner for those three; odd files stay manual. The log became the spec. The six-week wizard became a one-week script.
6. Running the manual phase: manual, on purpose. 01 Log every run: steps, time taken, what surprised you; that log is your spec. 02 Agree the exit trigger up front: "When this takes five hours a week, we script it." 03 Automate the most repeated step first, not the whole flow. 04 Keep a person on the edge cases: automate the common path, route the odd ones out. One exception: money, security and compliance get real controls from day one.
7. Before your next build: be the machine first. Manual isn't unprofessional; it's research that already serves a customer. The cheapest spec is a log: write down what you did, not what you think users will do. Automate what's stable, not what's planned. Build the machine after you've been the machine.
8. Question: What did your team automate before anyone ran it by hand? And what did the first real users do differently? Plus save and follow prompts.

## Sources

- Paul Graham, "Do Things that Don't Scale" (July 2013), section "Manual": "you can sometimes get away with doing by hand things that you plan to automate later." The same essay describes the "Collison installation" at Stripe, where the founders would say "Right then, give me your laptop" and set users up on the spot. https://www.paulgraham.com/ds.htm
- Otherwise evergreen practice. The automation ladder on slide 4 is a framing, not a published model. The B2B import-wizard example on slide 5 (six-week estimate, ten customers, three failure types) and the five-hours-a-week exit trigger on slide 6 are illustrative, not data from a specific team.
