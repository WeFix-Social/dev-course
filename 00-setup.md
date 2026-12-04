# 00 Setup auf Windows (ein halber Tag, zusammen mit deinem Mentor)

**Ziel:** Ein Windows-Rechner, auf dem du die App starten, das Kursprojekt bauen und Claude Code nutzen kannst. Mach das zusammen mit deinem Mentor. Hier bleiben Anfänger am häufigsten hängen. Das ist nicht deine Schuld.

**Warum so viele Werkzeuge?** Unsere Werkzeuge sind für Linux gebaut. Windows kann ein echtes Linux in sich laufen lassen (WSL ★). Du nutzt Windows für den Browser und VS Code, und den Linux-Teil („Ubuntu“) für Terminal, Git, Bun und Claude.

**Hinweis zu Menüs:** Menü- und Knopfnamen unten sind auf Englisch angegeben. Auf einem deutschen Windows oder in einem deutschen Docker heißen sie anders. Wo es hilft, steht die deutsche Entsprechung dabei. Wenn du etwas nicht findest, frag Claude oder deinen Mentor.

## Zwei Terminals: nicht verwechseln

| Name | Sieht so aus | Wofür |
| --- | --- | --- |
| **PowerShell** (Windows) | `PS C:\Users\du>` | Nur Schritt 1 (WSL installieren). |
| **Ubuntu** (Linux in Windows) | `du@PC:~$` | **Alles andere.** |

Bei jedem Befehl steht, welches Terminal du nimmst. Wenn ein Befehl mit „command not found“ (Befehl nicht gefunden) scheitert, prüfe zuerst, ob du im richtigen Terminal bist.

## Bevor du anfängst

- Windows 11, oder Windows 10 ab Version 22H2. (Prüfen: Start → „winver“ eintippen.)
- Admin-Rechte auf dem Rechner. Frag die IT, wenn du keine hast.
- Mindestens 16 GB Arbeitsspeicher (RAM) sind bequem. Mit 8 GB geht es, kann aber mit Docker langsam sein.
- Etwa 20 GB freier Speicherplatz.
- **Virtualisierung muss an sein** (eine BIOS/UEFI-Einstellung, meist schon aktiv). Prüfen: Task-Manager → Leistung → CPU → „Virtualisierung: Aktiviert“ (Virtualization: Enabled). Steht dort „Deaktiviert“, frag deinen Mentor oder die IT.
- Dein Mentor gibt dir einen Claude-Zugang und die Adresse des Repos. Die Einladung in unsere GitHub-Organisation bekommst du, nachdem du in Schritt 0 dein GitHub-Konto angelegt und ihm deinen Nutzernamen geschickt hast.

## Schritt 0: GitHub-Konto anlegen (falls du noch keins hast)

GitHub ist die Plattform, auf der unser Code liegt. Dieser Schritt geht im Windows-Browser, du brauchst dafür noch nichts zu installieren. Wenn du schon ein Konto hast, überspring die Punkte 1–3, mach aber Punkt 4 und 5.

