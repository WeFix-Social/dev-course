# Schritt 6: Testen und ausliefern (Test and ship) 👀

**Ziel:** Schütze die App mit Tests, lass sie bei jedem PR automatisch laufen und merge mit einem Review.

## Das musst du verstehen

- **Unit-Test ★:** prüft ein kleines Stück Logik. Schnell. Beispiel: die Kindergeld-Berechnung.
- **End-to-End-Test (e2e) ★:** Ein Roboter-Browser klickt sich durch die echte App. Langsam, aber er testet alles zusammen. Playwright macht das.
- **CI ★ (Continuous Integration):** Die Prüfungen laufen bei jedem PR automatisch. Ein roter Check ist ein Stoppschild.
- **Ein guter Test schlägt fehl, wenn der Code falsch ist.** Ein Test, der nie fehlschlägt, ist nutzlos.

## Teil A: Unit-Test für die Berechnung

```
Verschiebe die Kindergeld-Berechnung in eine einfache Funktion in src/lib/kindergeld.ts: (childCount, rateCents) => monatliche Summe in Cent.
Füge Tests mit `bun test` hinzu: 0 Kinder, 1 Kind, 3 Kinder, negative Anzahl (soll einen Fehler werfen), Satz 0 (soll einen Fehler werfen).
Erst planen.
```

Selbst prüfen: Ändere die Formel absichtlich (zum Beispiel `+` statt `*`). Die Tests müssen rot werden. Ändere sie zurück.

## Teil B: Ein e2e-Test

```
Füge einen Playwright-Test für den Hauptablauf hinzu: "/" öffnen, einen Haushalt "Testfamilie" anlegen, ihn öffnen, ein Kind hinzufügen, den Status eines Dokuments ändern und prüfen, dass die Listenseite die richtigen Zahlen zeigt.
Der Test muss mit einer sauberen, gesäten Datenbank starten. Plane zuerst und sag mir, wie du ihn zuverlässig machst (keine festen Wartezeiten).
```

Selbst prüfen: Führe ihn einmal mit sichtbarem Browser aus (`--headed`) und sieh zu. Mach dann die App absichtlich kaputt (zum Beispiel einen Button umbenennen) und sieh, wie der Test mit einer klaren Meldung fehlschlägt.

## Teil C: CI mit GitHub Actions

```
Füge einen GitHub-Actions-Workflow .github/workflows/ci.yml hinzu, der bei jedem Pull Request läuft:
- einen Postgres-17-Service starten
- mit bun installieren, Migrationen ausführen, den Type-Check (`bun run check`), die Unit-Tests und den Playwright-Test ausführen
Erst planen. Erkläre jeden Abschnitt der Datei in einfachem Deutsch.
```

Selbst prüfen:

1. Öffne einen PR. Beobachte den Tab Actions. Finde, wo jeder Schritt steht.
2. Pushe einen Commit, der einen Test kaputt macht. Der Check muss rot werden. Lies das Log und finde die fehlgeschlagene Zeile.
3. Behebe es und sieh zu, wie er grün wird.

## Teil D: Review und Merge 👀

Deine PR-Beschreibung in eigenen Worten: Was die App macht, was du gelernt hast, wobei du unsicher bist. Dein Mentor prüft sie. Beantworte jeden Kommentar (klick nicht einfach auf „Resolve“).

## Abschlussfragen 👀

- Welcher Test würde es merken, wenn jemand die Berechnung kaputt macht? Zeig ihn mir.
- Was passiert in CI, wenn die Datenbank nicht startet?
- Wo in diesem Projekt werden Nutzereingaben validiert, und was ist die zweite Verteidigungslinie?
- Was würdest du als Nächstes tun, wenn das ein echtes Produkt wäre?

## Fertig, wenn

- [ ] Unit-Tests und der e2e-Test laufen lokal und in CI durch, und du hast jeden einmal absichtlich fehlschlagen sehen.
- [ ] Der PR ist geprüft und von deinem Mentor gemerged.
- [ ] Du kannst einem Kollegen die App und die PRs in 15 Minuten erklären.
