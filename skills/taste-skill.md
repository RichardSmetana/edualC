# Taste Skill – Typografie und Layout im Browser prüfen

Der Skill `design-taste-frontend` unterstützt die Gestaltung von Unternehmenswebsites. Er hilft bei Bildwahl, Schriftgrößen, Abständen und der visuellen Hierarchie. Bei bestehenden Anwendungen lohnt es sich, die zu überarbeitenden Ansichten und den gewünschten Bedienablauf vorab festzulegen.

## Installation

Wähle einen der beiden Wege. Für das Plugin gib diese Zeilen einzeln in der interaktiven Claude-Code-CLI ein. Fehlt `/plugin` im Code-Tab, nutze für dieselbe Installation die [PowerShell-Anleitung für Taste Skill](../tipps/windows-plugin-fehlt.md#taste-skill).

```text
/plugin marketplace add Leonxlnx/taste-skill
/plugin install taste-skill@taste-skill
```

Für den einzelnen Skill führe im Terminal mit Node.js und npm diesen Befehl aus und wähle Claude Code als Ziel.

```sh
npx skills add https://github.com/Leonxlnx/taste-skill --skill design-taste-frontend
```

## Beispiel für eine bestehende Oberfläche

> Nutze design-taste-frontend für die Lesbarkeit der Übersicht und der Datentabelle. Behalte Navigation und vorhandene Komponenten bei. Zeige vorher und nachher dieselben Beispieldaten bei 1184 × 795 und 1920 × 981 Pixeln mit 100 % Zoom. Miss die Schriftgröße der Kartenbeschreibung und zähle die vollständig sichtbaren Tabellenzeilen. Prüfe lange deutsche Bezeichnungen und den Tastaturfokus.

Vergleiche, ob sich ein Betrag schneller der richtigen Zeile zuordnen lässt. Wenn größere Schrift zu wenig Platz für Datensätze lässt, prüfe zuerst die vertikalen Innenabstände. Halte die Browsermaße und Testdaten konstant, damit du die Wirkung der Änderung beurteilen kannst.

Der aktuelle Website-Workflow kann eigene Vorlagendateien ins Projekt übernehmen. Prüfe bei einer bestehenden Anwendung deshalb den Diff auch auf zusätzliche Dateien und Abhängigkeiten.

## Erfahrungsstand und Quellen

Am 14. Dezember 2026 mit der Projektdokumentation abgeglichen. Die Beispiele sind Vorschläge für den eigenen Test. Ein lokaler Installationstest steht aus.

[Installation und Arbeitsweise](https://github.com/Leonxlnx/taste-skill) · [Änderungen am Skill](https://github.com/Leonxlnx/taste-skill/blob/main/CHANGELOG.md)

[Zur Bereichsübersicht](README.md)
