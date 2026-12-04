# Step 3: Read data

**Goal:** a list page and a detail page that show data from the database, using `JOIN` and `GROUP BY`.

## Learn first (1 hour)

The [official Svelte tutorial](https://svelte.dev/tutorial), "Basic SvelteKit": routing, loading data, and params. Focus on `load` functions and dynamic routes like `/households/[id]`.

## What you need to understand

- **`load` function:** runs on the server before the page shows. It returns data that the page receives as `data`.
- **Dynamic route:** `src/routes/households/[id]/+page.server.ts` handles `/households/42`. The `42` is `params.id`.
- **JOIN:** combines rows from two tables (a child and its household).
- **GROUP BY + COUNT:** one row per group, with a count. For example one row per household with the number of children.
- **N+1 problem:** running one query per row in a loop. It is slow. One JOIN or one grouped query is better.

## Task for Claude

```
In my fall-tracker project, build two pages:
1. "/" lists all households with: name, number of children, number of documents with status "missing". Use ONE SQL query with LEFT JOIN and GROUP BY, not a query per household.
2. "/households/[id]" shows one household with its children (name, age in years) and its documents (type, status). Return 404 if the id does not exist.
Use Svelte 5 runes only. All SQL goes through src/lib/server/db.ts and uses parameters, never string concatenation.
Plan first. Explain the SQL query for the list page line by line in simple English.
```

## Check it yourself

1. Compare the list page with the database. Pick three households and check the numbers in `psql`.
2. **Edge cases:** a household with no children, a household with no documents. Does it show `0`, or does it disappear? (A plain `JOIN` hides it. A `LEFT JOIN` keeps it.)
3. Open `/households/999999`. You should see a 404 page.
4. Open `/households/abc`. What happens? A good app answers with a clear error, not a crash.
5. Search the diff for any SQL built with `+` or backticks around user input.

## Ask Claude (explanations)

- "Explain the difference between JOIN and LEFT JOIN with a children and households example."
- "What is the N+1 problem? Show me where it could happen in this project."

## Done when

- [ ] Both pages show correct data, checked against `psql`.
- [ ] Households without children or documents still appear.
- [ ] You can explain the list query in your own words.
