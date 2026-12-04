# 01 TypeScript (Woche 1–2)

**Ziel:** Du kannst TypeScript lesen und verstehst Typfehler (Type Errors). Du musst es nicht perfekt beherrschen. Claude schreibt den größten Teil des Codes, aber du musst sehen können, was er bedeutet.

## Warum Typen für dich wichtig sind

TypeScript ist JavaScript mit Etiketten auf den Daten: „das ist ein Text“, „das ist eine Zahl“, „das ist ein Kind mit Namen und Geburtsdatum“. Der Computer prüft die Etiketten, bevor die App läuft. Viele Fehler, die ein Agent macht, zeigen sich als Typfehler. Sie lesen zu können ist deshalb eine Kernfähigkeit.

## Schritt 1: JavaScript-Grundlagen (nur falls nötig)

Wenn dir Wörter wie Variable, Funktion (Function), Array und Objekt (Object) neu sind, nimm dir 3–4 Stunden für [javascript.info, Teil 1](https://javascript.info/first-steps). Lies die Kapitel zu Variablen, Datentypen, Funktionen, Objekten und Arrays. Den Rest kannst du überspringen. Die Seite ist auf Englisch. Wenn du etwas nicht verstehst, frag Claude: „Erkläre mir das auf Deutsch.“

Kurzer Test: Kannst du sagen, was hier ausgegeben wird?

```js
const kinder = [{ name: 'Mia', alter: 4 }, { name: 'Tom', alter: 7 }]
console.log(kinder.filter((k) => k.alter > 5).map((k) => k.name))
```

(Antwort: `['Tom']`. Wenn du unsicher bist, lass dir den Code von Claude Zeile für Zeile erklären.)

## Schritt 2: Total TypeScript, Beginner's TypeScript

Arbeite [Beginner's TypeScript](https://www.totaltypescript.com/tutorials/beginners-typescript) durch. Der Kurs ist kostenlos und interaktiv. Jede Übung hat eine kurze Erklärung, eine Aufgabe und eine Lösung. **Der Kurs ist auf Englisch.** Das ist okay: Die Sätze sind kurz, und Claude hilft dir beim Übersetzen und Erklären. Sag einfach: „Erkläre mir das auf Deutsch.“

Plan:

- **Woche 1:** die erste Hälfte der Übungen.
- **Woche 2:** die zweite Hälfte, plus die Praxisaufgabe unten.

Regeln beim Arbeiten:

- Probiere jede Übung 10 Minuten selbst, bevor du in die Lösung schaust.
- Wenn du eine Lösung nicht verstehst, frag Claude: „Erkläre mir diese TypeScript-Lösung in einfachem Deutsch. Was würde ohne den Typ schiefgehen?“
- Führe eine Datei `notes.md` mit 1–2 Sätzen pro Übung, in deinen eigenen Worten.

## Schritt 3: Praxis in unserem Repo

Such dir eine kleine Datei in unserem Repo aus (frag Claude: „Zeig mir eine kleine, einfache TypeScript-Datei in diesem Repo, die ein Anfänger lesen kann“). Dann:

1. Lass sie dir von Claude Zeile für Zeile erklären.
2. Finde drei Typen darin und sag, was jeder beschreibt.
3. Bitte Claude, **einen Typ absichtlich kaputt zu machen** (in einer Kopie der Datei) und dir die Fehlermeldung zu zeigen.
4. Lies die Fehlermeldung. Sag in einem Satz, was sie bedeutet.

Führe dann `bun run check` aus (unsere Typprüfung) und schau dir an, wie ein sauberer Lauf aussieht.

## Wörter, die du nach diesem Kapitel kennen solltest

Typ (Type), Schnittstelle (Interface), string (Text), number (Zahl), boolean (Wahrheitswert), Array (Liste), Objekt, Union (`'a' | 'b'`, „entweder … oder …“), optional (`?`), `null` / `undefined`, Generic (`Array<string>`), Typfehler (Type Error).

## Fertig, wenn

- [ ] Du hast die Übungen aus Beginner's TypeScript abgeschlossen.
- [ ] Deine `notes.md` hat zu jeder Übung einen Eintrag.
- [ ] Du hast deinem Mentor (oder Claude, so als wäre es dein Mentor) einen echten Typfehler aus unserem Repo erklärt.
