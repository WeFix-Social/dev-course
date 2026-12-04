# Step 1: Skeleton

**Goal:** a SvelteKit app that talks to a Postgres database in Docker. The first page shows the time from the database.

## Learn first (30 minutes)

Do the first part of the [official Svelte tutorial](https://svelte.dev/tutorial) ("Basic Svelte": introduction and reactivity). Check that it uses runes like `$state`. That is the only style we use.

## What you need to understand

- **Docker container ★:** a small isolated computer that runs the database. Start and stop it with `docker compose up -d` and `docker compose down`.
- **Environment file (`.env`) ★:** settings like the database address. It is never committed to git, because it can contain secrets. We commit a `.env.example` with fake values.
- **Server code vs browser code:** in SvelteKit, files named `+page.server.ts` run only on the server. That is where database code lives. The browser never sees it.

## Task for Claude

Copy this, then adapt it:

```
I am a beginner and want to build a small tracker app with SvelteKit (Svelte 5, TypeScript, Bun) and Postgres 17 running in Docker.
Create a new project folder "fall-tracker" in my Ubuntu home with:
- a SvelteKit app (use `bunx sv create`, TypeScript, Playwright, no ORM)
- a docker-compose.yml with Postgres 17, a named volume, port 5432
- .env.example and .gitignore that excludes .env
- the `postgres` npm package, and a src/lib/server/db.ts that reads DATABASE_URL
- a home page whose server load function runs `select now()` and shows the result
Please show me a plan first and explain each file in one sentence. Do not write code yet.
```

## Check it yourself

1. Start the database: `docker compose up -d`. Then `docker ps` shows a Postgres container.
2. Copy `.env.example` to `.env` and start the app (`bun run dev`).
3. Open the page. It shows the time from the database.
4. **Break it:** stop the database (`docker compose down`) and reload the page. What happens? Start it again.
5. Open `psql` inside the container: `docker compose exec db psql -U postgres`. Run `select now();`. Same answer?

## Put it in git

Create a GitHub repo (your mentor tells you where). Push, then open a first PR. Mark it as draft until you are happy.

## Done when

- [ ] The page shows the database time.
- [ ] You can say which file reads the database address and why `.env` is not in git.
- [ ] You saw the error when the database is down and can explain it.

## Ask Claude (explanations)

- "What is the difference between `+page.svelte` and `+page.server.ts`?"
- "What does `docker compose up -d` do, word by word?"
