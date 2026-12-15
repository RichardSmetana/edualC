# Eigene Claude-Code-Skills für wiederkehrende Aufgaben

Ein Skill lohnt sich, wenn derselbe Auftrag wiederholt lange Anweisungen erfordert. Beginne mit einem Ablauf, dessen Ergebnis du nachprüfen kannst.

## Kopiervorlage für einen UI-Vergleich

Kopiere [SKILL.md.example](../vorlagen/ui-vergleich/SKILL.md.example) als `.claude/skills/ui-vergleich/SKILL.md` in ein Projekt. Für persönliche Nutzung über mehrere Projekte hinweg ist `~/.claude/skills/ui-vergleich/SKILL.md` der passende Ort. Wähle einen der beiden Orte und erhalte bestehende Dateien.

Rufe den Skill in Claude Code in einer neuen Sitzung auf.

```text
/ui-vergleich Vergleiche die Terminliste vor und nach der Änderung der Werkzeugleiste.
```

Der Skill verlangt eine belegte Testumgebung und überprüfbare Messwerte. Ist kein Teststarter dokumentiert, meldet er die fehlende Voraussetzung. Das ist eine Anweisung an Claude. Die Anwendung muss unerlaubte Datenzugriffe selbst verhindern.

## Was gehört in welchen Skill?

| Möglicher Name | Auftrag | Ergebnis |
|---|---|---|
| `projektstart` | Arbeitsstand und Übergabe lesen | Nächster belegter Schritt |
| `testauswahl` | Betroffene Module auf vorhandene Tests abbilden | Kleinster Test und vollständige Abnahme |
| `ui-vergleich` | Gleiche Ansichten und Testdaten vergleichen | Bilder, Messwerte, offene Entscheidung |
| `diff-review` | Änderungen und Nebenwirkungen prüfen | Befunde mit Datei, Ursache und Gegenprobe |
| `commit-pruefung` | Vorgemerkte Dateien und Diff prüfen | Vorschlag für getrennte Commits, keine Veröffentlichung |
| `uebergabe` | Abgeschlossene und offene Punkte trennen | Kurze Notiz für die nächste Sitzung |

Nur für `ui-vergleich` liegt hier eine Vorlage bei. Alle anderen Namen sind Ideen für eigene Skills.

## Kontext und Pflege

- `disable-model-invocation: true` im YAML-Kopf reserviert den Skill für den bewussten Aufruf. Der ausführliche Ablauf wird erst dann gebraucht.
- Projektweit geltende Regeln bleiben in [CLAUDE.md](../tipps/claude-md.md). Halte wechselnde Testergebnisse in der Übergabe fest.
- Verweise auf vorhandene Testskripte. Kopien der Testlogik laufen mit der Zeit auseinander.
- Prüfe nach einem Update des Skills die lokale Konfiguration. Änderungen an fremden Dateien können überschrieben werden.

[Anthropic zu Skills](https://code.claude.com/docs/en/skills) · [Testisolation](../tipps/testisolation.md) · [Skills](README.md)
