# 02 Git und GitHub (Woche 3, kurz)

**Ziel:** Du verstehst, wie Änderungen von einer Idee bis in die Produktion (Production) kommen, und du kannst einen Diff lesen. Fortgeschrittenes Git brauchst du nicht. Claude führt die meisten Git-Befehle aus. Du brauchst das Gesamtbild.

## Das Gesamtbild

- **Repository (Repo) ★:** der Projektordner mit der kompletten Änderungshistorie.
- **Commit ★:** ein gespeicherter Stand mit Nachricht. Die Historie ist eine Kette von Commits.
- **Zweig (Branch) ★:** deine eigene Linie von Commits. Du änderst dort etwas, ohne `main` anzufassen, die gemeinsame Version.
- **Pull Request (PR) ★:** die Anfrage, deinen Branch in `main` zu übernehmen. Andere prüfen ihn, und automatische Prüfungen laufen.
- **Diff ★:** die Liste der Änderungen: rot = entfernt, grün = hinzugefügt. **Diffs zu lesen ist deine wichtigste Fähigkeit.**
- **CI ★:** automatische Prüfungen, die bei jedem PR laufen (Typprüfung, Tests).
- **Zusammenführen (Merge) ★:** dein Branch wird Teil von `main`. Bei uns wird ein Merge in `main` in die Produktion ausgeliefert.

## Schritt 1: Learn Git Branching (ca. 1,5 Stunden)

Mach die ersten zwei Levels von [Learn Git Branching](https://learngitbranching.js.org): „Introduction Sequence“ und „Ramping Up“. Das ist ein visuelles Spiel. Du tippst einfache Git-Befehle und siehst, wie sich der Commit-Graph verändert. Die Seite ist auf Englisch, aber die Texte sind kurz. Bei Fragen hilft Claude: „Erkläre mir das auf Deutsch.“ Die fortgeschrittenen Levels überspringst du.

## Schritt 2: Einen echten Diff lesen (1 Stunde)

1. Führe im Repo `git log --oneline -10` aus und such dir einen aktuellen Commit aus.
2. Führe `git show <commit>` aus oder öffne den PR auf GitHub und klick auf „Files changed“.
3. Frag Claude: „Erkläre mir diesen Diff in einfachem Deutsch. Was wurde geändert und warum? Welche Zeilen sind am wichtigsten?“
4. Lies den Diff danach noch einmal selbst und schreib 3 Sätze dazu.

Mach das für drei verschiedene PRs: einen kleinen, einen Bugfix und ein neues Feature.

## Schritt 3: Dein erster PR (2 Stunden)

Mach eine kleine Änderung, die nichts kaputt machen kann, zum Beispiel einen Tippfehler in einem Dokument unter `docs/`.

1. Sag Claude: „Erstelle einen Branch, committe diese Änderung und öffne einen **Draft**-Pull-Request.“ Nimm immer zuerst einen **Entwurf (Draft)**.
2. Öffne den PR auf GitHub. Such den Tab „Files changed“. Lies deinen Diff.
3. Schau dir unten die Prüfungen (Checks) an. Welche sind gelaufen? Welche sind grün, welche rot? (Bei uns laufen für Draft-PRs keine CI-Prüfungen. Die CI läuft, wenn der PR als „ready“ markiert wird.)
4. Bitte deinen Mentor um einen Review-Kommentar. Beantworte ihn.

## Unsere Regeln

- Jeder PR braucht eine Ticket-Referenz im Titel oder im Branch-Namen. Dein Mentor sagt dir das Format.
- Ein Draft-PR kostet nichts. „Ready for review“ startet die komplette CI, die langsam ist und von allen geteilt wird.
- Benutze nie `--no-verify` und überspringe keine Prüfungen.
- Merge am Anfang nie selbst. Dein Mentor entscheidet.

## Fertig, wenn

- [ ] Du kannst Commit, Branch, Diff, PR und CI mit eigenen Worten erklären.
- [ ] Du hast einen Draft-PR geöffnet und kannst jede geänderte Zeile erklären.
- [ ] Du weißt, wo du siehst, ob die Prüfungen grün sind.
