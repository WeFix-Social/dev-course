# Dev course: working with code and the Claude agent

A self-study course for colleagues who know our platform but are not developers. It teaches enough to read, steer and check what the Claude agent writes. It is not a course to become a full-time developer.

**Language:** the text is written in simple English. Words with a ★ are explained in German in the [glossary](./glossary.md). If anything is unclear, paste it into Claude and ask: "Explain this in simple German, with an example."

## How the course works

- **Text first.** Every chapter is written and interactive. Videos are optional extras.
- **Every chapter ends with something you make**, not a quiz.
- **Claude is your tutor from day one.** Ask it to explain anything. There are no stupid questions.
- **You learn by checking Claude's work.** In the project you will not type most code yourself. You will read it, explain it, run it and break it on purpose.
- **Time:** about 5–6 hours per week for 6 weeks. The pace is flexible.
- **A mentor** (a developer on the team) does the setup with you and reviews your work at three points (marked 👀 below).

## Overview

| Week | Chapter | You make |
| --- | --- | --- |
| Before | [00 Setup (Windows)](./00-setup.md) | A running development environment on Windows |
| 1–2 | [01 TypeScript](./01-typescript.md) | Finished exercises, one explained type error |
| 3 | [02 Git and GitHub](./02-git-github.md) | A draft pull request you can explain line by line |
| 3 | [03 Working with the Claude agent](./03-working-with-claude.md) | One tiny change, from ticket to merge |
| 4 | [04 Postgres basics](./04-postgres.md) | A product question answered with a query |
| 4–6 | [05 Project: Fall-Tracker](./05-project/README.md) | A small web app with a database, tests and CI |
| After | [06 Bridge to our real repo](./06-bridge-to-our-repo.md) | A written comparison |

Mentor: see [mentor-notes.md](./mentor-notes.md).

## Free resources used

- [Total TypeScript: Beginner's TypeScript](https://www.totaltypescript.com/tutorials/beginners-typescript) (interactive, free)
- [javascript.info](https://javascript.info) (optional JavaScript basics, text)
- [Learn Git Branching](https://learngitbranching.js.org) (visual game)
- [Coddy PostgreSQL course](https://coddy.tech/landing/postgresql) (browser, free tier limits lessons per day)
- [Official Svelte tutorial](https://svelte.dev/tutorial) (interactive, free)
- The [PostgreSQL docs](https://www.postgresql.org/docs/current/tutorial.html) and [SvelteKit docs](https://svelte.dev/docs/kit) as reference

Check each link before you start. Pages and prices change.

## The three golden habits

1. **Read the diff.** Never accept a change you cannot explain in one paragraph.
2. **Check it yourself.** Run the app. Look at the data. Tests passing is not enough.
3. **Break it on purpose.** If a test never fails, it proves nothing.
