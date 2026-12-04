# Step 4: Write data 👀

**Goal:** forms that create and change data, with validation. This is the step where security matters most.

## Learn first (1 hour)

The [official Svelte tutorial](https://svelte.dev/tutorial), "Basic SvelteKit": form actions. Also read the [SvelteKit form actions page](https://svelte.dev/docs/kit/form-actions).

## What you need to understand

- **Form action:** a function in `+page.server.ts` that receives a submitted form. It checks the input, writes to the database and returns either a success or an error.
- **Validation at the boundary:** never trust what comes from the browser. Check every field on the server. Use a schema library such as [zod](https://zod.dev) or [valibot](https://valibot.dev) so the rules are written once.
- **SQL injection ★:** an attacker types SQL into a text field. If the app glues text into a query, the attacker controls your database. **Parameterized queries stop this.** This is the most important security idea in the course.
- **Two layers of rules:** the form gives friendly errors. The database constraints (step 2) are the safety net.

## Task for Claude

```
In my fall-tracker project add:
1. A form on "/" to create a household (name, 2–100 characters).
2. A form on "/households/[id]" to add a child (first name, birth date, not in the future).
3. A form to change a document's status.
Use SvelteKit form actions and validate on the server with zod. On invalid input, show the error next to the field and write nothing. All SQL uses parameters.
Plan first. Then explain how your code protects against SQL injection, and show me the exact line.
```

## Check it yourself

1. Submit valid data. Check the new row in `psql`.
2. Submit invalid data (empty name, 500 characters, a future birth date). You should see an error, and the database should have no new row.
3. **Attack your own app:** type `Robert'); DROP TABLE children;--` as a household name. The name should be saved as plain text, and the table must still exist. Ask Claude to explain why this worked.
4. Disable the server validation for a moment (ask Claude to comment it out). Does the database constraint still stop the bad data? Put it back.
5. Check the diff for string concatenation in SQL.

## Review questions your mentor will ask 👀

- Where exactly is user input turned into SQL, and why is it safe?
- What happens if the form check is skipped? Which layer catches it?
- What does the user see when the database refuses something?
- What happens if two people submit the same form at the same time?

## Done when

- [ ] All three forms work, with errors for invalid input.
- [ ] The injection test did nothing harmful and you can explain why.
- [ ] The mentor review of the PR is done.
