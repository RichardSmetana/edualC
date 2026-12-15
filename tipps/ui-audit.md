# Oberflächen messen und verbessern

„Die Schrift wirkt klein und es bleibt viel Platz leer“ ist eine gute Beobachtung. Prüfe getrennt, wie groß der Text ist, wie deutlich er sich abhebt und wie viel Fläche die Anwendung tatsächlich nutzt.

## Vergleich unter gleichen Bedingungen

| Bereich | Messung und Gegenprobe |
|---|---|
| Schrift | Geladene Schriftfamilie, Größe, Gewicht und Zeilenhöhe am gerenderten Element erfassen. Standard und große Schrift mit demselben Text vergleichen. |
| Fläche | Fensterhöhe, Tabellenhöhe, sichtbare vollständige Zeilen, Leerraum unter der Tabelle und horizontales Scrollen messen. Feste Maximalhöhen prüfen. |
| Bedienbarkeit | Mit Tastatur und normalen Klicks durch Suche, Dialog, Fehlermeldung und Rückkehr gehen. Fokus und überlagerte Bedienelemente prüfen. |
| Darstellung | Dieselben Daten bei 100 % Zoom etwa mit 1920 × 1080, 1366 × 768 und 390 × 844 CSS-Pixeln vergleichen. Zusätzlich Vergrößerung und lange Übersetzungen prüfen. |
| Formate | Datum, Beträge und Dezimaltrennzeichen je Sprache vergleichen. Sortierung und Export dürfen sich durch die Anzeigeformatierung nicht ändern. |

Wenn die große Schrift auch die Innenabstände vergrößert, teste eine Variante mit unabhängig gesteuerter Schrift und Dichte. Vergleiche die Zahl lesbarer Zeilen. Entscheide gemeinsam mit den tatsächlichen Nutzern, welche Spalten im Alltag sichtbar bleiben müssen.

## Kontrast für mehrere Farbschemata

1. Miss Text, Feldränder, Statusanzeigen, Link, Fokus und Fehlerhinweise in allen relevanten Zuständen. Beziehe Dialoge, Fußzeile, leere Listen und die benachbarten Kalendertage ein.
2. Ermittle die tatsächlich sichtbare Hintergrundfarbe. Prüfe Transparenz, übergeordnete Deckkraft, Farbmischungen und Zustandsübergänge. Warte vor dem Vergleich auf den stabilen Endzustand.
3. Orientiere dich an [WCAG 2.2](https://www.w3.org/TR/WCAG22/), insbesondere 1.4.3 und 1.4.11. Für normalen Text gelten in der Regel 4,5 zu 1, für großen Text 3 zu 1. Für erforderliche visuelle Merkmale aktiver Bedienelemente gilt in der Regel 3 zu 1 zum angrenzenden Hintergrund. Prüfe die jeweiligen Ausnahmen. Runde Grenzwerte für die Entscheidung nicht auf.
4. Ändere zuerst zentrale Farbvariablen. Ein gemeinsamer Akzent kann für Text auf einer Fläche und für weißen Text auf einem Button unterschiedliche Varianten brauchen. Prüfe vor dem Anlegen neuer Farben, ob eine zusätzliche Deckkraft die Ursache ist.
5. Bei 360 möglichen ganzzahligen Farbtönen lässt sich jeder Farbton automatisiert messen. Speichere den schlechtesten Wert mit Seite, Zustand und Farbton. Fotografiere repräsentative Fälle. Halte separat fest, welche Dialoge nur stichprobenartig gemessen wurden.

Eine bestandene Kontrastmessung deckt einen Teil der Barrierefreiheit ab. Für einen belastbaren Vergleich dieselben Daten, Uhrzeit, Schriftdateien und Browserbedingungen verwenden. Bei einer nachträglichen Korrektur die betroffenen Messungen am endgültigen Code wiederholen.

## Reihenfolge für einen Umbau

Kontrast → Schrift und Abstände → verfügbare Tabellenhöhe → Spalten und Formulare → Sonderansichten. Pro Schritt eine Vergleichsversion mit klarer Abnahme erstellen. Bei Logos eine skalierbare Quelle und transparente Varianten in den tatsächlichen Symbolgrößen auf mehreren Hintergründen prüfen.

## Vom Vergleich zur Abnahme

Nutze für eine erste Vorschau drei unterschiedliche Aufgaben, etwa eine dichte Liste, ein langes Formular und einen Kalender. Erst nach der visuellen Auswahl die Gestaltung auf weitere Seiten übertragen. Dokumentiere bei jedem Bild Commit, abweichenden Arbeitsstand und Testprofil. Trenne Ergebnisse aus Mockups und laufender Anwendung.

[UI-Entscheidungen mit Praxisbeispielen](ui-entscheidungen.md) · [Impeccable](../skills/impeccable.md) · [Playwright CLI](../werkzeuge/playwright-cli.md)

## Auftrag für eine bestehende Verwaltungsoberfläche

```text
Untersuche die bestehende Anwendung in einer isolierten Testkopie.
Behalte Navigation und Designsprache bei. Ändere zunächst keine Dateien.
Vergleiche Übersicht, dichte Tabelle, Formular und leeren Zustand.
Nenne je Befund Nutzeraufgabe, Messwert, CSS-Regel, Verbesserung und
Nebenwirkung. Trenne gemessene Werte von gestalterischen Vorschlägen.
Priorisiere drei Änderungen. Liste nicht erreichte Ansichten ausdrücklich auf.
```

[Taste Skill](../skills/taste-skill.md) kann bei der Gestaltung helfen. Übernimm aus einem Website-Workflow nur die Kriterien, die zur Anwendung passen. [Regressionstests](regressionstests.md) · [Weitere Tipps](README.md)
