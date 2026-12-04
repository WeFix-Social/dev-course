# 01 TypeScript (weeks 1–2)

**Goal:** read TypeScript and understand type errors. You do not need to master it. Claude writes most of the code, but you must be able to see what it means.

## Why types matter for you

TypeScript is JavaScript with labels on data: "this is a text", "this is a number", "this is a child with a name and a birth date". The computer checks the labels before the app runs. Most mistakes an agent makes show up as type errors, so reading them is a core skill.

## Step 1: JavaScript basics (only if needed)

If words like variable, function, array and object are new, spend 3–4 hours on [javascript.info, Part 1](https://javascript.info/first-steps). Read the chapters on variables, data types, functions, objects and arrays. Skip the rest.

Quick test: can you say what this prints?

```js
const kinder = [{ name: 'Mia', alter: 4 }, { name: 'Tom', alter: 7 }]
console.log(kinder.filter((k) => k.alter > 5).map((k) => k.name))
```

(Answer: `['Tom']`. If you are unsure, ask Claude to explain it line by line.)

## Step 2: Total TypeScript, Beginner's TypeScript

Work through [Beginner's TypeScript](https://www.totaltypescript.com/tutorials/beginners-typescript). It is free and interactive. Each exercise has a short explanation, a task and a solution.

Plan:

- **Week 1:** the first half of the exercises.
- **Week 2:** the second half, plus the practice below.

Rules while you work:

- Try each exercise yourself for 10 minutes before you look at the solution.
- If you do not understand a solution, ask Claude: "Explain this TypeScript solution in simple English. What would go wrong without the type?"
- Keep a file `notes.md` with 1–2 sentences per exercise, in your own words.

## Step 3: Practice in our repo

Pick a small file in our repo (ask Claude: "Show me a small, simple TypeScript file in this repo that a beginner can read"). Then:

1. Ask Claude to explain it line by line.
2. Find three types in it and say what each one describes.
3. Ask Claude to **break a type on purpose** in a copy of the file and show you the error message.
4. Read the error. Say in one sentence what it means.

Then run `bun run check` (our type check) and look at what a clean run prints.

## Words you should know after this chapter

type, interface, string, number, boolean, array, object, union (`'a' | 'b'`), optional (`?`), `null` / `undefined`, generic (`Array<string>`), type error.

## Done when

- [ ] You finished the Beginner's TypeScript exercises.
- [ ] Your `notes.md` has an entry for each exercise.
- [ ] You explained one real type error from our repo to your mentor (or to Claude, as if it were your mentor).
