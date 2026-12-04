# 04 Postgres-Grundlagen (Woche 4, Light-Version)

**Ziel:** Du liest und schreibst einfaches SQL ★, verstehst, wie Tabellen zusammenhängen, und beantwortest eine Frage mit einer Abfrage (Query). Du brauchst SQL im Projekt, also halte dieses Kapitel kurz.

## Schritt 1: SQL-Grundlagen (ca. 4 Stunden)

Wähle eines:

- [Coddy PostgreSQL-Kurs](https://coddy.tech/landing/postgresql): im Browser, die kostenlose Stufe erlaubt ein paar Lektionen pro Tag. Mach den ersten Abschnitt (einfache Abfragen) und die Lektionen zu Joins. Der Kurs ist auf Englisch.
- [freeCodeCamp PostgreSQL-Tutorial](https://classcentral.com/course/freecodecamp-postgresql-tutorial-for-beginners-261153): kostenloser Videokurs, auf Englisch, mit englischen Untertiteln.

Bei Verständnisproblemen hilft Claude: „Erkläre mir das auf Deutsch.“

Was du brauchst: `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, `JOIN`, `GROUP BY` mit `COUNT`, `INSERT`, `UPDATE`, `DELETE`.

## Schritt 2: Die Ideen hinter der Syntax

- **Tabelle (Table):** Zeilen und Spalten. Eine Zeile ist eine Sache (ein Kind).
- **Primärschlüssel (Primary Key) ★:** eine Spalte, die jede Zeile eindeutig macht (`id`).
- **Fremdschlüssel (Foreign Key) ★:** eine Spalte, die auf eine andere Tabelle zeigt. `children.household_id` zeigt auf `households.id`. Die Datenbank lehnt ein Kind ab, das auf einen Haushalt zeigt, den es nicht gibt.
- **Regel (Constraint):** eine Regel, die die Datenbank erzwingt (`NOT NULL`, `CHECK`, `UNIQUE`). Die Datenbank ist die letzte Wache. Sie schützt die Daten, auch wenn die App einen Fehler hat.
- **Index:** wie das Stichwortverzeichnis eines Buchs. Er macht das Suchen schnell.
- **Transaktion (Transaction):** mehrere Änderungen, die alle gelingen oder alle scheitern.

## Schritt 3: Üben mit Claude, nur mit lokalen Daten

Bitte einen Entwickler um eine lokale Datenbank mit Fake-Daten (das Repo hat ein lokales Setup). **Verbinde dich in diesem Kapitel nie mit der Produktion und füge nie echte Nutzerdaten in Claude ein.**

Dann:

1. Frag Claude: „Liste die Tabellen in dieser Datenbank auf und erkläre jede in einem Satz.“ Lies die Antwort und prüfe sie dann mit `\dt` und `\d table_name` in `psql`.
2. Such dir eine Produktfrage aus, zum Beispiel „Wie viele Accounts wurden pro Monat angelegt?“ Schreib die Abfrage zuerst selbst. Lass dir dann Claudes Version geben und vergleiche.
3. Führe beide aus. Kommt dasselbe heraus? Wenn nicht, finde heraus, warum.

Kleines Glossar für `psql`: `\dt` listet Tabellen, `\d name` beschreibt eine Tabelle, `\q` beendet.

## Sicherheitsregeln

- `SELECT` ist sicher. `UPDATE`, `DELETE`, `DROP` sind es nicht. Mit lokalen Fake-Daten darfst du experimentieren. Überall sonst fragst du vorher.
- Schreib bei `UPDATE` oder `DELETE` immer ein `WHERE`. Ohne `WHERE` betrifft die Änderung jede Zeile.

## Fertig, wenn

- [ ] Du hast eine echte Produktfrage mit einer Abfrage beantwortet, die du erklären kannst.
- [ ] Du kannst sagen, was ein Fremdschlüssel tut und was passiert, wenn du eine Zeile löschst, auf die eine andere zeigt.
- [ ] Du weißt, welche Befehle sicher sind und welche nicht.
