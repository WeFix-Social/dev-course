# 00 Setup on Windows (half a day, with your mentor)

**Goal:** a Windows machine where you can run the app, build the course project and use Claude Code. Do this together with your mentor. This is where beginners get stuck most often, and it is not your fault.

**Why so many tools?** Our tools are made for Linux. Windows can run a real Linux inside it (WSL ★). You will use Windows for the browser and VS Code, and the Linux part (called "Ubuntu") for the terminal, Git, Bun and Claude.

## Two terminals: do not mix them up

| Name | Looks like | Used for |
| --- | --- | --- |
| **PowerShell** (Windows) | `PS C:\Users\you>` | Only step 1 (installing WSL). |
| **Ubuntu** (Linux in Windows) | `you@PC:~$` | **Everything else.** |

Every command in this guide says which one to use. If a command fails with "command not found", check first that you are in the right terminal.

## Before you start

- Windows 11, or Windows 10 version 22H2 or newer. (Check: Start → "winver".)
- Admin rights on the computer. Ask IT if you do not have them.
- At least 16 GB RAM is comfortable. 8 GB works but can be slow with Docker.
- About 20 GB of free disk space.
- **Virtualization must be on** (a BIOS/UEFI setting, usually already on). Check: Task Manager → Performance → CPU → "Virtualization: Enabled". If it says Disabled, ask your mentor or IT.
- Your mentor has given you: a Claude login, an invitation to our GitHub organization, and the repo address.

## Step 1: Install WSL and Ubuntu (PowerShell)

1. Click Start, type "PowerShell", right-click it and choose **Run as administrator**.
2. Run:

   ```powershell
   wsl --install
   ```

3. Restart the computer when asked. After the restart, an Ubuntu window opens and finishes the install (a few minutes).
4. Ubuntu asks for a **username** and a **password**. Use a short username, lowercase, no spaces. The password does not show while you type (this is normal). Write it down. You need it for `sudo`.
5. Check it worked. In PowerShell:

   ```powershell
   wsl -l -v
   ```

   You should see `Ubuntu` with `VERSION 2`.

