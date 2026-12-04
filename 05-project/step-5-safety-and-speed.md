# Schritt 5: Sicherheit und Tempo (Safety and speed)

**Ziel:** Mach einen Schreibvorgang mit mehreren Schritten mit einer Transaktion sicher, mach eine Abfrage mit einem Index schnell und füge das Dashboard hinzu.

## Das musst du verstehen

- **Transaktion (Transaction) ★:** eine Gruppe von Änderungen, die entweder alle passieren oder keine. Beispiel: einen Haushalt und sein erstes Kind anlegen. Wenn das Einfügen des Kindes fehlschlägt, darf der Haushalt nicht übrig bleiben.
- **Index ★:** eine Struktur, mit der die Datenbank Zeilen findet, ohne die ganze Tabelle zu lesen. Er beschleunigt das Lesen und verlangsamt das Schreiben ein wenig.
- **`EXPLAIN` / `EXPLAIN ANALYZE`:** zeigt, wie die Datenbank eine Abfrage ausführt. „Seq Scan“ heißt, sie liest jede Zeile. „Index Scan“ heißt, sie nutzt einen Index.

## Teil A: Transaktion

```
Füge meinem fall-tracker-Projekt ein Formular "Haushalt mit Kindern anlegen" hinzu, das einen Haushalt und ein oder mehrere Kinder in EINER Transaktion anlegt, mit `sql.begin` aus dem postgres-Paket.
Wenn irgendein Insert eines Kindes fehlschlägt, darf nichts gespeichert werden.
Erst planen. Zeig mir danach, wie ich testen kann, dass der Rollback wirklich funktioniert.
```

Selbst prüfen:

1. Schick das Formular mit zwei Kindern ab, eins gültig und eins ungültig (Geburtsdatum in der Zukunft). Prüfe in `psql`: Es wurde kein Haushalt angelegt.
2. Lass Claude die Transaktion vorübergehend entfernen. Wiederhole den Test. Was bleibt in der Datenbank übrig? Bau die Transaktion wieder ein.

## Teil B: Index

```
Füge ein Skript hinzu, das 10.000 erfundene Haushalte mit Kindern und Dokumenten einfügt (ein eigener Befehl, nicht Teil des normalen Seeds).
Zeig mir dann `EXPLAIN ANALYZE` für die Abfrage "alle Dokumente mit Status 'missing' für einen bestimmten Haushalt", vor und nach dem Hinzufügen eines Index. Erst planen.
Erkläre die Ausgabe in einfachem Deutsch: Welche Zahlen sind wichtig?
```

Selbst prüfen:

1. Führe die Abfrage ohne Index aus. Notiere die Ausführungszeit und die Art des Scans.
2. Füge den Index in einer **neuen Migration** hinzu (`002_...sql`), nicht indem du `001` bearbeitest. Warum?
3. Führe sie noch einmal aus. Haben sich Scan-Art und Zeit geändert? Schreib einen Satz dazu.

## Teil C: Dashboard

```
Füge eine Seite "/dashboard" hinzu mit:
- der Anzahl der Dokumente je Status
- den 10 Haushalten, deren ältestes fehlendes Dokument am ältesten ist (nimm created_at oder das created_at des Haushalts)
- dem geschätzten monatlichen Kindergeld insgesamt, mit der neuesten Zeile der Tabelle rates
Eine Abfrage pro Block. Erst planen.
```

Selbst prüfen: Vergleiche jede Zahl mit einer Abfrage in `psql`. Bringt eine leere Datenbank die Seite zum Absturz?

## Fertig, wenn

- [ ] Der Rollback-Test zeigt ein leeres Ergebnis für das fehlgeschlagene Abschicken.
- [ ] Du kannst in einem Satz sagen, was der Index verändert hat (vorher und nachher).
- [ ] Die Zahlen im Dashboard stimmen mit deinen eigenen Abfragen überein.
