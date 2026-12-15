# Impeccable – bestehende Oberflächen beurteilen

Nutze `critique` für eine begründete Bewertung, `layout` für Abstände, `typeset` für Schrift und `distill` für Vereinfachung. Beginne mit einem klar abgegrenzten Benutzerweg. Änderungen und Bewertung lassen sich so getrennt abnehmen.

## Installation wählen

- **Installer:** Im Terminal `npx impeccable install` aufrufen. Claude Code und den gewünschten Geltungsbereich wählen. Prüfe das Angebot zur automatischen Prüfung bei Dateiänderungen. Nach dem Neuladen empfiehlt das Projekt `/impeccable init`. Prüfe vorab, welche Projektdateien angelegt werden dürfen.
- **Manuell:** Den vollständigen Ordner `.claude/skills/impeccable` aus einer geprüften Projektversion nach `~/.claude/skills/impeccable` oder ins eigene Projekt unter `.claude/skills/impeccable` kopieren. Referenzdateien mitnehmen. Der Kopiervorgang benötigt kein Node.js. Automatische Design-Hooks und separate Subagenten werden dabei ausgelassen. Einzelne Skripte benötigen eine Laufzeit.

Für gezielten Einsatz im vorhandenen YAML-Kopf von `SKILL.md` die Zeile `disable-model-invocation: true` ergänzen. Nach Updates prüfen, ob sie erhalten blieb. Öffne eine neue Sitzung und kontrolliere, ob der Skill tatsächlich geladen wurde.

## Erster Auftrag

```text
/impeccable critique
Prüfe die Liste und das zugehörige Formular auf doppelte Aktionen,
abgeschnittene Status und vermeidbare Fehlbedienung. Nur lesen.
Nenne pro Befund Ansicht, Beleg, betroffene Aufgabe und Gegenprobe.
Trenne aktuelle Messungen, alte Screenshots und Vermutungen.
Bewerte höchstens fünf Punkte. Keine Dateien ändern.
```

## Ist der Skill den Aufwand wert?

Vergleiche eine reguläre Kritik mit einer zweiten frischen Sitzung mit Skill. Gib beiden denselben Stand und dieselben Bilder. Ein Review auf Basis der ersten Antwort ist kein unabhängiger Vergleich. Zähle zusätzlich bestätigte Probleme und falsche Empfehlungen. Trenne Befunde in Entwurfsdateien von Fehlern in der laufenden Anwendung.

**Erfahrungsstand:** Manuelle Installation der Version 4.13.16 unter Windows und expliziter Aufruf beobachtet. Eine erste Kritik lief ohne geladenen Skill. Im zweiten Durchgang wurden zusätzliche Risiken bei Löschaktionen benannt. Die Bilder zeigten einen älteren Entwicklungsstand. Einen allgemeinen Qualitäts- oder Kostenvorteil belegt dieser Einzelfall nicht.

[UI-Befunde prüfen](../tipps/ui-entscheidungen.md) · [Taste Skill](taste-skill.md) · [Eigene Skills](eigene-skills.md)

[Impeccable auf GitHub](https://github.com/pbakaus/impeccable) · [Messprotokoll](../tipps/modellwahl.md) · [Bereichsübersicht](README.md)
