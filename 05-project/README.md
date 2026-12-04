# 05 Projekt: Fall-Tracker (Woche 4–6)

**Ziel:** Du baust mit SvelteKit und Postgres eine kleine Web-App, mit Tests und CI, gemeinsam mit Claude. Dabei nutzt du alles aus den früheren Kapiteln.

**Wichtig:** Das ist ein **eigenes Sandbox-Projekt** (Sandbox = Spielwiese) in deinem eigenen GitHub-Repo, nicht in unserem echten Repo. Es nutzt **nur erfundene Daten**. Du kannst nichts Echtes kaputt machen.

## Was du baust

Ein Tracker für Kindergeld-Fälle:

- `households`: id, name, created_at
- `children`: id, household_id, first_name, birth_date
- `documents`: id, household_id, type (Geburtsurkunde, Mietvertrag, …), status (missing, received, approved), received_at

Seiten:

1. **Liste (List):** alle Haushalte, mit der Anzahl der Kinder und der Anzahl fehlender Dokumente.
2. **Detail:** ein Haushalt mit seinen Kindern und Dokumenten.
3. **Anlegen und Ändern (Add and edit):** Formulare, um einen Haushalt anzulegen, ein Kind hinzuzufügen und den Status eines Dokuments zu ändern.
4. **Dashboard:** Anzahl je Status und die Haushalte, die am längsten auf ein Dokument warten.

Eine kleine Berechnung: das geschätzte monatliche Kindergeld je Haushalt (Kinder × ein Satz). Der Satz steht in einer Tabelle, nicht im Code. Frag deinen Mentor nach dem aktuellen Betrag.

## Stack

SvelteKit mit Svelte 5 und TypeScript, Bun (in WSL), Postgres 17 in Docker, das Paket `postgres` mit **reinem SQL** (kein ORM), `bun test`, Playwright, GitHub Actions.

## Die sechs Schritte

| Schritt | Kapitel | Du lernst |
| --- | --- | --- |
| 1 | [Grundgerüst (Skeleton)](./step-1-skeleton.md) | Docker, Env-Dateien, wie App und Datenbank verbunden sind |
| 2 | [Schema](./step-2-schema.md) 👀 | Schlüssel, Constraints, Migrationen |
| 3 | [Daten lesen (Read)](./step-3-read.md) | SELECT, JOIN, GROUP BY, SvelteKit `load` |
| 4 | [Daten schreiben (Write)](./step-4-write.md) 👀 | INSERT/UPDATE, Validierung, Form Actions |
| 5 | [Sicherheit und Tempo (Safety and speed)](./step-5-safety-and-speed.md) | Transaktionen, Indizes, `EXPLAIN` |
| 6 | [Testen und ausliefern (Test and ship)](./step-6-test-and-ship.md) 👀 | Tests, CI, PR-Review |

👀 = Dein Mentor prüft hier deinen PR (30–45 Minuten).

## Der Ablauf für jeden Schritt

1. **Schreib die Aufgabe** im Vier-Teile-Format aus Kapitel 03 (Problem, erwartetes Ergebnis, Beispiel, „erst planen“).
2. **Lies Claudes Plan.** Ändere ihn, wenn nötig.
3. **Lass Claude umsetzen.** Lies den Diff.
4. **Erkläre es zurück** in einem Absatz, an Claude oder deinen Mentor. Wenn du es nicht kannst, lass dir von Claude so lange erklären, bis du es kannst.
5. **Starte es und prüfe selbst** im Browser und in `psql`.
6. **Ein PR pro Schritt**, zuerst als Entwurf (Draft), mit einer kurzen Beschreibung in deinen eigenen Worten.

## Die drei Prüfungen, die du immer selbst machst

Claude macht hier oft genug Fehler:

- **Parametrisierte Abfragen (Parameterized Queries).** Eingaben des Nutzers gehören als Parameter in die Abfrage (`sql\`... WHERE id = ${id}\``), niemals in den Text geklebt. Such im Diff nach zusammengesetzten Strings im SQL.
- **Regeln in der Datenbank.** Wichtige Regeln (nicht leer, gültiger Status, ein Kind braucht einen Haushalt) stehen im Schema, nicht nur im Formular.
- **Tests, die fehlschlagen können.** Mach den Code absichtlich kaputt und sieh zu, wie der Test rot wird.

## Regeln für dieses Projekt

- Nur erfundene Daten. Keine echten Namen, keine echten Dokumente.
- Alles in Git. Kleine Commits, ein PR pro Schritt.
- Wenn du länger als 30 Minuten feststeckst, frag deinen Mentor.
