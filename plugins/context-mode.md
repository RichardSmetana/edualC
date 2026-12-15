# Context Mode

Context Mode kann umfangreiche Werkzeugausgaben lokal verarbeiten und ausgewählte Ergebnisse über einen Index abfragen. Das lohnt sich etwa bei mehreren tausend Messwerten, wenn nur die Abweichungen für die Entscheidung wichtig sind.

## Installation in der Kommandozeile

Die geprüfte Projektfassung verlangt Node.js ab 24.15.0 und unter Windows zusätzlich Git for Windows. Prüfe vorab, ob die Shell Git Bash erreicht.

```powershell
node --version
git --version
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode
claude plugin list
```

## Gegenprobe

Erzeuge einen synthetischen Testbericht mit einem bekannten Fehler in der Mitte und einem übersprungenen Test am Ende. Lass beide Stellen und die Gesamtzahl ausgeben. Vergleiche mit der Originaldatei. Prüfe vor dem Einsatz, wo der lokale Index liegt und wie du ihn entfernen kannst.

Ein kleinerer Kontext beschleunigt den eigentlichen Browserlauf nur dann, wenn dadurch Arbeit entfällt. Für einfache Konsolenausgaben genügt oft eine lokale Zusammenfassung oder [RTK](../werkzeuge/rtk.md).

**Erfahrungsstand:** Anleitung anhand des Originalprojekts geprüft. Kein eigener Laufzeitvergleich.

[Context Mode auf GitHub](https://github.com/mksglu/context-mode) · [Messprotokoll](../tipps/modellwahl.md) · [Bereichsübersicht](README.md)
