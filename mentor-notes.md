# Mentor notes

For the developer who guides the learner. About 4–5 hours in total over six weeks.

## Your tasks

| When | What | Time |
| --- | --- | --- |
| Before week 1 | Do [00 Setup](./00-setup.md) together. Add the learner to GitHub. Give the exact install commands (they change) | half a day |
| Week 3 | Pick a tiny ticket for chapter 03. Review the draft PR | 45 min |
| Project step 2 👀 | Review schema PR. Ask the review questions | 30–45 min |
| Project step 4 👀 | Review the write-path PR. Check injection test and validation | 30–45 min |
| Project step 6 👀 | Final review and merge | 45 min |
| Weekly | A 30-minute check-in. What did you learn, where are you stuck? | 30 min × 6 |
| After | Discuss the write-up from chapter 06 and pick the first real ticket | 30 min |

## Before you start

- Run through project step 1 yourself on a Windows machine, if you can. WSL, Docker and Bun are where problems appear. Fix the instructions in this folder.
- Check that all external links still work and that the Svelte tutorial uses runes.
- Look up the current Kindergeld amount for the `rates` seed.
- Create the sandbox repo (an org repo is best) and give the learner write access. Do not give access to production systems, Vault or real data.

## What to look for in reviews

- Can they explain the diff in their own words? That matters more than whether the code is perfect.
- SQL always parameterized. Constraints in the schema. Tests that can fail.
- Claude "fixed the test instead of the code": ask them to show you the exact lines.
- Small PRs. One step per PR.

## Safety

- Fake data only. Real user data never goes into a Claude session (see `.claude/rules/pii-requesty.md`).
- The learner works only in the sandbox repo until chapter 06. Real tickets start with you picking the ticket and reviewing the PR.

## Adjust freely

- If they know JavaScript already, skip the first part of chapter 01.
- If chapter 05 goes fast, add an extra step: login with a password hash, or a CSV export.
- If it goes slowly, drop step 5 part B (index) and keep the transaction.
