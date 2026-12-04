# Schritt 3: Daten lesen (Read)

**Ziel:** Eine Listenseite und eine Detailseite, die Daten aus der Datenbank zeigen, mit `JOIN` und `GROUP BY`.

## Erst lernen (1 Stunde)

Das [offizielle Svelte-Tutorial](https://svelte.dev/tutorial), „Basic SvelteKit“: Routing, Daten laden und Parameter. Konzentriere dich auf `load`-Funktionen und dynamische Routen wie `/households/[id]`.

## Das musst du verstehen

- **`load`-Funktion:** läuft auf dem Server, bevor die Seite erscheint. Sie gibt Daten zurück, die die Seite als `data` bekommt.
- **Dynamische Route (Dynamic Route):** `src/routes/households/[id]/+page.server.ts` bearbeitet `/households/42`. Die `42` ist `params.id`.
- **JOIN:** verbindet Zeilen aus zwei Tabellen (ein Kind und sein Haushalt).
- **GROUP BY + COUNT:** eine Zeile pro Gruppe, mit einer Anzahl. Zum Beispiel eine Zeile pro Haushalt mit der Anzahl der Kinder.
- **N+1-Problem:** eine Abfrage pro Zeile in einer Schleife. Das ist langsam. Ein JOIN oder eine gruppierte Abfrage ist besser.

## Aufgabe für Claude

```
Baue in meinem fall-tracker-Projekt zwei Seiten:
1. "/" listet alle Haushalte mit: Name, Anzahl der Kinder, Anzahl der Dokumente mit Status "missing". Nimm EINE SQL-Abfrage mit LEFT JOIN und GROUP BY, nicht eine Abfrage pro Haushalt.
2. "/households/[id]" zeigt einen Haushalt mit seinen Kindern (Name, Alter in Jahren) und seinen Dokumenten (type, status). Gib 404 zurück, wenn die id nicht existiert.
Nur Svelte-5-Runes. Alles SQL läuft über src/lib/server/db.ts und nutzt Parameter, niemals zusammengesetzte Strings.
Erst planen. Erkläre die SQL-Abfrage der Listenseite Zeile für Zeile in einfachem Deutsch.
```

## Selbst prüfen

1. Vergleiche die Listenseite mit der Datenbank. Such dir drei Haushalte aus und prüfe die Zahlen in `psql`.
2. **Randfälle (Edge Cases):** ein Haushalt ohne Kinder, ein Haushalt ohne Dokumente. Steht dort `0`, oder verschwindet der Haushalt? (Ein einfacher `JOIN` versteckt ihn. Ein `LEFT JOIN` behält ihn.)
3. Öffne `/households/999999`. Du solltest eine 404-Seite sehen.
4. Öffne `/households/abc`. Was passiert? Eine gute App antwortet mit einem klaren Fehler, nicht mit einem Absturz.
5. Such im Diff nach SQL, das mit `+` oder Backticks um Nutzereingaben gebaut ist.

## Frag Claude (Erklärungen)

- „Erkläre den Unterschied zwischen JOIN und LEFT JOIN an einem Beispiel mit Kindern und Haushalten.“
- „Was ist das N+1-Problem? Zeig mir, wo es in diesem Projekt auftreten könnte.“

## Fertig, wenn

- [ ] Beide Seiten zeigen richtige Daten, gegen `psql` geprüft.
- [ ] Haushalte ohne Kinder oder Dokumente erscheinen weiterhin.
- [ ] Du kannst die Listenabfrage in eigenen Worten erklären.
