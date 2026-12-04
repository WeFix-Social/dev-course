# Mentor-Notizen

Für die Entwicklerin oder den Entwickler, die oder der die Lernenden begleitet. Insgesamt etwa 4–5 Stunden über sechs Wochen.

## Deine Aufgaben

| Wann | Was | Zeit |
| --- | --- | --- |
| Vor Woche 1 | [00 Setup](./00-setup.md) gemeinsam machen. Lernende in GitHub aufnehmen. Die genauen Installationsbefehle mitgeben (sie ändern sich) | halber Tag |
| Woche 3 | Ein winziges Ticket für Kapitel 03 aussuchen. Den Entwurfs-PR (Draft PR) prüfen | 45 Min. |
| Projekt Schritt 2 👀 | Schema-PR prüfen. Die Prüffragen stellen | 30–45 Min. |
| Projekt Schritt 4 👀 | PR mit den Schreibzugriffen prüfen. Injection-Test und Validierung kontrollieren | 30–45 Min. |
| Projekt Schritt 6 👀 | Abschlussprüfung und Merge | 45 Min. |
| Wöchentlich | 30 Minuten Check-in. Was hast du gelernt, wo hängst du? | 30 Min. × 6 |
| Danach | Den Vergleich aus Kapitel 06 besprechen und das erste echte Ticket aussuchen | 30 Min. |

## Bevor du startest

- Geh Projekt-Schritt 1 selbst auf einem Windows-Rechner durch, wenn möglich. WSL, Docker und Bun sind die Stellen, an denen Probleme auftreten. Korrigiere die Anleitung in diesem Ordner.
- Prüfe, ob alle externen Links noch funktionieren und ob das Svelte-Tutorial Runes (runes) verwendet.
- Such den aktuellen Kindergeld-Betrag für die `rates`-Testdaten (Seed) heraus.
- Lege das Sandbox-Repo an (am besten ein Repo in der Organisation) und gib den Lernenden Schreibrechte. Gib keinen Zugriff auf Produktionssysteme, Vault oder echte Daten.

## Worauf du bei Reviews achtest

- Können sie den Diff in eigenen Worten erklären? Das ist wichtiger als perfekter Code.
- SQL immer parametrisiert (parameterized). Regeln (Constraints) im Schema. Tests, die fehlschlagen können.
- Claude hat „den Test statt den Code repariert“: Lass dir die genauen Zeilen zeigen.
- Kleine PRs. Ein Schritt pro PR.

## Sicherheit

- Nur erfundene Daten. Echte Nutzerdaten gehören nie in eine Claude-Sitzung (siehe `.claude/rules/pii-requesty.md`).
- Die Lernenden arbeiten bis Kapitel 06 nur im Sandbox-Repo. Echte Tickets beginnen damit, dass du das Ticket aussuchst und den PR prüfst.

## Frei anpassbar

- Wenn jemand schon JavaScript kann, überspring den ersten Teil von Kapitel 01.
- Wenn Kapitel 05 schnell geht, füg einen Extra-Schritt hinzu: Login mit Passwort-Hash oder ein CSV-Export.
- Wenn es langsam geht, lass Schritt 5 Teil B (Index) weg und behalte die Transaktion.
