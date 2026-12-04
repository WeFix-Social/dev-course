# 03 Working with the Claude agent (week 3–4, the core chapter)

**Goal:** give Claude good tasks, check its work properly, and know when to stop and ask a human.

## The loop

Every task follows the same five steps.

1. **Describe** the problem and the result you expect.
2. **Plan first.** Ask Claude for a plan before any code. Read it. Change it if it is wrong.
3. **Let Claude implement.**
4. **Read the diff.** Ask Claude to explain anything you do not understand.
5. **Check it yourself:** run the app, look at the page or the data, run the tests.

## How to ask (a good task)

A good task has four parts:

```
Problem: On the household detail page, the "missing documents" count is wrong when a document has status "approved".
Expected: Only documents with status "missing" are counted.
Example: A household with 3 documents (1 missing, 1 received, 1 approved) shows 1, not 2.
Please first show me a plan. Do not change any code yet.
```

Bad tasks are vague: "Fix the counts" or "Make it better".

## Plan, then code

Ask for the plan, then check three things:

- Does it touch only the files that make sense?
- Does it include a test or a way to check the result?
- Is there anything in the plan you do not understand? Ask.

Then say: "OK, implement the plan."

## How to check the result

- **Read the diff.** Is anything changed that you did not expect? Extra files? Deleted code?
- **Run it.** Open the page. Click through the case. Try a wrong input.
- **Check the data.** Look at the rows in the database (see chapter 04).
- **Run the tests.** Use `bun test <name>` for the tests that matter for your change. Do not run everything.
- **Break it on purpose.** Undo the fix and see the test go red. A test that stays green proves nothing.

Our repo has helpers: `/how` (explains how something works, read-only), `/review` (a reviewer checks your diff) and the `verify-app` skill (runs the app and drives it like a user). Ask your mentor to show them.

## When Claude is wrong (it happens)

Typical signs: it says "done" but nothing changed; it fixes the test instead of the code; it changes many unrelated files; it invents a function that does not exist.

What to do: ask "Show me the exact lines where this is done." If it still looks wrong, start a new session with a clearer task. Do not keep arguing with a confused session.

## Stop and ask a human

Do not change these without a mentor. Ask Claude to explain, but let a developer decide:

- Login, roles, permissions (auth, RLS ★)
- Database migrations ★ and changes to existing columns
- Calculations (Rechner, Kindergeld amounts)
- Anything touching real user data. **Never paste real personal data into a Claude session.** Real data is read only through our approved worker (see the repo rule `pii-requesty.md`).
- Deleting files
- Production (deploys, production database)

## Our workflow (short)

`/do` → Claude plans and builds → draft PR → review → CI → `/shipit` → production. Your mentor will walk you through it once. You do not need to learn every command now.

## Practice: your first real ticket

Your mentor picks a tiny ticket, for example a text change or a label. Then:

1. Write the task in the four-part format above.
2. Ask for a plan. Read it.
3. Let Claude implement it. Read the diff and write a 3-sentence summary.
4. Run the app and look at the change.
5. Open a draft PR (chapter 02). Your mentor reviews it 👀.

## Done when

- [ ] One tiny ticket went from your task description to a merged PR.
- [ ] You can name three situations where you stop and ask a human.
- [ ] You can describe the five-step loop without looking.
