# Step 2: Schema 👀

**Goal:** create the three tables with keys and constraints, and fill them with fake data. Learn why the database must refuse bad data.

## What you need to understand

- **Migration ★:** a numbered SQL file that changes the database structure (`001_init.sql`). Migrations run in order, and each runs once. This is how the structure is versioned in git.
- **Enum:** a column that allows only a fixed list of values (`missing`, `received`, `approved`).
- **Foreign key with `ON DELETE`:** what happens to children when a household is deleted. `CASCADE` deletes them too. `RESTRICT` blocks the delete. You must decide which one fits and say why.
- **Seed script:** a script that inserts fake data so you have something to look at.

## Task for Claude

```
Add a migration system to my fall-tracker project, with plain SQL files in db/migrations (001_init.sql, ...).
A small script (bun run migrate) applies every file that has not run yet and records it in a table schema_migrations.
001_init.sql creates:
- households (id, name not null, created_at default now())
- children (id, household_id foreign key, first_name not null, birth_date not null, check that birth_date is not in the future)
- documents (id, household_id foreign key, type, status enum missing/received/approved default missing, received_at)
- rates (id, valid_from date, kindergeld_per_child_cents integer not null check > 0)
Ask me whether ON DELETE should be CASCADE or RESTRICT for children and documents, and explain the difference before you choose.
Also add a seed script (bun run seed) with about 20 fake households, 1–4 children each, and a mix of document statuses.
Plan first, no code yet.
```

## Check it yourself

1. Run `bun run migrate`. Run it a second time: nothing should happen. Why?
2. In `psql`, run `\d children`. Find the foreign key and the check constraint.
3. **Try to break the rules** with plain SQL and see the database refuse:
   - insert a child with a `household_id` that does not exist
   - insert a child with a birth date in the future
   - insert a document with status `banana`
4. Delete a household that has children. What happens? Is that what you wanted?
5. Run `bun run seed`, then `select count(*) from households;`.

## Review questions your mentor will ask 👀

- Why is a `CHECK` in the database better than only checking in the form?
- What happens to children if a household is deleted, and why did you choose that?
- Why do we never edit `001_init.sql` after it ran, and what do we do instead?
- Where are amounts stored and why in cents?

## Done when

- [ ] Migrations run once and are recorded.
- [ ] You triggered three constraint errors on purpose and can read the messages.
- [ ] The seed data looks realistic but is clearly fake.
- [ ] The mentor review of the PR is done.
