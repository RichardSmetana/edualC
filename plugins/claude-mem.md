# Claude-Mem – frühere Entscheidungen wiederfinden

Claude-Mem erfasst Arbeitsschritte über Hooks, also automatisch ausgelöste Aktionen in Claude Code. Ein zweiter Agent verdichtet die Beobachtungen. Eine spätere Sitzung erhält einen kurzen Überblick und kann Details gezielt nachladen. Das hilft etwa, wenn du nach zwei Wochen wissen willst, warum ein Reparaturversuch verworfen wurde.

## Installation in Claude Code

Prüfe zuerst die [Systemvoraussetzungen](https://github.com/thedotmack/claude-mem/blob/main/docs/public/introduction.mdx) für Node.js und Bun. Gib beide Zeilen einzeln in Claude Code ein und starte Claude Code anschließend neu.

```text
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

## Funktion über zwei Sitzungen prüfen

1. Öffne ein Testprojekt. Lass Claude eine vorhandene Funktion untersuchen und zwei Lösungswege vergleichen. Entscheide dich im Gespräch für einen Weg und nenne einen konkreten Grund.
2. Prüfe in der lokalen Webansicht von Claude-Mem, ob eine Beobachtung zu dieser Arbeit vorliegt.
3. Öffne eine neue Sitzung im selben Projekt und frage gezielt nach dem Grund.

> Suche im gespeicherten Projektverlauf nach der letzten Entscheidung zur Fehlerbehandlung. Welche Alternative haben wir verworfen und warum? Nenne die Fundstelle und prüfe, ob der aktuelle Code dazu passt.

Wenn die Antwort ausbleibt, prüfe zuerst die erfassten Beobachtungen und den Projektbezug. Ein Eintrag im Verlauf kann inzwischen durch einen neueren Commit überholt sein.

## Was gehört ins Repository?

Halte verbindliche Testbefehle und Projektregeln in `CLAUDE.md` fest. Eine lokal gespeicherte Beobachtung gelangt durch einen Git-Push allein nicht auf den zweiten Rechner. Berücksichtige bei sensiblen Projekten, welche Inhalte die Hooks erfassen und welches Modell sie zusammenfasst.

## Erfahrungsstand und Quellen

Am 14. Dezember 2026 mit der Projektdokumentation abgeglichen. Die Beispiele sind Vorschläge für den eigenen Test. Ein lokaler Installationstest steht aus.

[Claude-Mem](https://github.com/thedotmack/claude-mem) · [Installation und Funktionsweise](https://github.com/thedotmack/claude-mem/blob/main/docs/public/introduction.mdx) · [Vergleich mit Cavemem](../werkzeuge/cavemem.md)

[Zur Bereichsübersicht](README.md)
