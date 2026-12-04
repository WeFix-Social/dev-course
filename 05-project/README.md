# 05 Project: Fall-Tracker (weeks 4–6)

**Goal:** build a small web app with SvelteKit and Postgres, with tests and CI, together with Claude. You use everything from the earlier chapters.

**Important:** this is a **separate sandbox project** in your own GitHub repo, not our real repo. It uses **fake data only**. You cannot break anything real.

## What you build

A tracker for Kindergeld-style cases:

- `households`: id, name, created_at
- `children`: id, household_id, first_name, birth_date
- `documents`: id, household_id, type (Geburtsurkunde, Mietvertrag, …), status (missing, received, approved), received_at

Pages:

1. **List:** all households, with the number of children and the number of missing documents.
2. **Detail:** one household with its children and documents.
3. **Add and edit:** forms to create a household, add a child, change a document status.
4. **Dashboard:** counts per status, and the households that wait longest for a document.

One small calculation: the estimated monthly Kindergeld per household (children × a rate). The rate lives in a table, not in code. Ask your mentor for the current amount.

## Stack

SvelteKit with Svelte 5 and TypeScript, Bun (inside WSL), Postgres 17 in Docker, the `postgres` package with **plain SQL** (no ORM), `bun test`, Playwright, GitHub Actions.

## The six steps

| Step | Chapter | You learn |
| --- | --- | --- |
| 1 | [Skeleton](./step-1-skeleton.md) | Docker, env files, how app and database connect |
| 2 | [Schema](./step-2-schema.md) 👀 | Keys, constraints, migrations |
| 3 | [Read data](./step-3-read.md) | SELECT, JOIN, GROUP BY, SvelteKit `load` |
| 4 | [Write data](./step-4-write.md) 👀 | INSERT/UPDATE, validation, form actions |
| 5 | [Safety and speed](./step-5-safety-and-speed.md) | Transactions, indexes, `EXPLAIN` |
| 6 | [Test and ship](./step-6-test-and-ship.md) 👀 | Tests, CI, PR review |

👀 = your mentor reviews your PR here (30–45 minutes).

## The loop for every step

1. **Write the task** in the four-part format from chapter 03 (problem, expected result, example, "plan first").
2. **Read Claude's plan.** Change it if needed.
3. **Let Claude implement.** Read the diff.
4. **Explain it back** in one paragraph, to Claude or your mentor. If you cannot, ask Claude to explain again until you can.
5. **Run it and check it yourself** in the browser and in `psql`.
6. **One PR per step**, opened as a draft, with a short description in your own words.

## The three checks you must always do yourself

Claude gets these wrong often enough:

- **Parameterized queries.** User input goes into queries as parameters (`sql\`... WHERE id = ${id}\``), never glued into the text. Search the diff for string concatenation in SQL.
- **Rules in the database.** Important rules (not null, valid status, a child needs a household) live in the schema, not only in the form.
- **Tests that can fail.** Break the code on purpose and see the test go red.

## Rules for this project

- Fake data only. No real names, no real documents.
- Everything in git. Small commits, one PR per step.
- If you are stuck for more than 30 minutes, ask your mentor.
