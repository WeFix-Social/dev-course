# Schritt 1: Grundgerüst (Skeleton)

**Ziel:** Eine SvelteKit-App, die mit einer Postgres-Datenbank in Docker spricht. Die erste Seite zeigt die Uhrzeit aus der Datenbank.

## Erst lernen (30 Minuten)

Mach den ersten Teil des [offiziellen Svelte-Tutorials](https://svelte.dev/tutorial) („Basic Svelte“: Einführung und Reaktivität). Prüfe, dass es Runes wie `$state` benutzt. Das ist der einzige Stil, den wir verwenden.

## Das musst du verstehen

- **Docker-Container (Container) ★:** ein kleiner, abgeschotteter Rechner, der die Datenbank ausführt. Starten und Stoppen geht mit `docker compose up -d` und `docker compose down`.
- **Umgebungsdatei (Environment File, `.env`) ★:** Einstellungen wie die Adresse der Datenbank. Sie wird nie in Git eingecheckt, weil sie Geheimnisse enthalten kann. Wir checken eine `.env.example` mit erfundenen Werten ein.
- **Server-Code und Browser-Code:** In SvelteKit laufen Dateien mit dem Namen `+page.server.ts` nur auf dem Server. Dort steht der Datenbank-Code. Der Browser sieht ihn nie.

## Aufgabe für Claude

Kopiere das und passe es an:

```
Ich bin Anfänger und will eine kleine Tracker-App mit SvelteKit (Svelte 5, TypeScript, Bun) und Postgres 17 in Docker bauen.
Lege in meinem Ubuntu-Home einen neuen Projektordner "fall-tracker" an mit:
- einer SvelteKit-App (nimm `bunx sv create`, TypeScript, Playwright, kein ORM)
- einer docker-compose.yml mit Postgres 17, einem benannten Volume, Port 5432
- einer .env.example und einer .gitignore, die .env ausschließt
- dem npm-Paket `postgres` und einer src/lib/server/db.ts, die DATABASE_URL liest
- einer Startseite, deren Server-load-Funktion `select now()` ausführt und das Ergebnis anzeigt
Zeig mir zuerst einen Plan und erkläre jede Datei in einem Satz. Schreib noch keinen Code.
```

## Selbst prüfen

1. Starte die Datenbank: `docker compose up -d`. Dann zeigt `docker ps` einen Postgres-Container.
2. Kopiere `.env.example` nach `.env` und starte die App (`bun run dev`).
3. Öffne die Seite. Sie zeigt die Zeit aus der Datenbank.
4. **Mach es kaputt:** Stoppe die Datenbank (`docker compose down`) und lade die Seite neu. Was passiert? Starte sie wieder.
5. Öffne `psql` im Container: `docker compose exec db psql -U postgres`. Führe `select now();` aus. Gleiche Antwort?

## In Git ablegen

Lege ein GitHub-Repo an (dein Mentor sagt dir, wo). Pushe und öffne einen ersten PR. Lass ihn Entwurf (Draft), bis du zufrieden bist.

## Fertig, wenn

- [ ] Die Seite zeigt die Zeit aus der Datenbank.
- [ ] Du kannst sagen, welche Datei die Datenbank-Adresse liest und warum `.env` nicht in Git ist.
- [ ] Du hast den Fehler gesehen, wenn die Datenbank aus ist, und kannst ihn erklären.

## Frag Claude (Erklärungen)

- „Was ist der Unterschied zwischen `+page.svelte` und `+page.server.ts`?“
- „Was macht `docker compose up -d`, Wort für Wort?“
