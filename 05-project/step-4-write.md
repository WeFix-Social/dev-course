# Schritt 4: Daten schreiben (Write) 👀

**Ziel:** Formulare, die Daten anlegen und ändern, mit Validierung. In diesem Schritt ist Sicherheit am wichtigsten.

## Erst lernen (1 Stunde)

Das [offizielle Svelte-Tutorial](https://svelte.dev/tutorial), „Basic SvelteKit“: Form Actions. Lies außerdem die [SvelteKit-Seite zu Form Actions](https://svelte.dev/docs/kit/form-actions).

## Das musst du verstehen

- **Form Action:** eine Funktion in `+page.server.ts`, die ein abgeschicktes Formular bekommt. Sie prüft die Eingabe, schreibt in die Datenbank und gibt Erfolg oder Fehler zurück.
- **Validierung an der Grenze (Validation at the boundary):** Vertraue nie dem, was aus dem Browser kommt. Prüfe jedes Feld auf dem Server. Nimm dafür eine Schema-Bibliothek wie [zod](https://zod.dev) oder [valibot](https://valibot.dev), damit die Regeln nur einmal geschrieben sind.
- **SQL-Injection ★:** Ein Angreifer tippt SQL in ein Textfeld. Wenn die App Text in eine Abfrage klebt, kontrolliert der Angreifer deine Datenbank. **Parametrisierte Abfragen verhindern das.** Das ist die wichtigste Sicherheitsidee im Kurs.
- **Zwei Ebenen von Regeln:** Das Formular gibt freundliche Fehlermeldungen. Die Constraints der Datenbank (Schritt 2) sind das Sicherheitsnetz.

## Aufgabe für Claude

```
Füge meinem fall-tracker-Projekt hinzu:
1. Ein Formular auf "/", um einen Haushalt anzulegen (name, 2–100 Zeichen).
2. Ein Formular auf "/households/[id]", um ein Kind hinzuzufügen (first_name, birth_date, nicht in der Zukunft).
3. Ein Formular, um den Status eines Dokuments zu ändern.
Nimm SvelteKit Form Actions und validiere auf dem Server mit zod. Bei ungültiger Eingabe zeige den Fehler neben dem Feld und schreibe nichts. Alles SQL nutzt Parameter.
Erst planen. Erkläre danach, wie dein Code vor SQL-Injection schützt, und zeig mir die genaue Zeile.
```

## Selbst prüfen

1. Schick gültige Daten ab. Prüfe die neue Zeile in `psql`.
2. Schick ungültige Daten ab (leerer Name, 500 Zeichen, ein Geburtsdatum in der Zukunft). Du solltest einen Fehler sehen, und die Datenbank darf keine neue Zeile haben.
3. **Greife deine eigene App an:** Tippe `Robert'); DROP TABLE children;--` als Namen eines Haushalts ein. Der Name sollte als normaler Text gespeichert werden, und die Tabelle muss noch existieren. Lass dir von Claude erklären, warum das funktioniert hat.
4. Schalte die Server-Validierung kurz aus (lass Claude sie auskommentieren). Stoppt die Constraint der Datenbank die schlechten Daten trotzdem? Mach es wieder rückgängig.
5. Prüfe den Diff auf zusammengesetzte Strings im SQL.

## Fragen, die dein Mentor beim Review stellt 👀

- Wo genau wird Nutzereingabe zu SQL, und warum ist das sicher?
- Was passiert, wenn die Formularprüfung übersprungen wird? Welche Ebene fängt es ab?
- Was sieht der Nutzer, wenn die Datenbank etwas ablehnt?
- Was passiert, wenn zwei Leute gleichzeitig dasselbe Formular abschicken?

## Fertig, wenn

- [ ] Alle drei Formulare funktionieren, mit Fehlern bei ungültiger Eingabe.
- [ ] Der Injection-Test hat nichts Schädliches getan, und du kannst erklären, warum.
- [ ] Das Mentor-Review des PRs ist erledigt.
