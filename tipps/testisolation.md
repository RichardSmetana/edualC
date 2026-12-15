# Tests von Produktivdaten und externen Diensten trennen

Ein scheinbar lesender Aufruf kann beim Öffnen einer Datenbank Tabellen anlegen, Konfigurationen korrigieren oder temporäre Dateien schreiben. Prüfe deshalb den gesamten Aufrufweg bis zum ersten Datenzugriff.

## Isolation in Schichten aufbauen

1. **Inventur.** Erfasse Datenbanken, Dokumente, Bilder, Protokolle, Sitzungen, temporäre Dateien, Backups, E-Mail, Kalender, PDF-Ressourcen und Netzwerkzugriffe des Browsers. Prüfe auch Konstruktoren, Migrationen und Fehlerpfade.
2. **Pfade zentral bestimmen.** Ersetze verstreute feste Pfade schrittweise durch eine gemeinsame Funktion. Ein statischer Test meldet neue Direktzugriffe. Begründe und begrenze Ausnahmen.
3. **Testumgebung vor dem Start erzeugen.** Pro Lauf einen leeren Ordner mit zufälliger Lauf-ID und Testkennung erstellen. Nur synthetische Daten einspielen. Bei parallelen Läufen zusätzlich Ports, Cookies und Sitzungsordner trennen.
4. **Vor jedem Zugriff prüfen.** Teststarter und Anwendung prüfen das Ziel unabhängig. Verwende ein eingeschränktes Testkonto oder eine isolierte Laufzeit ohne Zugriff auf Produktivspeicher und Schlüssel. Eine Markerdatei allein verhindert keine Zugriffe.
5. **Nach dem Lauf aufräumen.** Nur die selbst erzeugten und eindeutig identifizierten Ressourcen entfernen. Bei unklarer Zuordnung abbrechen und den Rest melden. Keine Verknüpfungen rekursiv verfolgen.

## Beispiel für eine Startprüfung

Die Variablennamen sind ein Entwurf für die eigene Anwendung. Sie sind keine Claude-Code-Einstellungen.

| Eingabe | Erwartung |
|---|---|
| Regulärer Start, keine Testangaben | Der bisherige Standardpfad bleibt gültig. |
| Teststarter ohne gültiges Ziel | Bereits im Starter abbrechen, auch wenn sämtliche Variablen fehlen. |
| `APP_TEST_RUN_ID` gesetzt, `APP_TEST_MODE` fehlt | Vor Datenbank und Netzwerk abbrechen. |
| `APP_TEST_MODE=1`, `APP_DATA_DIR` leer, ungültig oder ohne passende Testkennung | Abbrechen. Keine automatische Neuanlage am Standardpfad. |
| Testmodus, Lauf-ID und erwartetes temporäres Ziel stimmen überein | Start mit gesperrten externen Diensten. |

Wichtig ist die Unterscheidung zwischen regulärem Start und Teststarter. Wenn im Kindprozess alle Testvariablen fehlen, kann die Anwendung allein die Absicht des Aufrufers nicht erkennen. Teste deshalb auch, was beim Kindprozess tatsächlich ankommt.

## Negative Tests in einer künstlichen Projektkopie

| Probe | Was der Test nachweisen soll |
|---|---|
| Am Standardpfad liegt eine Datei statt des erwarteten Ordners | Ein erzwungener Rückfall scheitert nachweislich. Die Datei bleibt unverändert. |
| Falsche Lauf-ID, ungültige Kennung, nicht beschreibbarer Ordner | Verständlicher Abbruch vor dem ersten Zugriff auf Nutzdaten. |
| Verschachtelte Links, Junctions, Schleife oder ähnlich beginnender Nachbarpfad | Der aufgelöste Pfad bleibt im zugelassenen Bereich. Bei Unklarheit abbrechen. Das Ziel bleibt auch beim Aufräumen erhalten. |
| Zwei Läufe gleichzeitig | Keine gemeinsamen Daten, Sitzungen oder Ausgabedateien. |
| Leere Standardeingabe, nur Zeilenende oder UTF-8-BOM | Ungültige Eingabe wird vor dem Laden von Einstellungen abgewiesen. |
| Bild oder CSS-Hintergrund im PDF, Weiterleitung des Testservers | Ein lokaler Kontrollserver am gesperrten Ziel zählt null Verbindungen. Eine erlaubte Kontrollanfrage bestätigt vorher die Messung. |

PHP löst unter Windows bei `realpath()` Verzeichnisverknüpfungen nur eine Ebene weit auf. Prüfe auch Zwischenverzeichnisse und neu erzeugte Ziele. Wiederholte Auflösung braucht Zyklus- und Abbruchbedingungen. Fehlende Rechte für einen Linktest als **übersprungen** ausweisen. [PHP-Handbuch](https://www.php.net/manual/en/function.realpath.php)

## Netzwerk separat kontrollieren

Prüfe E-Mail, Dateisynchronisierung, Kalender, PDF-Renderer und Browser einzeln. Erlaube im Test nur die benötigten lokalen Testdienste mit konkretem Host und Port. Unterbinde Weiterleitungen oder prüfe jedes weitere Ziel erneut. Blockiere ausgehende Verbindungen zusätzlich in der Testumgebung.

Ein Browser kann trotz gesperrtem Backend externe Schriftarten laden. Nutze lokale Ressourcen und protokolliere unerwartete Browseranfragen. Bei Playwright können Service Worker die Sichtbarkeit einzelner Requests beeinflussen. [Playwright zum Netzwerk](https://playwright.dev/docs/network)

## Auftrag zum Kopieren

```text
Prüfe zuerst nur im Code, welche Ressourcen der Test öffnet.
Zeige pro Ressource den ersten Zugriff und die technische Sperre.
Baue eine Gegenprobe in einer künstlichen Projektkopie auf. Verwende
ausschließlich Testziele. Belege, dass Fehlerfälle vor dem Zugriff
abbrechen und der gültige Testfall tatsächlich Daten verarbeitet.
Berichte getrennt über beobachtete Zugriffe, statische Befunde und Lücken.
```

[Tests und Testdaten](regressionstests.md) · [Wartungswerkzeuge](wartung.md) · [Weitere Tipps](README.md)
