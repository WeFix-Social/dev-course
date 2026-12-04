# 06 Brücke zu unserem echten Repo (1 Tag)

**Ziel:** Du siehst, wie unsere echte App die Probleme löst, die du in der Sandbox gelöst hast. Das ist eine geführte Lese-Tour. Du änderst nichts.

Nutze für jede Frage `/how` im echten Repo. Es liest den Code und antwortet mit Dateinamen. Öffne die genannten Dateien immer selbst.

## Der Vergleich

| Thema | Dein Fall-Tracker | Unser echtes Repo | Frag Claude |
| --- | --- | --- | --- |
| Datenbankzugriff (Database access) | Reines SQL mit `postgres` | Prisma 8, an die Rolle des Nutzers gebunden | „Zeig mir eine Server-Funktion, die aus der Datenbank liest, und erkläre ihr erstes Argument.“ |
| Wer sieht welche Zeile | Niemand, kein Login | RLS ★-Regeln in der Datenbank | „Erkläre RLS mit einer Beispiel-Policy aus diesem Repo.“ |
| Formulare und Daten laden | SvelteKit Form Actions und `load` | Remote Functions | „Was ist eine Remote Function, und wo gibt es eine für den Haushalt?“ |
| Migrationen (Migrations) | Handgeschriebene `001_init.sql` | Über einen festen Prozess erzeugt, nie von Hand angelegt | „Lies `.claude/rules/migrations.md` und fasse es in 5 Zeilen zusammen.“ |
| Tests | Ein Unit-Test, ein E2E-Test | Viele, dazu eine echte lokale Datenbank | „Welche Arten von Tests gibt es hier und wann wird welche benutzt?“ |
| CI | Ein GitHub-Workflow | Unser eigenes CI-System, mit Regeln für Drafts | „Fasse zusammen, was bei einem PR in diesem Repo läuft.“ |
| Regeln für Agenten | Keine | `AGENTS.md` und `.claude/rules/` | „Welche drei Regeln hätten mein Sandbox-Projekt geschützt?“ |

## Zusammenfassung schreiben

Schreib eine Seite in deinen eigenen Worten:

1. Drei Dinge, die genauso funktionieren wie in deinem Projekt.
2. Drei Dinge, die anders sind, und deine Vermutung, warum.
3. Eine Sache, die du noch nicht verstehst.

Teile sie mit deinem Mentor. Sie ist das Ende des Kurses und der Start deines ersten echten Tickets.

## Fertig, wenn

- [ ] Du hast zu jeder Zeile der Tabelle mindestens eine Datei gelesen.
- [ ] Deine Zusammenfassung ist fertig und mit deinem Mentor besprochen.
