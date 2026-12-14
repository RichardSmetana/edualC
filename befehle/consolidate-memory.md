# /consolidate-memory

**Kein belegter Standardbefehl.** In der [offiziellen Befehlsliste](https://code.claude.com/docs/en/commands) ist dieser Name beim Quellenabgleich nicht aufgeführt. Mit `/memory` kannst du die [Speicherverwaltung](https://code.claude.com/docs/en/memory) öffnen und Einträge prüfen.

## Woher kommt der Name?

[Myra Agents](https://github.com/Myra-Agents/skills) bietet einen Skill namens `consolidate-memory` an. Er übernimmt Erkenntnisse aus einer Sitzung in den dauerhaften Speicher und aktualisiert den Index. Daraus lässt sich keine automatische Bereinigung aller alten Erinnerungen ableiten.

Prüfe mit `/skills`, welcher Skill in deinem Projekt geladen ist und aus welcher Quelle er stammt. Verschiedene Anbieter können denselben Namen verwenden. Für eine manuelle Prüfung eignet sich dieser Auftrag:

> Vergleiche die gespeicherten Projektentscheidungen mit dem aktuellen Code. Liste Widersprüche und doppelte Einträge mit Fundstelle auf. Ändere noch nichts.

[Zur Bereichsübersicht](README.md)
