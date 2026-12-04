# Glossar (Deutsch → English)

Wörter mit ★ in den Kapiteln sind hier erklärt. Die englischen Begriffe brauchst du, weil sie in Code, Docs und Fehlermeldungen vorkommen.

## Arbeitsumgebung

| Begriff | English | Erklärung |
| --- | --- | --- |
| Windows-Subsystem für Linux (WSL) | WSL (Windows Subsystem for Linux) | Linux, das innerhalb von Windows läuft. Unsere Werkzeuge laufen dort am besten. |
| Container | container | Ein kleiner, abgeschotteter Rechner im Rechner. Wir nutzen ihn für die Datenbank. |
| Docker | Docker | Das Programm, das Container startet und verwaltet. |
| Umgebungsdatei | environment file (`.env`) | Einstellungen und Geheimnisse. Wird nie in Git eingecheckt. |
| SSH-Schlüssel | SSH key | Ein Schlüsselpaar, mit dem GitHub deinen Rechner erkennt, ohne dass du ein Passwort tippst. |
| Agent | agent | Claude, das selbstständig Code liest, schreibt und ausführt. |
| Erst planen | plan first | Claude zuerst einen Plan zeigen lassen, bevor Code geändert wird. |
| Produktion | production | Die echte, live laufende App mit echten Nutzerdaten. |

## Git und GitHub

| Begriff | English | Erklärung |
| --- | --- | --- |
| Repository, Projektordner | repository (repo) | Der Projektordner mit der kompletten Änderungshistorie. |
| Commit | commit | Ein gespeicherter Stand mit Nachricht. |
| Zweig | branch | Eine eigene Linie von Änderungen, getrennt vom gemeinsamen `main`. |
| Pull Request (PR) | pull request (PR) | Die Anfrage, einen Branch in `main` zu übernehmen. Andere prüfen ihn. |
| Entwurfs-PR | draft PR | Ein PR, der noch nicht zur Prüfung freigegeben ist. Bei uns läuft dafür kein CI. |
| Diff, Änderungsvergleich | diff | Zeigt, was sich geändert hat: rot entfernt, grün hinzugefügt. |
| Zusammenführen | merge | Der Branch wird Teil von `main`. Bei uns geht `main` in Produktion. |
| Automatische Prüfung | CI (continuous integration) | Prüfungen (Typen, Tests), die bei jedem PR automatisch laufen. |

## TypeScript und Svelte

| Begriff | English | Erklärung |
| --- | --- | --- |
| Typ, Typfehler | type, type error | Die Beschreibung, welche Art von Daten etwas ist. Ein Typfehler zeigt eine Unstimmigkeit. |
| Rune | rune (`$state`, `$props`) | Die Schreibweise in Svelte 5 für Zustand und Eigenschaften. |
| `load`-Funktion | `load` function | Läuft auf dem Server und liefert einer Seite ihre Daten. |
| Form Action | form action | SvelteKit-Funktion auf dem Server, die ein abgeschicktes Formular verarbeitet. |
| Validierung | validation | Eingaben auf dem Server prüfen, bevor man ihnen vertraut. |

## Datenbank

| Begriff | English | Erklärung |
| --- | --- | --- |
| SQL | SQL | Die Sprache für Datenbanken. |
| Tabelle, Zeile, Spalte | table, row, column | Die Grundbausteine einer Datenbank. |
| Primärschlüssel | primary key | Die Spalte, die jede Zeile eindeutig macht (`id`). |
| Fremdschlüssel | foreign key | Eine Spalte, die auf eine Zeile einer anderen Tabelle zeigt. |
| Regel in der Datenbank | constraint | Eine Regel, die die Datenbank erzwingt (`NOT NULL`, `CHECK`, `UNIQUE`). |
| Index | index | Beschleunigt das Finden von Zeilen, wie ein Stichwortverzeichnis. |
| Transaktion | transaction | Mehrere Änderungen, die entweder alle oder gar nicht passieren. |
| Migration | migration | Eine nummerierte Datei, die die Datenbankstruktur ändert. |
| Zeilenbasierte Zugriffsregeln | RLS (row level security) | Die Datenbank entscheidet je Zeile, wer sie sehen darf. |
| SQL-Injection | SQL injection | Ein Angriff, bei dem Text in ein Formular als SQL ausgeführt wird. Parametrisierte Abfragen verhindern ihn. |
| Parametrisierte Abfrage | parameterized query | Eingaben werden getrennt vom SQL-Text übergeben, nie hineingeklebt. |

## Tests

| Begriff | English | Erklärung |
| --- | --- | --- |
| Unit-Test | unit test | Prüft ein kleines Stück Logik, schnell. |
| End-to-End-Test | end-to-end test (e2e) | Ein Roboter-Browser klickt sich durch die echte App. |
