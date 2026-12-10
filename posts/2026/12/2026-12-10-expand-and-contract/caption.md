# 2026-12-10 — Publishing package

**Pillar:** Technology & Architecture
**Headline:** Renaming a column is one line of SQL. Shipping it safely takes five releases.
**Audience:** Architects, senior engineers, engineering managers, TPMs and founders who plan and ship schema changes on live systems

## Caption

Renaming a column is one line of SQL. Shipping it safely takes five releases.

During every deploy, old code and new code share one database. Your schema has to work for both.

A deploy is not a moment, it's a window. In a rolling deploy, old and new instances serve traffic side by side for minutes. Run the migration first and old code queries a column that no longer exists. Ship the code first and new code queries a column that doesn't exist yet. And a rollback reverts the code, not the schema.

The fix is parallel change, also called expand and contract. Expand: add the new version alongside the old one. Migrate: move every reader and writer across, one release at a time. Contract: remove the old version once nothing uses it. Each step is backward compatible, so each one can be rolled back on its own.

For a rename from customer_name to full_name, that's five releases: add full_name as nullable, write to both columns, backfill existing rows in batches, read from full_name, then stop writing and drop the old column.

Five rules for migration review:
1. Every migration must work with the code running now and the code being deployed.
2. Only add in the expand step. New columns are nullable or have a default.
3. Backfill separately, in batches, not inside the schema change.
4. Never drop what code still reads. Check logs and queries before you contract.
5. Plan the contract step. Give it a ticket and an owner, or it never happens.

If you plan the work: estimate the sequence, not the SQL. "Done" means the old column is gone, not that the new one exists. Skip the contract step and you end up with two columns and no clear owner, which is worse than where you started.

What's the oldest "temporary" column in your schema? And does anyone still know which code reads it?

Follow @techtaleswithabhi for delivery, architecture and AI, without the hype.

#softwarearchitecture #databasemigrations #zerodowntime #devops #continuousdelivery #backendengineering #engineeringleadership #tpm

## Alt text (per slide)

1. Dark slide headline: Renaming a column is one line of SQL. Shipping it safely takes five releases. Subtitle: during every deploy, old code and new code share one database, so your schema has to work for both.
2. Why the one-line change breaks: a deploy is not a moment, it's a window. In a rolling deploy, old and new instances serve traffic side by side for minutes. Migrate first: old code queries a column that no longer exists. Code first: new code queries a column that doesn't exist yet. And a rollback reverts the code, not the schema.
3. Parallel change, also called expand and contract: never break the old version while the new one arrives. Expand: add the new version alongside the old one. Migrate: move every reader and writer across, one release at a time. Contract: remove the old version once nothing uses it. Each step is backward compatible, so each one can be rolled back on its own.
4. Diagram for renaming customer_name to full_name: one rename, five safe releases. Expand phase: R1 add full_name as nullable; old code doesn't notice. Migrate phase: R2 write to both columns, reads still use customer_name; R3 backfill existing rows in batches, separate from the schema change; R4 read from full_name, old column still kept in sync. Contract phase, highlighted in blue: R5 stop writes and drop the old column, only after every reader has moved. Footer: every release works with the one before and after it.
5. Illustrative example, the one-line rename: eight minutes of failed checkouts. 17:02 a migration renames amount to amount_cents. 17:03 the rolling deploy starts; old pods still write amount and their checkouts fail. 17:07 the team rolls back the code, and now every pod is old code against the new column. 17:10 fixed by rolling forward, not back. The SQL was correct; the release plan was missing.
6. Five rules for migration review. 01 Two versions, one schema: every migration must work with the code running now and the code being deployed. 02 Only add in the expand step: new columns are nullable or have a default. 03 Backfill separately: move data in batches, not inside the schema change. 04 Never drop what code still reads: check logs and queries before you contract. 05 Plan the contract step: give it a ticket and an owner, or it never happens.
7. For the people planning the work: one change, several tickets. A rename that looks like a one-point story is really a short sequence of releases. Estimate the sequence, not the SQL; the migrate phase is usually the longest. Done means the old column is gone, not that the new one exists. Skip the contract step and you end up with two columns and no clear owner, which is worse than where you started.
8. Question: What's the oldest temporary column in your schema? And does anyone still know which code reads it? Plus save and follow prompts.

## Sources

- Danilo Sato, "Parallel Change", martinfowler.com bliki, 13 May 2014: https://martinfowler.com/bliki/ParallelChange.html (names the expand, migrate and contract phases; notes that most database refactorings follow the pattern, that the migrate phase is usually the longest, and that skipping contract can leave you worse off than where you started).
- Otherwise evergreen engineering practice; no statistics are cited.
- The customer_name to full_name rename on slide 4 is a generic worked example. The checkout incident and timestamps on slide 5 are illustrative, not a real incident.