If it fails, see "Common problems" below. The official guide is [learn.microsoft.com/windows/wsl/install](https://learn.microsoft.com/windows/wsl/install).

## Step 2: Windows Terminal (optional but nice)

Windows 11 has it already. On Windows 10, install "Windows Terminal" from the Microsoft Store. It opens PowerShell and Ubuntu in tabs. From now on, open an **Ubuntu tab** (the little arrow next to the `+`).

## Step 3: Docker Desktop

Docker ★ runs our database in a container ★.

1. Download Docker Desktop from [docker.com](https://www.docker.com/products/docker-desktop/) and install it. Keep "Use WSL 2 instead of Hyper-V" selected. Docker Desktop is free for small companies. Your mentor confirms the license.
2. Start Docker Desktop and wait until it says "Engine running".
3. Open **Settings → Resources → WSL integration**. Switch on **Ubuntu**. Click "Apply & restart".
4. Check in the **Ubuntu** terminal:

   ```bash
   docker run --rm hello-world
   ```

   You should see "Hello from Docker!".

Docker Desktop must be running whenever you work with the database. If a command says it cannot connect to the Docker daemon, start Docker Desktop.

## Step 4: VS Code

1. Install [VS Code](https://code.visualstudio.com/) on Windows.
2. Open VS Code, go to Extensions (left bar) and install **WSL** (by Microsoft).
3. Later, from the **Ubuntu** terminal, you open a folder with `code .`. VS Code opens in Windows but works on the Linux files. The bottom-left corner shows "WSL: Ubuntu".

## Step 5: Tools inside Ubuntu

Run these in the **Ubuntu** terminal, one block at a time.

**Basic packages:**

```bash
sudo apt update && sudo apt install -y git curl unzip build-essential
```

(It asks for your Ubuntu password.)

**Tell Git who you are** (use your real name and your work email):

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf input
```

**Bun** (runs our JavaScript and TypeScript tools):

```bash
curl -fsSL https://bun.sh/install | bash
```

Close the Ubuntu tab and open a new one. Then check with `bun --version`.

**Claude Code:**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Close and reopen the terminal, then run `claude --version`. The install commands for Bun and Claude Code change from time to time. If one fails, open the official page ([Claude Code setup](https://docs.claude.com/en/docs/claude-code/setup), [bun.sh](https://bun.sh)) and use the Linux/WSL command from there.

## Step 6: Connect to GitHub

We use an SSH key ★ so GitHub knows your computer. In the **Ubuntu** terminal:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Press Enter three times (default file, no passphrase for now). Then show the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the whole line (it starts with `ssh-ed25519`). On GitHub: your avatar → **Settings → SSH and GPG keys → New SSH key**, paste it, save. Test:

```bash
ssh -T git@github.com
```

The first time it asks "Are you sure you want to continue connecting?" Type `yes`. You should see "Hi <your-name>! You've successfully authenticated".

## Step 7: Get the repo and log in to Claude

1. Make a projects folder **inside Linux**, not in `C:\`:

   ```bash
   mkdir -p ~/projects && cd ~/projects
   ```

2. Clone the repo (your mentor gives you the address):

   ```bash
   git clone git@github.com:ORG/REPO.git
   cd REPO
   code .
   ```

3. In the VS Code terminal (or Ubuntu), start Claude:

   ```bash
   claude
   ```

   On first start it asks you to log in. It prints a link. If no browser opens, copy the link into your Windows browser, log in, and paste the code back into the terminal.

4. Follow the repo's README to install and start the app. Your mentor helps with this part.

**Golden rule:** keep all your projects in `~/projects` inside Ubuntu. Never work in `/mnt/c/...` (your Windows C: drive). It is very slow and breaks tools.

## First question to Claude

In the repo folder, start `claude` and ask:

```
/how does a user sign up on this platform? Explain in simple English, short.
```

Claude reads the code and answers with file names. Open one of the files it mentions in VS Code.

## Common problems

| Problem | What to try |
| --- | --- |
| `wsl --install` says virtualization is disabled | Turn on virtualization (VT-x / AMD-V / SVM) in the BIOS. Ask IT or your mentor. |
| `wsl -l -v` shows VERSION 1 | `wsl --set-version Ubuntu 2` in PowerShell. |
| Ubuntu window closes right away | Run `wsl` in PowerShell and read the error. Paste it into Claude. |
| `docker: command not found` in Ubuntu | Docker Desktop is not running, or WSL integration for Ubuntu is off (Step 3, point 3). |
| `Cannot connect to the Docker daemon` | Start Docker Desktop and wait for "Engine running". |
| `bun: command not found` / `claude: command not found` | Close and reopen the Ubuntu tab. Still failing? Run `echo $PATH` and ask Claude or your mentor. |
| `Permission denied (publickey)` with GitHub | The SSH key is not on GitHub, or you copied it incompletely. Repeat Step 6. |
| `port is already allocated` (5432) | Another Postgres is running. Run `docker ps`, then `docker stop <name>` for the old one. |
| Everything is very slow | Your project is on `/mnt/c/`. Move it to `~/projects`. Also check that Docker is not using all memory (Docker Desktop → Settings → Resources). |
| Strange `^M` or line-ending errors | Run `git config --global core.autocrlf input`, then clone the repo again. |
| The app is running in Ubuntu, but the browser cannot open it | Use `http://localhost:PORT` in the **Windows** browser. If it fails, use `http://127.0.0.1:PORT`. |

If you are stuck for more than 15 minutes, copy the full error message into Claude and say: "I am a beginner on Windows with WSL. What does this mean and what is the first thing to try?" If that does not help, ask your mentor.

## Done when

- [ ] `wsl -l -v` shows Ubuntu, VERSION 2.
- [ ] In Ubuntu, these all work: `git --version`, `docker run --rm hello-world`, `bun --version`, `claude --version`.
- [ ] `ssh -T git@github.com` greets you by name.
- [ ] The repo is cloned in `~/projects` and opens in VS Code with "WSL: Ubuntu" in the corner.
- [ ] The app runs and you can open it in your browser.
- [ ] You asked Claude one question about the repo and opened one file it named.
- [ ] You can open a terminal, change folders (`cd`), list files (`ls`) and show where you are (`pwd`).
