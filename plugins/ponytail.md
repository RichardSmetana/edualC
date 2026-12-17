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

## Off, Lite, Full oder Ultra?

| Modus | Wirkung | Wann ausprobieren? |
|---|---|---|
| `/ponytail off` | Schaltet die Ponytail-Vorgaben zur Vereinfachung aus | Eine Vergleichssitzung ohne diese Vorgaben |
| `/ponytail lite` | Setzt den Auftrag um und nennt eine kleinere Alternative | Eine bewusst vorgegebene Gestaltung umsetzen |
| `/ponytail full` | Wählt die kleinste Lösung, die alle Anforderungen erfüllt. Standardstufe. | Einen eingegrenzten Fehler beheben |
| `/ponytail ultra` | Hinterfragt zusätzlich, ob alle Teile des Auftrags nötig sind | Einen geplanten Umbau kritisch prüfen |

Diese Stufen betreffen die Arbeitsweise. Modellwahl und Denkaufwand stellst du separat ein. Ob Ultra Tokens spart, lässt sich nur an vergleichbaren Aufgaben messen.

## Die Leiste in Claude Code

| Schaltfläche | Was passiert beim Klick? |
|---|---|
| **Copy** | Kopiert eine Markdown-Tabelle mit Sitzungsstatistik, einschließlich Modell, Zeit, Kostenanzeige, Tokens, Tests und Sitzungskennung. Der Chatverlauf gehört nicht dazu. |
| **Review** | Startet `/ponytail-review` für die aktuellen Änderungen und prüft auch betroffene Aufrufer. |
| **Audit** | Startet `/ponytail-audit` für das gesamte Repository und priorisiert die Befunde. |
| **Board** | Öffnet eine lokale Übersicht über Projekte und Sitzungen mit Zeit- und Verbrauchswerten. |
| **Compact** | Klappt die Leiste auf eine Zeile zusammen. Der Gesprächskontext bleibt dabei erhalten. |

**Praktischer Ablauf:** Halte nach der Implementierung mit Copy den Zwischenstand fest. Starte vor dem Commit Review und vergleiche die Befunde mit den Abnahmekriterien. Prüfe ausdrücklich, ob neue, noch unversionierte Dateien berücksichtigt sind. Sichere anschließend einen zweiten Stand. So kannst du den [zusätzlichen Verbrauch abschätzen](../tipps/modellwahl.md).

Für einen konkreten Fehler reicht meist Review. Audit lohnt sich, wenn du Risiken im gesamten Projekt priorisieren willst. Beide starten Modellarbeit. Verlange zu wichtigen Befunden eine Fundstelle und eine reproduzierbare Gegenprobe.

## Erfahrungsstand und Quellen

Am 17. Dezember 2026 wurden die Modusregeln, Schaltflächen und Felder der Markdown-Ausgabe anhand der lokal installierten Version 5.4.0 und der [Projektdokumentation](https://github.com/DietrichGebert/ponytail) geprüft. Die Empfehlungen zur Stufenwahl sind Erfahrungswerte.

In einer Windows-Installation war das Plugin aktiviert, der Start-Hook scheiterte am fehlenden Node.js im Suchpfad. Mit aktualisiertem PATH lieferte der manuelle Hook-Test Exit-Code 0. [Windows-Diagnose](../tipps/windows-plugin-fehlt.md)

[Projekt und Befehle](https://github.com/DietrichGebert/ponytail) · [Superpowers für die Planung](superpowers.md)

[Zur Bereichsübersicht](README.md)
