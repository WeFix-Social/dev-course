# 00 Setup (half a day, with your mentor)

**Goal:** a Windows machine where you can run our app, run the course project and use Claude Code. Do this together with your mentor. This is where non-developers get stuck most often, and it is not your fault.

## What you install

1. **WSL2 with Ubuntu.** WSL ★ lets you run Linux inside Windows. Our tools work best there. In PowerShell (as administrator): `wsl --install`, then restart. Follow the [Microsoft guide](https://learn.microsoft.com/windows/wsl/install) if something fails.
2. **Docker Desktop**, with the "Use the WSL 2 based engine" option on. Docker ★ runs the database for us in a container.
3. **VS Code** with the "WSL" extension. Open your Linux files from VS Code with `code .` inside the Ubuntu terminal.
4. **Git**, **Bun** and **Claude Code** inside Ubuntu (not in Windows). Your mentor gives you the exact commands, because they change.
5. A **GitHub account**, added to our organization by your mentor.

Always work inside the Ubuntu home folder (`~/projects/...`). Do not work in `/mnt/c/...`. It is much slower and breaks tools.

## Check that it works

In the Ubuntu terminal:

```bash
git --version
docker run --rm hello-world
bun --version
claude --version
```

All four must print something without errors.

## Run our real app (read-only tour)

Your mentor will help you clone the repo and follow the README. You do not need to change anything. The goal is to see the app on your own machine.

## First question to Claude

In the repo folder, start `claude` and ask:

```
/how does a user sign up on this platform? Explain in simple English, short.
```

Claude reads the code and answers with file names. Open one of the files it mentions and look at it.

## Done when

- [ ] The app runs locally and you can open it in the browser.
- [ ] You asked Claude one question about the repo and opened one file it named.
- [ ] You can open a terminal, go to a folder (`cd`), and list files (`ls`).

## If you are stuck

Copy the full error message into Claude and say: "I am a beginner. What does this mean and what is the first thing to try?" If that does not help in 15 minutes, ask your mentor.
