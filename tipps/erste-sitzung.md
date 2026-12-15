# Erste Claude-Code-Sitzung in einem bestehenden Projekt

Ziel der ersten Sitzung ist ein reproduzierbarer Einstieg: Welche Regeln gelten im Projekt, wie wird es lokal gestartet und welcher kleine Test zeigt, dass die Arbeitsumgebung funktioniert? Eine kurze, lesende Bestandsaufnahme liefert dafür die Grundlage.

Öffne im Repository-Stamm ein Terminal. Zeige mit `git status --short --branch` den aktuellen Arbeitsstand an und starte mit `claude` die interaktive Sitzung. Falls Claude Code noch fehlt, nutze die [offizielle Einrichtungsanleitung](https://code.claude.com/docs/en/setup).

## Arbeitsauftrag zum Kopieren

```text
Arbeite zunächst nur lesend. Prüfe den Repository-Stamm, vorhandene
Projektanweisungen, README, Paketmanifeste sowie Test- und CI-Konfiguration.
Öffne nur die Dateien, die du zum Beantworten der folgenden Fragen brauchst.

1. Welche Technik verwendet das Projekt? Wo beginnt eine typische Benutzeraktion?
2. Welche Befehle für lokalen Start und Tests sind tatsächlich definiert?
   Nenne je Befehl das Arbeitsverzeichnis und die Fundstelle.
3. Woran lässt sich erkennen, dass der Test isolierte Daten verwendet?
   Lies keine Zugangsdaten aus. Wenn der Nachweis fehlt, markiere das als offen.
4. Welchen einzelnen vorhandenen Test würdest du als Erstes ausführen und warum?

Installiere nichts, starte keine Dienste, führe keine Migrationen aus und
ändere keine Dateien. Gib höchstens zehn Stichpunkte aus. Unterscheide
„in den Projektdateien belegt“ von „durch Ausführung bestätigt“.
```

## Auswertung

Ein brauchbares Ergebnis nennt einen Startpunkt, den Wortlaut eines tatsächlich definierten Befehls und die Datei, aus der er stammt. Ein in der CI definierter Test belegt den vorgesehenen Aufruf. Ob er auf dem eigenen Rechner funktioniert, zeigt erst der lokale Lauf. Fehlt ein Test oder ist das Datenziel unklar, ist genau diese Lücke der nächste Arbeitsauftrag.

Projektspezifische Pfade, Befunde und Prüfprotokolle gehören in das jeweilige Projekt. In einer öffentlichen Tippsammlung genügt die übertragbare Methode. Eine Aussage als „getestet“ kennzeichnen, sobald der entsprechende Lauf und sein Ergebnis vorliegen.

## Den ersten Testlauf bestätigen

1. Einen kleinen Test mit festen Beispieldaten wählen. Testskript und eingebundene Module auf Datei-, Datenbank- und Netzwerkzugriffe prüfen.
2. Im vorgesehenen Arbeitsverzeichnis den tatsächlich verwendeten Interpreter mit seiner Versionsabfrage prüfen. Ein Beispielpfad aus einer README kann auf dem eigenen Rechner abweichen.
3. Genau dieses Skript starten. Ausgabe und Prozess-Exit-Code gemeinsam auswerten. In PowerShell steht der Exit-Code eines direkt aufgerufenen Programms unmittelbar danach in `$LASTEXITCODE`.
4. Den geprüften Aufruf mit Arbeitsverzeichnis und erwartbarem Ergebnis in den Projektanweisungen festhalten. Rechnergebundene Installationspfade als lokale Beispiele kennzeichnen.

Ein erfolgreicher Test bestätigt die abgedeckten Fälle. Vor einem Sammellauf die übrigen Skripte und ihre Datenziele einzeln prüfen. Eine temporäre Datenbank oder ein Testserver muss tatsächlich konfiguriert sein.

[Geprüfte Erkenntnisse in CLAUDE.md festhalten](claude-md.md) · [Weiter zum Entwicklungsablauf](../docs/bestehende-software-weiterentwickeln.md) · [Weitere Tipps](README.md)
