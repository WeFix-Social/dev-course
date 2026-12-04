# 03 Mit dem Claude-Agenten arbeiten (Woche 3–4, das Kernkapitel)

**Ziel:** Du gibst Claude gute Aufgaben, prüfst seine Arbeit richtig und weißt, wann du stehen bleibst und einen Menschen fragst.

## Der Ablauf (Loop)

Jede Aufgabe folgt denselben fünf Schritten.

1. **Beschreibe** das Problem und das Ergebnis, das du erwartest.
2. **Erst planen (Plan first).** Lass dir von Claude einen Plan zeigen, bevor er Code schreibt. Lies ihn. Ändere ihn, wenn er falsch ist.
3. **Claude umsetzen lassen** (Implement).
4. **Lies den Diff.** Lass dir alles erklären, was du nicht verstehst.
5. **Prüfe selbst:** starte die App, schau dir die Seite oder die Daten an, führe die Tests aus.

## Wie du fragst (eine gute Aufgabe)

Eine gute Aufgabe hat vier Teile:

```
Problem: Auf der Detailseite eines Haushalts ist die Zahl der „fehlenden Dokumente“ falsch, wenn ein Dokument den Status „approved“ hat.
Erwartet: Es werden nur Dokumente mit dem Status „missing“ gezählt.
Beispiel: Ein Haushalt mit 3 Dokumenten (1 missing, 1 received, 1 approved) zeigt 1, nicht 2.
Bitte zeig mir zuerst einen Plan. Ändere noch keinen Code.
```

Schlechte Aufgaben sind vage: „Repariere die Zahlen“ oder „Mach es besser“.

## Erst Plan, dann Code

Frag nach dem Plan und prüfe drei Dinge:

- Betrifft er nur die Dateien, die dazu passen?
- Enthält er einen Test oder eine Möglichkeit, das Ergebnis zu prüfen?
- Gibt es etwas im Plan, das du nicht verstehst? Frag nach.

Dann sag: „OK, setz den Plan um.“

## So prüfst du das Ergebnis

- **Lies den Diff.** Wurde etwas geändert, das du nicht erwartet hast? Zusätzliche Dateien? Gelöschter Code?
- **Starte die App.** Öffne die Seite. Klick den Fall durch. Probier eine falsche Eingabe.
- **Prüfe die Daten.** Schau dir die Zeilen in der Datenbank an (siehe Kapitel 04).
- **Führe die Tests aus.** Nimm `bun test <name>` für die Tests, die zu deiner Änderung gehören. Lass nicht alles laufen.
- **Mach es absichtlich kaputt.** Nimm die Korrektur zurück und schau, ob der Test rot wird. Ein Test, der grün bleibt, beweist nichts.

Unser Repo hat Helfer: `/how` (erklärt, wie etwas funktioniert, nur lesend), `/review` (ein Reviewer prüft deinen Diff) und der Skill `verify-app` (startet die App und bedient sie wie ein Nutzer). Dein Mentor zeigt sie dir.

## Wenn Claude falsch liegt (das passiert)

Typische Anzeichen: Er sagt „fertig“, aber nichts hat sich geändert. Er repariert den Test statt den Code. Er ändert viele unzusammenhängende Dateien. Er erfindet eine Funktion, die es nicht gibt.

Was du tust: Frag „Zeig mir die genauen Zeilen, wo das gemacht wird.“ Wenn es immer noch falsch aussieht, starte eine neue Sitzung (Session) mit einer klareren Aufgabe. Diskutiere nicht mit einer verwirrten Sitzung weiter.

## Stehen bleiben und einen Menschen fragen

Ändere diese Dinge nicht ohne Mentor. Lass dir von Claude alles erklären, aber ein Entwickler entscheidet:

- Login, Rollen, Berechtigungen (Auth, RLS ★)
- Datenbank-Migrationen ★ und Änderungen an bestehenden Spalten
- Berechnungen (Rechner, Kindergeld-Beträge)
- Alles, was echte Nutzerdaten berührt. **Füge nie echte personenbezogene Daten in eine Claude-Sitzung ein.** Echte Daten werden nur über unseren freigegebenen Worker gelesen (siehe die Repo-Regel `pii-requesty.md`).
- Dateien löschen
- Produktion (Deployments, Produktionsdatenbank)

## Unser Ablauf (kurz)

`/do` → Claude plant und baut → Draft-PR → Review → CI → `/shipit` → Produktion. Dein Mentor geht ihn einmal mit dir durch. Du musst jetzt nicht jeden Befehl lernen.

## Übung: dein erstes echtes Ticket

Dein Mentor sucht ein winziges Ticket aus, zum Beispiel eine Textänderung oder ein Label. Dann:

1. Schreib die Aufgabe im Vier-Teile-Format von oben.
2. Lass dir einen Plan zeigen. Lies ihn.
3. Lass Claude umsetzen. Lies den Diff und schreib eine Zusammenfassung in 3 Sätzen.
4. Starte die App und schau dir die Änderung an.
5. Öffne einen Draft-PR (Kapitel 02). Dein Mentor prüft ihn 👀.

## Fertig, wenn

- [ ] Ein winziges Ticket ist von deiner Aufgabenbeschreibung bis zu einem gemergten PR gekommen.
- [ ] Du kannst drei Situationen nennen, in denen du stehen bleibst und einen Menschen fragst.
- [ ] Du kannst die fünf Schritte des Ablaufs ohne Spicken beschreiben.
