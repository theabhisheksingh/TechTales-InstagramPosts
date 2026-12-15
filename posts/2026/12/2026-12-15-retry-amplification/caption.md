# 2026-12-15 — Publishing package

**Pillar:** Technology & Architecture
**Headline:** Retrying three times looks safe in every service. Stacked, it's an outage.
**Audience:** Architects, senior engineers, SREs, engineering managers and TPMs who review service designs and run incidents

## Caption

Retrying three times looks safe in every service. Stacked, it's an outage.

One click. Three layers. Three retries each. Up to 64 calls on the database.

Retries are the right fix for a blip: a dropped packet, a restarted pod. Try again and it works. But when a dependency is slow because it's overloaded, every retry is more load on the thing that is already struggling. And each team sets its retry policy alone, without seeing how many layers above them also retry.

Retries multiply, they don't add. Three retries means up to four attempts. If the browser, the frontend and the backend each retry three times, the database can see 4 × 4 × 4 = 64 attempts for one user action. The Google SRE book uses exactly this example. The AWS Builders' Library describes a five-layer stack where independent retries raise database load 243x.

So the layer that is failing gets the most traffic. A heavy query slows the database. Calls time out. Every layer retries. The database now gets several times its normal load and slows further. Even after the query is killed, the retry traffic keeps it overloaded until someone cuts it. The query caused the slowdown. The retries caused the outage.

Four controls that make retries a system decision:
1. Retry at one layer. Everywhere else, fail fast and pass the error up.
2. Cap them with a budget: a limit per request, plus a limit per client, such as a token bucket.
3. Back off, with jitter, so clients don't retry in synchronized waves.
4. Pass the deadline down. Don't retry work the caller has already given up on.
And only retry calls that are idempotent.

In your next design review, trace one request from the user to the database and count every retry on the way. Multiply, don't add. That number is your worst-case load in an incident.

A retry should help a service recover, not keep it from recovering.

How many layers retry in your busiest call path?

Follow @techtaleswithabhi for delivery, architecture and AI, without the hype.

#systemdesign #softwarearchitecture #distributedsystems #sre #reliabilityengineering #devops #microservices #engineeringleadership

## Alt text (per slide)

1. Dark slide headline: Retrying three times looks safe in every service. Stacked, it's an outage. Subtitle: One click. Three layers. Three retries each. Up to 64 calls on the database.
2. Why every team adds them: retries fix blips, they feed overload. A dropped packet or restarted pod: try again and it works. A dependency that is slow because it is overloaded: every retry is more load on the thing already struggling. Each team decides alone: nobody sees how many layers above them also retry. A retry policy is local; its cost lands at the bottom of the stack.
3. Retries multiply, they don't add: each layer multiplies the one below it. Large equation 4 × 4 × 4 = 64. Three retries means up to four attempts; three layers that each retry three times can send 64 attempts to the database for one user action. Google SRE book: 3 layers, 64 attempts. AWS Builders' Library: 5 layers, 243 times the load.
4. Diagram titled The layer that is failing gets the most traffic. Rows of squares: user click, 1 request; frontend receives 4; backend receives 16; database receives 64, shown as four blue rows of 16. Caption: browser, frontend and backend each retry 3 times, 4 × 4 × 4 = 64.
5. Illustrative slow-database example: a small fault, made large. Step 1: a heavy query makes the database slow, not down. Step 2: calls start timing out and every layer retries. Step 3: the database gets several times its normal load and slows further. Step 4: the query is killed, but retry traffic keeps it overloaded until someone cuts it. The query caused the slowdown; the retries caused the outage.
6. Four controls: make retries a system decision. 01 Retry at one layer; everywhere else fail fast and pass the error up. 02 Cap them with a budget: a limit per request plus a limit per client, such as a token bucket. 03 Back off with jitter so clients don't retry in waves. 04 Pass the deadline down; don't retry work the caller has already given up on. And only retry calls that are idempotent.
7. For your next design review: draw the retries on the diagram. Trace one request from the user to the database and count every retry. Multiply, don't add: that number is your worst-case load in an incident. Pick one owner: one layer retries, the others report. A retry should help a service recover, not keep it from recovering.
8. Question: How many layers retry in your busiest call path? Count them before the next incident does. Plus save and follow prompts.

## Sources

- Google, *Site Reliability Engineering*, Chapter 22 "Addressing Cascading Failures": three layers each issuing 3 retries can create 64 attempts (4^3) on the database; limit retries per request; consider a server-wide retry budget; always use randomized exponential backoff; use deadline propagation. https://sre.google/sre-book/addressing-cascading-failures/
- Marc Brooker, "Timeouts, retries, and backoff with jitter", Amazon Builders' Library (2019): in a five-deep stack where each layer retries independently, database load increases 243x; best practice is to retry at a single point in the stack; limit retries locally with a token bucket; backoff and jitter. https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
- The slow-database timeline on slide 5 is illustrative, not a specific incident.
- Related earlier post on idempotency: posts/2026/11/2026-11-22-idempotent-retries
