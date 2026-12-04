# Step 6: Test and ship 👀

**Goal:** protect the app with tests, run them automatically on every PR, and merge with a review.

## What you need to understand

- **Unit test ★:** checks one small piece of logic. Fast. Example: the Kindergeld calculation.
- **End-to-end (e2e) test ★:** a robot browser clicks through the real app. Slow, but it tests everything together. Playwright does this.
- **CI ★ (continuous integration):** the checks run automatically for every PR. A red check is a stop sign.
- **A good test fails when the code is wrong.** A test that never fails is useless.

## Part A: Unit test for the calculation

```
Move the Kindergeld calculation into a plain function in src/lib/kindergeld.ts: (childCount, rateCents) => monthly total in cents.
Add tests with `bun test`: 0 children, 1 child, 3 children, negative count (should throw), rate of 0 (should throw).
Plan first.
```

Check it yourself: change the formula on purpose (for example `+` instead of `*`). The tests must go red. Change it back.

## Part B: One e2e test

```
Add one Playwright test for the main flow: open "/", create a household "Testfamilie", open it, add a child, change a document status, and check that the list page shows the right numbers.
The test must start from a clean seeded database. Plan first, and tell me how you make it reliable (no fixed waits).
```

Check it yourself: run it with the browser visible (`--headed`) once to watch it. Then break the app on purpose (for example rename a button) and see the test fail with a clear message.

## Part C: CI with GitHub Actions

```
Add a GitHub Actions workflow .github/workflows/ci.yml that runs on every pull request:
- start a Postgres 17 service
- install with bun, run migrations, run the type check (`bun run check`), the unit tests, and the Playwright test
Plan first. Explain every section of the file in simple English.
```

Check it yourself:

1. Open a PR. Watch the Actions tab. Find where each step is.
2. Push a commit that breaks a test. The check must go red. Read the log and find the failing line.
3. Fix it and see it go green.

## Part D: Review and merge 👀

Your PR description in your own words: what the app does, what you learned, what you are unsure about. Your mentor reviews it. Answer every comment (do not just click "resolve").

## Final review questions 👀

- Which test would catch it if someone broke the calculation? Show me.
- What happens in CI if the database does not start?
- Where in this project is user input validated, and what is the second line of defence?
- What would you do next if this were a real product?

## Done when

- [ ] Unit tests and the e2e test pass locally and in CI, and you saw each one fail on purpose.
- [ ] The PR is reviewed and merged by your mentor.
- [ ] You can walk a colleague through the app and the PRs in 15 minutes.
