# Step 5: Safety and speed

**Goal:** make a multi-step write safe with a transaction, make a query fast with an index, and add the dashboard.

## What you need to understand

- **Transaction ★:** a group of changes that either all happen or none. Example: creating a household and its first child. If the child insert fails, the household must not stay behind.
- **Index ★:** a structure that lets the database find rows without reading the whole table. It speeds up reads and slows down writes a little.
- **`EXPLAIN` / `EXPLAIN ANALYZE`:** shows how the database runs a query. "Seq Scan" means it reads every row. "Index Scan" means it uses an index.

## Part A: Transaction

```
In my fall-tracker project, add a form "create household with children" that creates a household and one or more children in ONE transaction using the postgres package's `sql.begin`.
If any child insert fails, nothing must be saved.
Plan first. Then show me how to test that the rollback really works.
```

Check it yourself:

1. Submit with two children, one valid and one invalid (birth date in the future). Check in `psql`: no household was created.
2. Ask Claude to remove the transaction temporarily. Repeat the test. What is left in the database? Put the transaction back.

## Part B: Index

```
Add a script that seeds 10,000 fake households with children and documents (a separate command, not part of the normal seed).
Then show me `EXPLAIN ANALYZE` for the query "all documents with status 'missing' for a given household", before and after adding an index. Plan first.
Explain the output in simple English: which numbers matter?
```

Check it yourself:

1. Run the query without an index. Note the execution time and the scan type.
2. Add the index in a **new migration** (`002_...sql`), not by editing `001`. Why?
3. Run it again. Did the scan type and time change? Write one sentence about it.

## Part C: Dashboard

```
Add a "/dashboard" page with:
- the number of documents per status
- the 10 households whose oldest missing document is oldest (use created_at or the household's created_at)
- the total estimated monthly Kindergeld, using the newest row in the rates table
One query per block. Plan first.
```

Check it yourself: compare each number with a query in `psql`. Does an empty database break the page?

## Done when

- [ ] The rollback test shows an empty result for the failed submit.
- [ ] You can say, in one sentence, what the index changed (before and after).
- [ ] The dashboard numbers match your own queries.
