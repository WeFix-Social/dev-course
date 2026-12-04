# 04 Postgres basics (week 4, light version)

**Goal:** read and write simple SQL ★, understand how tables connect, and answer a question with a query. You will use SQL in the project, so keep this chapter short.

## Step 1: SQL basics (about 4 hours)

Choose one:

- [Coddy PostgreSQL course](https://coddy.tech/landing/postgresql): browser-based, free tier allows a few lessons per day. Do the first section (basic queries) and the joins lessons.
- [freeCodeCamp PostgreSQL tutorial](https://classcentral.com/course/freecodecamp-postgresql-tutorial-for-beginners-261153): free video course.

What you need: `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, `JOIN`, `GROUP BY` with `COUNT`, `INSERT`, `UPDATE`, `DELETE`.

## Step 2: The ideas behind the syntax

- **Table:** rows and columns. One row is one thing (one child).
- **Primary key ★:** a column that identifies each row (`id`).
- **Foreign key ★:** a column that points to another table. `children.household_id` points to `households.id`. The database refuses a child that points to a household that does not exist.
- **Constraint:** a rule the database enforces (`NOT NULL`, `CHECK`, `UNIQUE`). The database is the last guard. It protects the data even if the app has a bug.
- **Index:** like the index of a book. It makes lookups fast.
- **Transaction:** several changes that all succeed or all fail together.

## Step 3: Practice with Claude, on local data only

Ask a developer for a local database with fake data (the repo has a local setup). **Never connect to production for this chapter, and never paste real user data into Claude.**

Then:

1. Ask Claude: "List the tables in this database and explain each in one sentence." Read the answer, then check it with `\dt` and `\d table_name` in `psql`.
2. Pick a product question, for example "How many accounts were created per month?" Write the query yourself first. Then ask Claude for its version and compare.
3. Run both. Do they give the same result? If not, find out why.

Mini glossary for `psql`: `\dt` lists tables, `\d name` describes a table, `\q` quits.

## Safety rules

- `SELECT` is safe. `UPDATE`, `DELETE`, `DROP` are not. On local fake data you may experiment. Anywhere else, ask first.
- Always write `WHERE` on an `UPDATE` or `DELETE`. Without it the change affects every row.

## Done when

- [ ] You answered one real product question with a query you can explain.
- [ ] You can say what a foreign key does and what happens if you delete a row that another row points to.
- [ ] You know which commands are safe and which are not.
