# Lange Aufgaben steuern und Sitzungen übergeben

Beginne mit einem einzelnen prüfbaren Ergebnis. Ein Auftrag wie „Verbessere die ganze Anwendung“ verbindet zu viele Entscheidungen. „Die gefilterte Liste muss die gezählten Vorgänge zeigen“ lässt sich direkt testen.

## Ein Auftrag in sechs Zeilen

```text
Ziel: Nach dem Klick auf eine Kennzahl sehe ich genau die gezählten Einträge.
Ausgangslage: Suche und Zeitraum aus der letzten Ansicht sind noch aktiv.
Umfang: Ändere nur Filterübergabe, zugehörige Tests und Dokumentation.
Grenzen: Nutze die isolierte Testkopie. Keine produktiven Daten oder Dienste.
Abnahme: Prüfe IDs, leere Liste, Direktaufruf, Zurück und die normale Route.
Abschluss: Zeige Diff-Umfang, Testlauf, offene Punkte und Git-Stand.
```

Bei einer unklaren Architektur zuerst nur die Zuordnung von Dateien, Risiken und möglichen Lösungen anfordern. Bei einem klaren Fehler darf Claude die vereinbarte Korrektur samt Gegenprobe in einem Durchgang erledigen. Ein neues Freigabegespräch lohnt sich vor allem, wenn sich Umfang oder Risiko ändern.

## Während ein langer Test läuft

- Halte den getesteten Stand stabil. Notiere Commit, lokale Abweichungen, Testdaten, Startzeit und Ausgabeort. Wenn sich der Code während der Messung ändert, wiederhole den betroffenen Lauf am Endstand.
- Prüfe den letzten abgeschlossenen Fall und ob neue Ergebnisse entstehen. Ein abgelaufener Beobachtungsauftrag sagt allein wenig über das Ergebnis des eigentlichen Prozesses aus.
- Eine zweite Sitzung kann Dokumentation prüfen oder Testfälle entwerfen. Für parallele Änderungen nutze [getrennte Arbeitsverzeichnisse](git-und-hygiene.md), eigene Ports, Sitzungsordner und Datenbestände.
- Beende nur die selbst gestarteten Dienste. Ein erfolgreicher Abschluss braucht das tatsächliche Ergebnis samt Exit-Code.

Wie sich die zweite Sitzung für eine unabhängige Prüfung einsetzen lässt, zeigt der [Praxisbericht zur Arbeitsteilung mit GPT-6.3 Astra](arbeitsteilung.md). Er enthält je einen Auftrag für Umsetzung und Review.

## Tokenverbrauch und Gedächtnis

| Situation | Vorgehen |
|---|---|
| Lange Protokolle | Zuerst Testname, erster Fehler, relevanter Ausschnitt und Fundstelle. Details gezielt nachladen. |
| Dieselbe Aufgabe, viel Verlauf | Mit `/context` die Belegung prüfen. Mit `/compact Bewahre Ziel, Abnahmekriterium, getesteten Stand und offene Fehler` zusammenfassen. |
| Thema abgeschlossen | Übergabe sichern. Für die nächste Aufgabe eine neue Sitzung beginnen. Mit `/resume` lässt sich ein vorhandener Verlauf fortsetzen. |
| Viele Erweiterungen | Mit `/skills` den geladenen Bestand prüfen. Falls verfügbar, mit [Skill Doctor](../befehle/skill-doctor.md) selten genutzte Skills ermitteln. Eine Erweiterung nach der anderen erproben. |
| Kosten unklar | [Nutzungsanzeige](../befehle/usage.md) und Messzeitraum prüfen. Plugin-Schätzungen, Kontextbelegung und Tariflimit getrennt betrachten. |

Eine verbindliche Entscheidung gehört ins Projekt. Für persönliche Rückblicke kann [Claude-Mem](../plugins/claude-mem.md) helfen. Prüfe vorab, welche Daten es erfasst. [Ponytail](../plugins/ponytail.md) passt zu begrenzten Korrekturen, [Superpowers](../plugins/superpowers.md) zu größeren Planungsaufgaben. Ohne Plugins funktioniert der Ablauf ebenfalls.

## Erweiterungen einzeln vergleichen

Prüfe zuerst [Modell und Verbrauch](modellwahl.md). Probiere danach jeweils eine Änderung aus.

- Viele Logzeilen → [RTK](../werkzeuge/rtk.md) oder [Context Mode](../plugins/context-mode.md).
- Wiederkehrende Fehlversuche → [TokenEconomizer](../plugins/tokeneconomizer.md).
- Zu große Änderungen → [Ponytail](../plugins/ponytail.md) mit expliziten Abnahmekriterien.
- Mehrstufige Planung → [Superpowers](../plugins/superpowers.md). Zusätzliche Reviews und Unteragenten im Gesamtverbrauch berücksichtigen.
- Wiederholte Anweisungen → [Eigene Skills](../skills/eigene-skills.md). Bei [Claude-Mem](../plugins/claude-mem.md) vorab die Speicherung von Sitzungsdaten prüfen.

## Übergabe zum Kopieren

```text
Erstelle eine kurze Übergabe im bestehenden Issue oder hier im Chat.
1. Nutzerziel und Abnahmekriterium
2. Branch, Commit, ungesicherte Änderungen und Stand der Remotes
3. Entscheidung mit Grund und betroffenen Dateien
4. Tatsächlicher Testbefehl, Umgebung, Ergebnis und übersprungene Fälle
5. Offener Befund oder verbleibendes Risiko
6. Genau ein nächster Schritt mit Erfolgskriterium
Keine Rohprotokolle, Geheimnisse oder personenbezogenen Werte.
```

Die Folgesitzung prüft die Übergabe gegen den aktuellen Arbeitsstand. Bei Widersprüchen zählen die aktuellen Dateien und reproduzierbare Ergebnisse. Dauerhafte Regeln gehören in die [CLAUDE.md](claude-md.md).

[Anthropic zu Kosten und Kontext](https://code.claude.com/docs/en/costs) · [Befehlsreferenz](https://code.claude.com/docs/en/commands) · [Weitere Tipps](README.md)
