# Glossary (English → German)

Words marked ★ in the chapters are explained here.

| Word | Deutsch | Short explanation |
| --- | --- | --- |
| WSL | Windows-Subsystem für Linux | Linux, das innerhalb von Windows läuft. Unsere Werkzeuge laufen dort am besten. |
| Docker, container | Docker, Container | Ein kleiner, abgeschotteter Rechner im Rechner. Wir nutzen ihn für die Datenbank. |
| Repository (repo) | Repository, Projektordner | Der Projektordner mit der kompletten Änderungshistorie. |
| Commit | Commit | Ein gespeicherter Stand mit Nachricht. |
| Branch | Branch, Zweig | Eine eigene Linie von Änderungen, getrennt vom gemeinsamen `main`. |
| Pull request (PR) | Pull Request | Die Anfrage, einen Branch in `main` zu übernehmen. Andere prüfen ihn. |
| Draft PR | Entwurfs-PR | Ein PR, der noch nicht zur Prüfung freigegeben ist. Bei uns läuft dafür kein CI. |
| Diff | Diff, Änderungsvergleich | Zeigt, was sich geändert hat: rot entfernt, grün hinzugefügt. |
| Merge | Merge, Zusammenführen | Der Branch wird Teil von `main`. Bei uns geht `main` in Produktion. |
| CI | CI, automatische Prüfung | Prüfungen (Typen, Tests), die bei jedem PR automatisch laufen. |
| Production | Produktion | Die echte, live laufende App mit echten Nutzerdaten. |
| Environment file (`.env`) | Umgebungsdatei | Einstellungen und Geheimnisse. Wird nie in Git eingecheckt. |
| Type, type error | Typ, Typfehler | Die Beschreibung, welche Art von Daten etwas ist. Ein Typfehler zeigt eine Unstimmigkeit. |
| SQL | SQL | Die Sprache für Datenbanken. |
| Table, row, column | Tabelle, Zeile, Spalte | Die Grundbausteine einer Datenbank. |
| Primary key | Primärschlüssel | Die Spalte, die jede Zeile eindeutig macht (`id`). |
| Foreign key | Fremdschlüssel | Eine Spalte, die auf eine Zeile einer anderen Tabelle zeigt. |
| Constraint | Constraint, Regel | Eine Regel, die die Datenbank erzwingt (`NOT NULL`, `CHECK`, `UNIQUE`). |
| Index | Index | Beschleunigt das Finden von Zeilen, wie ein Stichwortverzeichnis. |
| Transaction | Transaktion | Mehrere Änderungen, die entweder alle oder gar nicht passieren. |
| Migration | Migration | Eine nummerierte Datei, die die Datenbankstruktur ändert. |
| RLS (row level security) | Zeilenbasierte Zugriffsregeln | Die Datenbank entscheidet je Zeile, wer sie sehen darf. |
| SQL injection | SQL-Injection | Ein Angriff, bei dem Text in ein Formular als SQL ausgeführt wird. Parametrisierte Abfragen verhindern ihn. |
| Parameterized query | Parametrisierte Abfrage | Eingaben werden getrennt vom SQL-Text übergeben, nie hineingeklebt. |
| Validation | Validierung | Eingaben auf dem Server prüfen, bevor man ihnen vertraut. |
| Form action | Form Action | SvelteKit-Funktion auf dem Server, die ein abgeschicktes Formular verarbeitet. |
| `load` function | `load`-Funktion | Läuft auf dem Server und liefert einer Seite ihre Daten. |
| Unit test | Unit-Test | Prüft ein kleines Stück Logik, schnell. |
| End-to-end test (e2e) | End-to-End-Test | Ein Roboter-Browser klickt sich durch die echte App. |
| Rune (`$state`, `$props`) | Rune | Die Schreibweise in Svelte 5 für Zustand und Eigenschaften. |
| Agent | Agent | Claude, das selbstständig Code liest, schreibt und ausführt. |
| Plan first | Erst planen | Claude zuerst einen Plan zeigen lassen, bevor Code geändert wird. |
