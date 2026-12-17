# CLAUDE.md schreiben und pflegen

Eine gute Projektdatei beantwortet drei Fragen in einer neuen Sitzung. Wo beginnt die Aufgabe? Wie prüfe ich das Ergebnis? Was darf der Test auf keinen Fall berühren?

[Direkt zur kopierbaren Vorlage](../vorlagen/CLAUDE.md.example) · [Erste Bestandsaufnahme](erste-sitzung.md)

## Was gehört wohin?

| Ort | Inhalt |
|---|---|
| `CLAUDE.md` im Projektstamm | Gemeinsame, überprüfte Regeln. Einstiegspunkte, Arbeitsverzeichnis, schnelle Tests, Datenzugriffe und Abnahme. |
| `CLAUDE.local.md` | Persönliche Pfade und lokale Besonderheiten. In `.gitignore` aufnehmen. Keine Zugangsdaten eintragen. |
| `~/.claude/CLAUDE.md` | Persönliche Vorgaben für mehrere Projekte, etwa Sprache und Berichtsformat. |
| `.claude/rules/` | Fachregeln mit begrenztem Geltungsbereich, etwa nur für Browser-Tests. |
| README und Testhandbuch | Einrichtung, vollständige Befehlslisten, Fehlerdiagnose und Testprotokolle. |
| Issue oder Übergabe | Aktueller Branch, Zwischenstand, offene Entscheidung und nächster Schritt. |
| Test und CI | Regeln, deren Verletzung einen Lauf tatsächlich abbrechen muss. |

Eine Anweisung an Claude kann einen Dateizugriff nicht technisch blockieren. Dafür braucht es beispielsweise getrennte Berechtigungen und einen Teststarter, der ohne gültiges Testziel abbricht.

## Aus einer leeren Datei eine verlässliche Anleitung machen

1. Prüfe mit `/memory`, welche Anweisungen Claude schon kennt. Lies vorhandene Projektregeln, bevor du ergänzende Dateien anlegst. Bei einem neuen Projekt kann `/init` einen Entwurf erstellen. Prüfe ihn am Code.
2. Verfolge einen Benutzerweg und dokumentiere die kleinste hilfreiche Zuordnung. Beispiel für eine Webanwendung: Einstieg → Router → Ansicht → API → Datenspeicher. Notiere stabile Funktionsnamen und relative Dateipfade. Zeilennummern altern schnell.
3. Übernimm einen Testbefehl erst nach einem erfolgreichen isolierten Lauf. Notiere Verzeichnis, Voraussetzungen, erwarteten Exit-Code und mögliche Nebenwirkungen. Schreibe bei ungeprüften Befehlen ausdrücklich „ungeprüft“.
4. Verweise auf lange Dokumente mit Leseanlass, etwa „Bei Schemaänderungen zuerst den Abschnitt Migrationen in der README lesen“. Ein Import über `@README.md` lädt den Inhalt in den Kontext. Bei langen Handbüchern reicht oft der einfache Pfad.
5. Starte eine frische Sitzung und nutze die Gegenprobe unten. Entferne widersprüchliche Regeln und überholte Statusangaben.

## Beispiel für eine präzise Regel

| Zu vage | Überprüfbare Formulierung |
|---|---|
| „Sei vorsichtig mit Daten.“ | „Prüfe vor jedem Integrationstest Datenziel und Lauf-ID. Fehlt eines davon, brich vor dem Öffnen der Datenbank ab.“ |
| „Teste die Oberfläche.“ | „Vergleiche bei Filteränderungen die erwarteten IDs mit Kartenklick und Direktaufruf. Prüfe auch die leere Liste.“ |
| „Spare Tokens.“ | „Lies zuerst Einstiegspunkt und betroffenen Test. Gib beim ersten Fehler nur Ursache, Fundstelle und nächsten Prüfschritt aus.“ |
| „Alles dokumentieren.“ | „Ändert sich ein Startbefehl, aktualisiere das Testhandbuch im selben Commit. Halte den Sitzungsstand im Issue fest.“ |

## Fachentscheidungen gegen unbeabsichtigte Änderungen schützen

Notiere bei wiederkehrenden Fehlvorschlägen den Nutzerzweck, die Grenze und den Test. Beispiel für ein Projekt mit bewusst erlaubter Einzelkorrektur:

