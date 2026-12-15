# Ponytail – einen Bugfix klein halten

Ponytail lenkt Claude auf vorhandene Funktionen, Standardbibliotheken und die kleinste Änderung, die eine Aufgabe vollständig löst. Das hilft, wenn aus einer kleinen Korrektur immer wieder ein Umbau mehrerer Module wird.

## Installation in Claude Code

Gib die beiden Zeilen einzeln in der interaktiven Claude-Code-CLI ein. Unter Windows kannst du [Ponytail direkt in PowerShell installieren](../tipps/windows-plugin-fehlt.md#ponytail) und dort den Installationsstatus prüfen.

```text
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

## Mit einem konkreten Fehler beginnen

Starte mit `/ponytail lite`. Gib anschließend das beobachtete Verhalten und ein prüfbares Ziel an.

> Die Karte zeigt drei offene Vorgänge. Beim Klick erscheint die vollständige Liste. Suche zuerst die bestehende Filterfunktion. Nutze sie für Karte und Liste. Prüfe mit einer zuvor gespeicherten Suche, ob nach dem Klick genau die drei erwarteten IDs sichtbar sind.

Prüfe im Diff, ob beide Ansichten dieselbe Regel verwenden. Vergleiche die IDs im Test mit den bekannten Testdaten. Drei Zeilen können auch die falschen drei Vorgänge sein.

| Eingabe | Wirkung |
|---|---|
| `/ponytail lite` | Zurückhaltend vereinfachen |
| `/ponytail full` | Stärker auf vermeidbaren Aufwand achten |
| `/ponytail ultra` | Besonders konsequent vereinfachen |
| `/ponytail-help` | Verfügbare Befehle anzeigen |
| `/ponytail off` | Modus ausschalten |

Bei einem größeren Umbau lohnt sich vorab ein eigener Plan. Lege dabei fest, welche Fehlerfälle, Prüfungen und bestehenden Schnittstellen die Lösung abdecken muss.

## Erfahrungsstand und Quellen

Am 14. Dezember 2026 mit der Projektdokumentation abgeglichen. Die Beispiele sind Vorschläge für den eigenen Test. In einer Windows-Installation war das Plugin aktiviert, der Start-Hook scheiterte am fehlenden Node.js im Suchpfad. Mit aktualisiertem PATH lieferte der manuelle Hook-Test Exit-Code 0. [Windows-Diagnose](../tipps/windows-plugin-fehlt.md)

[Projekt und Befehle](https://github.com/DietrichGebert/ponytail) · [Superpowers für die Planung](superpowers.md)

[Zur Bereichsübersicht](README.md)
