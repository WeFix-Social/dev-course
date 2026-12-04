# 02 Git and GitHub (week 3, short)

**Goal:** understand how changes travel from an idea to production, and read a diff. You will not need advanced Git. Claude runs most Git commands. You need the mental model.

## The mental model

- **Repository (repo) ★:** the project folder, with its full history.
- **Commit ★:** a saved snapshot with a message. History is a chain of commits.
- **Branch ★:** your own line of commits. You change things there without touching `main`, the shared version.
- **Pull request (PR) ★:** a request to merge your branch into `main`. People review it, and automatic checks run.
- **Diff ★:** the list of changes: red lines removed, green lines added. **Reading diffs is your most important skill.**
- **CI ★:** automatic checks that run on every PR (type check, tests).
- **Merge ★:** your branch becomes part of `main`. For us, a merge to `main` is deployed to production.

## Step 1: Learn Git Branching (about 1.5 hours)

Do the first two levels of [Learn Git Branching](https://learngitbranching.js.org): "Introduction Sequence" and "Ramping Up". It is a visual game. You type simple Git commands and see the commit graph change. Skip the advanced levels.

## Step 2: Read a real diff (1 hour)

1. In the repo, run `git log --oneline -10` and pick a recent commit.
2. Run `git show <commit>` or open the PR on GitHub and click "Files changed".
3. Ask Claude: "Explain this diff in simple English. What did it change and why? Which lines matter most?"
4. Then read the diff again yourself and write 3 sentences about it.

Do this for three different PRs: a small one, a bug fix and a new feature.

## Step 3: Your first PR (2 hours)

Make a small change that cannot break anything, for example a typo in a document under `docs/`.

1. Ask Claude: "Create a branch, commit this change, and open a **draft** pull request." Always use a **draft** first.
2. Open the PR on GitHub. Find the "Files changed" tab. Read your diff.
3. Look at the checks at the bottom. Which ones ran? Which are green or red? (In our repo, draft PRs run no CI. CI runs when the PR is marked ready.)
4. Ask your mentor to leave one review comment. Answer it.

## Our rules to remember

- Every PR needs a ticket reference in the title or branch name. Your mentor tells you the format.
- A draft PR costs nothing. "Ready for review" starts the full CI, which is slow and shared.
- Never use `--no-verify` or skip checks.
- Never merge by yourself at the start. Your mentor decides.

## Done when

- [ ] You can explain commit, branch, diff, PR and CI in your own words.
- [ ] You opened a draft PR and can explain every changed line.
- [ ] You know where to see whether the checks are green.