> Während der Erstellung darf ein einzelnes Dokument gelöscht und neu erzeugt werden. Der Schutz für das Leeren eines gesamten Bestands gilt nur für die Sammelaktion. Teste beide Wege getrennt mit synthetischen Daten.

Übernimm dieses Beispiel nur nach fachlicher Klärung. Lege längere Prüfanleitungen als [eigenen Skill](../skills/eigene-skills.md) ab. [Weitere Beispiele für UI-Entscheidungen](ui-entscheidungen.md)

## Aus einem Fehler eine dauerhafte Regel ableiten

„Vorsicht beim Löschen“ lässt Claude raten. Schreibe auf, was erhalten bleiben muss und wie sich das prüfen lässt. Ein Beispiel für eine Anwendung mit gemeinsam genutzten Einstellungen:

```markdown
- Beim Leeren eines Imports dürfen nur die importierten Datensätze und
  die ausdrücklich zugeordneten Metadaten entfallen. Unabhängige und
  unbekannte Einstellungen bleiben unverändert.
- Teste das mit einem zusätzlichen unbekannten Schlüssel. Vergleiche
  Schlüssel und Werte nach dem ersten und zweiten Leeren.
```

Prüfe auch benachbarte Funktionen, die denselben Zweck erfüllen. Vermerke Abweichungen als offene Befunde im Testbericht. Eine Regel in der CLAUDE.md beschreibt das gewünschte Verhalten. Ob alle vorhandenen Funktionen sie einhalten, zeigt erst der [gezielte Test](wartung.md#was-muss-nach-dem-leeren-erhalten-bleiben).

## Zwei kurze Regeln für datenreiche Oberflächen

```markdown
- Bildschirmwerte erst bei der Ausgabe formatieren. Sortierung und Summen
  verwenden fachlich passende Rohwerte. Bei Beträgen Vorzeichen und Währung
  prüfen. Export und Druckvorlagen getrennt abnehmen.
- Bei Speicherfehlern den Zustand der Datenbank unabhängig vom Formular
  prüfen. Eine verlorene Antwort kann auch nach erfolgreichem Commit auftreten.
```

Übernimm nur passende Regeln und verlinke im eigenen Projekt den jeweiligen Regressionstest. [Beispiel für Summen](formatierung.md) · [Beispiel für Speicherfehler](speicherfehler.md)

## Regeln auf passende Dateien begrenzen

Beispiel für `.claude/rules/browser-tests.md` in einem Projekt mit einem Ordner `tests/ui/`. Passe das Pfadmuster an die tatsächliche Struktur an.

```markdown
---
paths:
  - "tests/ui/**"
---

# Browser-Tests

- Verwende pro Testlauf frische, synthetische Daten.
- Vergleiche bei Listen die erwarteten IDs und prüfe auf Duplikate.
- Warte auf den sichtbaren Zielzustand. Verwende normale Klicks.
- Dokumentiere Browser, Fenstergröße, Zoom und aktives Farbschema.
```

Allgemeine Sicherheitsregeln bleiben in der Projektdatei. Dateibezogene Regeln können erst beim Arbeiten an passenden Dateien geladen werden.

## Gegenprobe in einer frischen Sitzung

```text
Lies die geltenden Projektanweisungen. Führe noch nichts aus.
Nenne für eine Änderung am Listenfilter die Einstiegspunkte, den kleinsten
belegten Test, seine Voraussetzungen und den Abbruchgrund bei fehlender
Isolation. Nenne die Fundstellen und kennzeichne Widersprüche.
Welche Information fehlt dir noch? Antworte in höchstens acht Zeilen.
```

Wenn die Antwort einen Rechnerpfad errät oder einen alten Test nennt, korrigiere die maßgebliche Stelle. Prüfe bei jeder wiederkehrenden Rückfrage, ob eine konkrete Regel, ein Test oder ein klarerer Dateiname das Problem besser löst.

[Anthropic zu Projektanweisungen und Speicher](https://code.claude.com/docs/en/memory) · [Befehle](https://code.claude.com/docs/en/commands) · [Sitzungen übergeben](sitzungen.md) · [Weitere Tipps](README.md)
