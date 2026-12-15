# Playwright CLI für schnelle UI-Prüfungen

Nutze die CLI, wenn du eine einzelne Ansicht prüfen möchtest. Ein vorhandener automatisierter Rauchtest bleibt die Grundlage für die vollständige Abnahme.

## Einrichtung

Die Projektanleitung nennt Node.js ab Version 20. Installiere nur bei Bedarf. Der zweite Befehl erzeugt Skill-Dateien im aktuellen Projekt. Prüfe anschließend den Git-Status.

```powershell
npm install -g @playwright/cli@latest
playwright-cli install --skills
```

Alternativ installiert `playwright-cli install --skills --global` den Skill im Benutzerbereich. Für reproduzierbare Teamumgebungen die geprüfte Version festhalten.

## Schneller Prüfauftrag

```text
Prüfe ausschließlich die bestätigte Testkopie mit Beispieldaten.
Öffne die Liste und wähle einen Filter ohne Treffer.
Prüfe per normalem Klick und Tastatur, ob „Alle anzeigen“ erreichbar
bleibt. Vergleiche die wieder sichtbaren IDs mit den Testdaten.
Erstelle nur bei Abweichungen ein bereinigtes Bildschirmfoto.
```

Die CLI übernimmt keine projektspezifische [Testisolation](../tipps/testisolation.md) automatisch. Starte bei fehlendem Nachweis keine Navigation. Verwende keine produktiven Browserprofile. Behandle Snapshots, Sitzungsdateien und Screenshots als potenziell vertraulich.

**Erfahrungsstand:** CLI-Befehle anhand der Microsoft-Anleitung geprüft. Ein eigener Playwright-Test in einem Projekt belegt noch keine erfolgreiche CLI-Installation.

[Playwright CLI auf GitHub](https://github.com/microsoft/playwright-cli) · [Messprotokoll](../tipps/modellwahl.md) · [Bereichsübersicht](README.md)
