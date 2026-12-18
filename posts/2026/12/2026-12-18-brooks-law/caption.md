# 2026-12-18 — Publishing package

**Pillar:** Project Management
**Headline:** Your project is late. Adding people will make it later.
**Audience:** TPMs, delivery managers, engineering managers and founders deciding how to recover a slipping software project

## Caption

Your project is late. Adding people will make it later.

Extra engineers feel like the obvious fix. For work that's already behind, they usually cost more time than they add.

It happens in the week-eight conversation. The plan slips and someone offers headcount. It sounds like math: the work is 40 person-weeks, we have 4 weeks left, so we need 10 people. That math only holds if people and months are interchangeable. On a software project, they rarely are. New people don't arrive productive. They arrive needing your best people's time.

Fred Brooks named it in The Mythical Man-Month (1975): "Adding manpower to a late software project makes it later." He introduced it as "oversimplifying outrageously", but the mechanism is real. Ramp-up: newcomers need context, and seniors stop to give it. Coordination: every extra person adds conversations, handoffs and merges. Divisibility: some work can't be split. One baby, nine months, any team size.

The coordination cost is arithmetic. Communication paths grow as n(n−1)/2. Three people: 3 paths. Five: 10. Nine: 36. Grow a team from 5 to 9 and you've nearly doubled the people, but more than tripled the paths to keep in sync.

An illustrative example: a release is three weeks behind. Option A adds four engineers. Two seniors spend the next fortnight onboarding, there are more branches, more merge conflicts and more review, and output drops before it rises. Option B changes the plan: re-estimate the remaining work honestly, agree a smaller release with stakeholders, clear interruptions off the core five, and give one specialist a separable piece. A looks decisive. B is what actually protects the date.

When you're late, in this order:
1. Check the estimate. Is the team slow, or was the plan optimistic?
2. Cut or defer scope. Ship the part that matters, on the date.
3. Unblock who you have. Kill interruptions, side requests and waiting.
4. If you add people, add separable work: testing, tooling, an isolated module with a clear interface.
And if you need more people, ask at the start, not in week eight.

People aren't months. Ramp-up is paid by your best people. Coordination is work, and it grows faster than the team does. Scope is the fastest lever.

Add people early. Cut scope late.

Have you seen extra people rescue a late project? What made it work, or why didn't it?

Follow @techtaleswithabhi for delivery, architecture and AI, without the hype.

#projectmanagement #technicalprojectmanager #engineeringmanagement #softwaredelivery #brookslaw #engineeringleadership #agile #techlead

## Alt text (per slide)

1. Dark slide headline: Your project is late. Adding people will make it later. Subtitle: Extra engineers feel like the obvious fix. For work that's already behind, they usually cost more time than they add.
2. The week-eight conversation: the plan slips, someone offers headcount. It sounds like math: the work is 40 person-weeks, we have 4 weeks left, so we need 10 people. That math only holds if people and months are interchangeable; on a software project they rarely are. New people don't arrive productive. They arrive needing your best people's time.
3. Quote from Fred Brooks, The Mythical Man-Month, 1975: "Adding manpower to a late software project makes it later." He introduced it as "oversimplifying outrageously". The mechanism: ramp-up, newcomers need context and seniors stop to give it; coordination, every extra person adds conversations, handoffs and merges; divisibility, some work can't be split, one baby, nine months, any team size.
4. Diagram, communication paths n(n−1)/2: people add up, conversations multiply. Three fully connected networks: 3 people with 3 channels, 5 people with 10 channels, 9 people with 36 channels highlighted in blue. Grow a team from 5 to 9 and you've nearly doubled the people but more than tripled the paths to keep in sync.
5. Illustrative example, release three weeks behind: two ways to spend week nine. Option A, add four engineers: team goes from 5 to 9 and paths from 10 to 36; two seniors spend the next fortnight onboarding; more branches, merge conflicts and review; output drops before it rises. Option B, change the plan: re-estimate the remaining work honestly; agree a smaller release with stakeholders; clear interruptions off the core five; one specialist takes a separable piece. A looks decisive. B is what actually protects the date.
6. When you're late, in this order: headcount is the last lever. 01 Check the estimate: is the team slow, or was the plan optimistic? 02 Cut or defer scope: ship the part that matters, on the date. 03 Unblock who you have: kill interruptions, side requests and waiting. 04 If you add people, add separable work: testing, tooling, an isolated module with a clear interface. And if you need more people, ask at the start, not in week eight.
7. Before you ask for headcount: people aren't months. Ramp-up is paid by your best people; budget their time, not just the new hires. Coordination is work; it grows faster than the team does. Scope is the fastest lever; it costs one hard conversation, not ten onboardings. Add people early. Cut scope late.
8. Question: Have you seen extra people rescue a late project? What made it work, or why didn't it? Plus save and follow prompts.

## Sources

- Frederick P. Brooks Jr., The Mythical Man-Month (Addison-Wesley, 1975), chapter 2 "The Mythical Man-Month": "Oversimplifying outrageously, we state Brooks's Law: Adding manpower to a late software project makes it later." (p. 25); "If each part of the task must be separately coordinated with each other part, the effort increases as n(n-1)/2." (p. 18); "The bearing of a child takes nine months, no matter how many women are assigned." (p. 17). Chapter reading copy: https://courses.cs.duke.edu/compsci408/fall16/readings/mythical_man_month.pdf
- Overview of the law, its causes and the common exceptions (adding people early, specialists, clearly separable roles): https://en.wikipedia.org/wiki/Brooks%27s_law
- The channel counts on slide 4 (3, 10, 36) are computed from n(n−1)/2. The 40-person-week arithmetic on slide 2 and the three-weeks-behind release on slide 5 are illustrative, not data from a specific team.
