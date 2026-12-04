# Schritt 2: Schema 👀

**Ziel:** Lege die drei Tabellen mit Schlüsseln und Constraints an und fülle sie mit erfundenen Daten. Lerne, warum die Datenbank schlechte Daten ablehnen muss.

## Das musst du verstehen

- **Migration ★:** eine nummerierte SQL-Datei, die die Struktur der Datenbank ändert (`001_init.sql`). Migrationen laufen der Reihe nach, jede genau einmal. So steht die Struktur versioniert in Git.
- **Enum (Aufzählungstyp):** eine Spalte, die nur eine feste Liste von Werten erlaubt (`missing`, `received`, `approved`).
- **Fremdschlüssel (Foreign Key) mit `ON DELETE`:** Was mit den Kindern passiert, wenn ein Haushalt gelöscht wird. `CASCADE` löscht sie mit. `RESTRICT` verhindert das Löschen. Du musst entscheiden, was passt, und sagen, warum.
- **Seed-Skript (Seed Script):** ein Skript, das erfundene Daten einfügt, damit du etwas zum Anschauen hast.

## Aufgabe für Claude

```
Füge meinem fall-tracker-Projekt ein Migrationssystem hinzu, mit reinen SQL-Dateien in db/migrations (001_init.sql, ...).
Ein kleines Skript (bun run migrate) führt jede Datei aus, die noch nicht gelaufen ist, und trägt sie in eine Tabelle schema_migrations ein.
001_init.sql legt an:
- households (id, name not null, created_at default now())
- children (id, household_id als Foreign Key, first_name not null, birth_date not null, Check, dass birth_date nicht in der Zukunft liegt)
- documents (id, household_id als Foreign Key, type, status als Enum missing/received/approved mit Default missing, received_at)
- rates (id, valid_from date, kindergeld_per_child_cents integer not null, check > 0)
Frag mich, ob ON DELETE für children und documents CASCADE oder RESTRICT sein soll, und erkläre den Unterschied, bevor du dich entscheidest.
Füge außerdem ein Seed-Skript (bun run seed) hinzu mit etwa 20 erfundenen Haushalten, 1–4 Kindern je Haushalt und einer Mischung aus Dokumentstatus.
Erst planen, noch kein Code.
```

## Selbst prüfen

1. Führe `bun run migrate` aus. Führe es ein zweites Mal aus: Es soll nichts passieren. Warum?
2. Führe in `psql` `\d children` aus. Finde den Foreign Key und die Check-Constraint.
3. **Versuche die Regeln zu brechen** mit reinem SQL und sieh zu, wie die Datenbank ablehnt:
   - ein Kind einfügen mit einer `household_id`, die es nicht gibt
   - ein Kind mit einem Geburtsdatum in der Zukunft einfügen
   - ein Dokument mit dem Status `banana` einfügen
4. Lösche einen Haushalt, der Kinder hat. Was passiert? Ist es das, was du wolltest?
5. Führe `bun run seed` aus, dann `select count(*) from households;`.

## Fragen, die dein Mentor beim Review stellt 👀

- Warum ist ein `CHECK` in der Datenbank besser, als nur im Formular zu prüfen?
- Was passiert mit den Kindern, wenn ein Haushalt gelöscht wird, und warum hast du dich so entschieden?
- Warum bearbeiten wir `001_init.sql` nie, nachdem es gelaufen ist, und was tun wir stattdessen?
- Wo werden Beträge gespeichert, und warum in Cent?

## Fertig, wenn

- [ ] Migrationen laufen einmal und werden aufgezeichnet.
- [ ] Du hast drei Constraint-Fehler absichtlich ausgelöst und kannst die Meldungen lesen.
- [ ] Die Seed-Daten sehen realistisch aus, sind aber klar erfunden.
- [ ] Das Mentor-Review des PRs ist erledigt.
