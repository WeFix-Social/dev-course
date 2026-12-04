# Dev-Kurs: Arbeiten mit Code und dem Claude-Agenten

Ein Selbstlernkurs für Kolleginnen und Kollegen, die unsere Plattform kennen, aber keine Entwickler sind. Er bringt dir genug bei, um zu lesen, zu steuern und zu prüfen, was der Claude-Agent schreibt. Er macht dich nicht zum Vollzeit-Entwickler.

**Sprache:** Der Kurs ist auf Deutsch. Englische Fachbegriffe stehen in Klammern und im [Glossar](./glossary.md), weil du sie in Code, Docs und Fehlermeldungen brauchst. Wörter mit ★ sind im Glossar erklärt. Wenn etwas unklar ist, kopiere es in Claude und frag: „Erkläre mir das in einfachem Deutsch, mit einem Beispiel.“

## So funktioniert der Kurs

- **Erst Text.** Jedes Kapitel ist geschrieben und zum Mitmachen. Videos sind optionale Extras.
- **Jedes Kapitel endet mit etwas, das du selbst machst**, nicht mit einem Quiz.
- **Claude ist vom ersten Tag an dein Tutor.** Lass dir alles erklären. Es gibt keine dummen Fragen.
- **Du lernst, indem du Claudes Arbeit prüfst.** Im Projekt tippst du den meisten Code nicht selbst. Du liest ihn, erklärst ihn, startest ihn und machst ihn absichtlich kaputt.
- **Zeit:** etwa 5–6 Stunden pro Woche, 6 Wochen lang. Das Tempo ist flexibel.
- **Ein Mentor** (ein Entwickler aus dem Team) macht mit dir das Setup und prüft deine Arbeit an drei Stellen (unten mit 👀 markiert).

## Überblick

| Woche | Kapitel | Du erstellst |
| --- | --- | --- |
| Vorher | [00 Setup (Windows)](./00-setup.md) | Eine laufende Entwicklungsumgebung auf Windows |
| 1–2 | [01 TypeScript](./01-typescript.md) | Fertige Übungen, einen erklärten Typfehler |
| 3 | [02 Git und GitHub](./02-git-github.md) | Einen Entwurfs-Pull-Request, den du Zeile für Zeile erklären kannst |
| 3 | [03 Arbeiten mit dem Claude-Agenten](./03-working-with-claude.md) | Eine kleine Änderung, vom Ticket bis zum Merge |
| 4 | [04 Postgres-Grundlagen](./04-postgres.md) | Eine Produktfrage, beantwortet mit einer Abfrage |
| 4–6 | [05 Projekt: Fall-Tracker](./05-project/README.md) | Eine kleine Web-App mit Datenbank, Tests und CI |
| Danach | [06 Brücke zu unserem echten Repo](./06-bridge-to-our-repo.md) | Einen schriftlichen Vergleich |

Mentor: siehe [mentor-notes.md](./mentor-notes.md).

## Verwendete kostenlose Ressourcen

Die meisten Ressourcen sind auf Englisch. Claude kann dir beim Lesen helfen.

- [Total TypeScript: Beginner's TypeScript](https://www.totaltypescript.com/tutorials/beginners-typescript) (interaktiv, kostenlos)
- [javascript.info](https://javascript.info) (optionale JavaScript-Grundlagen, Text)
- [Learn Git Branching](https://learngitbranching.js.org) (visuelles Spiel)
- [Coddy PostgreSQL-Kurs](https://coddy.tech/landing/postgresql) (im Browser, im kostenlosen Tarif gibt es pro Tag nur ein paar Lektionen)
- [Offizielles Svelte-Tutorial](https://svelte.dev/tutorial) (interaktiv, kostenlos)
- Die [PostgreSQL-Doku](https://www.postgresql.org/docs/current/tutorial.html) und die [SvelteKit-Doku](https://svelte.dev/docs/kit) zum Nachschlagen

Prüfe jeden Link, bevor du anfängst. Seiten und Preise ändern sich.

## Die drei goldenen Gewohnheiten

1. **Lies den Diff.** Übernimm nie eine Änderung, die du nicht in einem Absatz erklären kannst.
2. **Prüfe selbst.** Starte die App. Sieh dir die Daten an. Grüne Tests allein reichen nicht.
3. **Mach es absichtlich kaputt.** Ein Test, der nie fehlschlägt, beweist nichts.

## Lizenz

Dieser Kurs steht unter der Lizenz [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de). Du darfst ihn teilen und verändern, auch kommerziell, wenn du WeFix-Social als Quelle nennst und Änderungen kenntlich machst. Der volle Text steht in [LICENSE](./LICENSE).
