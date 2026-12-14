# Einen Tipp ergänzen

Ein guter Eintrag beantwortet eine Frage, die beim Arbeiten mit Claude tatsächlich auftritt. Verwende im Titel die Wörter, nach denen du später suchen würdest. „Projektwissen nach einem Sitzungswechsel behalten“ ist leichter wiederzufinden als „Memory-Tipp“.

1. Suche zuerst im passenden Verzeichnis nach dem Befehl, Projektnamen oder Problem. Ergänze einen vorhandenen Artikel, wenn er dieselbe Frage behandelt.
2. Lege neue Markdown-Dateien unter `tipps/`, `befehle/`, `plugins/`, `skills/` oder `werkzeuge/` an. Verwende kurze Dateinamen mit Kleinbuchstaben und Bindestrichen. Bei Befehlen eignet sich der Name ohne den führenden Schrägstrich.
3. Verlinke die Seite in der README ihres Bereichs. Von verwandten Artikeln genügt ein relativer Link zur maßgeblichen Anleitung.
4. Verlinke bei externen Projekten das Repository direkt im Artikel und ergänze es im [Repository-Verzeichnis](docs/repositories.md). Eine URL im Codeblock allein ist nicht anklickbar.
5. Prüfe Links und Befehle. Gib an, was du selbst getestet oder anhand einer Quelle geprüft hast. Für Rückmeldungen genügt ein [Issue](https://github.com/RichardSmetana/edualC/issues/new), für fertige Ergänzungen ein Pull Request.

## Kopiervorlage

```markdown
# Titel oder Befehlsname

Kurze Antwort auf das Problem und typischer Einsatzzweck.

## Vorgehen

Voraussetzungen, Eingabeort (Terminal oder Claude Code), konkrete Schritte
und ein beobachtbares Ergebnis. Bei einem Plugin auch die Installation nennen.

## Erfahrungsstand

Datum, gegebenenfalls Version und Plattform. Festhalten, welche Schritte
selbst getestet wurden oder auf welcher Dokumentation sie beruhen.

## Quellen und verwandte Tipps

Link zur Originaldokumentation und bei Bedarf zu einem verwandten Eintrag.
```

[Zur Sammlung](README.md)