1. Öffne [github.com/signup](https://github.com/signup) und gib deine E-Mail-Adresse ein. Nimm eine Adresse, auf die du jederzeit zugreifen kannst. Ob du deine Firmen-Adresse oder eine private nimmst, klärst du vorher mit deinem Mentor. Du kannst später weitere Adressen hinzufügen.
2. Wähle ein Passwort und einen **Nutzernamen** (Username). Der Nutzername ist öffentlich sichtbar und taucht in jedem Commit auf. Nimm etwas Schlichtes und Professionelles, zum Beispiel Vorname-Nachname. Ändern geht später, ist aber lästig.
3. Löse die Rätselaufgabe („Verify your account“), und gib den Code ein, den GitHub dir per E-Mail schickt. Beim Fragebogen („Welcome to GitHub“) kannst du alles überspringen („Skip personalization“). Wähle den **kostenlosen** Tarif (Free).
4. **Zwei-Faktor-Anmeldung (2FA, two-factor authentication) einschalten.** Das schützt dein Konto und ist für den Zugriff auf unsere Organisation wichtig. Gehe auf dein Profilbild → **Settings** (Einstellungen) → **Password and authentication** → **Two-factor authentication** → **Enable**. Am einfachsten ist eine Authenticator-App auf dem Handy (zum Beispiel Microsoft Authenticator oder Google Authenticator): QR-Code scannen, den 6-stelligen Code eingeben. **Speichere die Wiederherstellungscodes (Recovery codes)** an einem sicheren Ort, zum Beispiel im Passwortmanager. Ohne sie kommst du nicht mehr ins Konto, wenn das Handy weg ist.
5. **Schick deinem Mentor deinen Nutzernamen.** Er lädt dich in unsere GitHub-Organisation ein. Du bekommst eine E-Mail mit einem Link. Klick darauf und nimm die Einladung an („Join WeFix-Social“). Prüfe danach, dass du unser Repo siehst.

Wichtig: Dein GitHub-Profil ist öffentlich. Schreib nichts Privates hinein.

## Schritt 1: WSL und Ubuntu installieren (PowerShell)

1. Klick auf Start, tippe „PowerShell“, klick mit der rechten Maustaste darauf und wähle **Als Administrator ausführen** (Run as administrator).
2. Führe aus:

   ```powershell
   wsl --install
   ```

3. Starte den Rechner neu, wenn du dazu aufgefordert wirst. Nach dem Neustart öffnet sich ein Ubuntu-Fenster und schließt die Installation ab (ein paar Minuten).
4. Ubuntu fragt nach einem **Benutzernamen** (username) und einem **Passwort**. Nimm einen kurzen Benutzernamen, klein geschrieben, ohne Leerzeichen. Das Passwort wird beim Tippen nicht angezeigt (das ist normal). Schreib es dir auf. Du brauchst es für `sudo`.
5. Prüfe, ob es geklappt hat. In PowerShell:

   ```powershell
   wsl -l -v
   ```

   Du solltest `Ubuntu` mit `VERSION 2` sehen.

Wenn es nicht klappt, siehe „Häufige Probleme“ unten. Die offizielle Anleitung (auf Deutsch wählbar) ist [learn.microsoft.com/windows/wsl/install](https://learn.microsoft.com/windows/wsl/install).

## Schritt 2: Windows Terminal (optional, aber praktisch)

Windows 11 hat es schon. Unter Windows 10 installierst du „Windows Terminal“ aus dem Microsoft Store. Es öffnet PowerShell und Ubuntu in Tabs. Ab jetzt öffnest du einen **Ubuntu-Tab** (der kleine Pfeil neben dem `+`).

## Schritt 3: Docker Desktop

Docker ★ führt unsere Datenbank in einem Container ★ aus.

1. Lade Docker Desktop von [docker.com](https://www.docker.com/products/docker-desktop/) herunter und installiere es. Lass „Use WSL 2 instead of Hyper-V“ ausgewählt. Docker Desktop ist für kleine Firmen kostenlos. Dein Mentor bestätigt die Lizenz.
2. Starte Docker Desktop und warte, bis dort „Engine running“ steht.
3. Öffne **Settings → Resources → WSL integration** (Einstellungen → Ressourcen → WSL-Integration). Schalte **Ubuntu** ein. Klick auf „Apply & restart“.
4. Prüfe im **Ubuntu**-Terminal:

   ```bash
   docker run --rm hello-world
   ```

   Du solltest „Hello from Docker!“ sehen.

Docker Desktop muss laufen, wann immer du mit der Datenbank arbeitest. Sagt ein Befehl, er könne den Docker-Daemon nicht erreichen, starte Docker Desktop.

## Schritt 4: VS Code

1. Installiere [VS Code](https://code.visualstudio.com/) auf Windows.
2. Öffne VS Code, geh zu den Erweiterungen (Extensions, linke Leiste) und installiere **WSL** (von Microsoft).
3. Später öffnest du im **Ubuntu**-Terminal einen Ordner mit `code .`. VS Code öffnet sich in Windows, arbeitet aber mit den Linux-Dateien. Unten links steht „WSL: Ubuntu“.

## Schritt 5: Werkzeuge in Ubuntu

Führe das im **Ubuntu**-Terminal aus, Block für Block.

**Basispakete:**

```bash
sudo apt update && sudo apt install -y git curl unzip build-essential
```

(Es fragt nach deinem Ubuntu-Passwort.)

**Sag Git, wer du bist** (echter Name und deine Firmen-E-Mail):

```bash
git config --global user.name "Dein Name"
git config --global user.email "du@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf input
```

**Bun** (führt unsere JavaScript- und TypeScript-Werkzeuge aus):

```bash
curl -fsSL https://bun.sh/install | bash
```

Schließe den Ubuntu-Tab und öffne einen neuen. Prüfe dann mit `bun --version`.

**Claude Code:**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Schließe das Terminal und öffne es neu, dann führe `claude --version` aus. Die Installationsbefehle für Bun und Claude Code ändern sich ab und zu. Wenn einer scheitert, öffne die offizielle Seite ([Claude Code Setup](https://docs.claude.com/en/docs/claude-code/setup), [bun.sh](https://bun.sh)) und nimm den Linux/WSL-Befehl von dort.

## Schritt 6: Mit GitHub verbinden

Wir nutzen einen SSH-Schlüssel (SSH key ★), damit GitHub deinen Rechner erkennt. Nimm in den Befehlen unten dieselbe E-Mail-Adresse wie bei deinem GitHub-Konto. Im **Ubuntu**-Terminal:

```bash
ssh-keygen -t ed25519 -C "du@example.com"
```

Drücke dreimal Enter (Standarddatei, vorerst keine Passphrase). Zeige dann den öffentlichen Schlüssel an:

```bash
cat ~/.ssh/id_ed25519.pub
```

Kopiere die ganze Zeile (sie beginnt mit `ssh-ed25519`). Auf GitHub: dein Avatar → **Settings → SSH and GPG keys → New SSH key** (Einstellungen → SSH- und GPG-Schlüssel → Neuer SSH-Schlüssel), einfügen, speichern. Teste:

```bash
ssh -T git@github.com
```

Beim ersten Mal fragt es „Are you sure you want to continue connecting?“ Tippe `yes`. Du solltest „Hi <dein-name>! You've successfully authenticated“ sehen.

## Schritt 7: Repo holen und bei Claude anmelden

1. Lege einen Projektordner **innerhalb von Linux** an, nicht unter `C:\`:

   ```bash
   mkdir -p ~/projects && cd ~/projects
   ```

2. Klone das Repo (die Adresse bekommst du von deinem Mentor):

   ```bash
   git clone git@github.com:ORG/REPO.git
   cd REPO
   code .
   ```

3. Starte Claude im VS-Code-Terminal (oder in Ubuntu):

   ```bash
   claude
   ```

   Beim ersten Start fragt es nach der Anmeldung. Es zeigt einen Link. Öffnet sich kein Browser, kopiere den Link in deinen Windows-Browser, melde dich an und füge den Code zurück ins Terminal ein.

4. Folge der README des Repos, um die App zu installieren und zu starten. Dein Mentor hilft dir bei diesem Teil.

**Goldene Regel:** Halte alle deine Projekte in `~/projects` innerhalb von Ubuntu. Arbeite nie unter `/mnt/c/...` (dein Windows-Laufwerk C:). Das ist sehr langsam und macht Werkzeuge kaputt.

## Erste Frage an Claude

Starte im Repo-Ordner `claude` und frag:

```
/how meldet sich ein Nutzer auf dieser Plattform an? Erkläre es in einfachem Deutsch, kurz.
```

Claude liest den Code und antwortet mit Dateinamen. Öffne eine der genannten Dateien in VS Code.

## Häufige Probleme

| Problem | Das kannst du versuchen |
| --- | --- |
| `wsl --install` meldet, Virtualisierung sei deaktiviert | Schalte die Virtualisierung (VT-x / AMD-V / SVM) im BIOS ein. Frag die IT oder deinen Mentor. |
| `wsl -l -v` zeigt VERSION 1 | `wsl --set-version Ubuntu 2` in PowerShell. |
| Das Ubuntu-Fenster schließt sich sofort | Führe `wsl` in PowerShell aus und lies die Fehlermeldung. Kopiere sie in Claude. |
| `docker: command not found` in Ubuntu | Docker Desktop läuft nicht, oder die WSL-Integration für Ubuntu ist aus (Schritt 3, Punkt 3). |
| `Cannot connect to the Docker daemon` | Starte Docker Desktop und warte auf „Engine running“. |
| `bun: command not found` / `claude: command not found` | Schließe den Ubuntu-Tab und öffne ihn neu. Klappt es immer noch nicht? Führe `echo $PATH` aus und frag Claude oder deinen Mentor. |
| `Permission denied (publickey)` bei GitHub | Der SSH-Schlüssel ist nicht auf GitHub, oder du hast ihn unvollständig kopiert. Wiederhole Schritt 6. |
| `port is already allocated` (5432) | Es läuft schon ein anderes Postgres. Führe `docker ps` aus, dann `docker stop <name>` für das alte. |
| Alles ist sehr langsam | Dein Projekt liegt unter `/mnt/c/`. Verschiebe es nach `~/projects`. Prüfe auch, ob Docker den ganzen Arbeitsspeicher belegt (Docker Desktop → Settings → Resources). |
| Seltsame `^M`- oder Zeilenende-Fehler (line endings) | Führe `git config --global core.autocrlf input` aus und klone das Repo noch einmal. |
| Die App läuft in Ubuntu, aber der Browser öffnet sie nicht | Nimm `http://localhost:PORT` im **Windows**-Browser. Klappt das nicht, nimm `http://127.0.0.1:PORT`. |

Wenn du länger als 15 Minuten feststeckst, kopiere die komplette Fehlermeldung in Claude und sag: „Ich bin Anfänger, nutze Windows mit WSL. Was bedeutet das, und was probiere ich als Erstes?“ Hilft das nicht, frag deinen Mentor.

## Fertig, wenn

- [ ] Du hast ein GitHub-Konto mit eingeschalteter Zwei-Faktor-Anmeldung, und du siehst unser Repo in der Organisation.
- [ ] `wsl -l -v` zeigt Ubuntu, VERSION 2.
- [ ] In Ubuntu funktionieren alle vier: `git --version`, `docker run --rm hello-world`, `bun --version`, `claude --version`.
- [ ] `ssh -T git@github.com` begrüßt dich mit deinem Namen.
- [ ] Das Repo ist in `~/projects` geklont und öffnet sich in VS Code mit „WSL: Ubuntu“ in der Ecke.
- [ ] Die App läuft und du kannst sie in deinem Browser öffnen.
- [ ] Du hast Claude eine Frage zum Repo gestellt und eine der genannten Dateien geöffnet.
- [ ] Du kannst ein Terminal öffnen, Ordner wechseln (`cd`), Dateien auflisten (`ls`) und anzeigen, wo du bist (`pwd`).
