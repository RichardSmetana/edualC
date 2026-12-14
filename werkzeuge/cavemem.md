# Cavemem – Projektwissen zwischen Coding-Agenten teilen

**Projektstatus:** Der Autor hat die eigenständige Entwicklung im August 2026 eingefroren. Für Cavemem sind keine weiteren Fehlerkorrekturen angekündigt. Der Kern für komprimierte Erinnerungen wird in [Caveman](https://github.com/JuliusBrussee/caveman) weitergeführt. Prüfe bei einem Wechsel, welche deiner bisherigen Integrationen dort unterstützt werden.

Cavemem sammelt Beobachtungen aus unterstützten Entwicklungsumgebungen, kürzt die Texte und speichert sie lokal in SQLite. Über einen MCP-Server können mehrere Coding-Agenten denselben Bestand durchsuchen. Manche Integrationen erlauben nur die Suche. Welche auch selbst aufzeichnen, zeigt die [Kompatibilitätstabelle](https://github.com/JuliusBrussee/cavemem#install).

## Bestehendes Setup nachvollziehen

Die folgenden Befehle für das eigenständige Projekt laufen im Terminal mit npm. Die erste Zeile installiert die Kommandozeile global. Die zweite richtet die Claude-Code-Integration ein.

```sh
npm install -g cavemem
cavemem install
cavemem status
cavemem doctor
```

Unter Windows prüfst du mit `where.exe sh`, ob die von den Hooks benötigte Shell erreichbar ist. Bei Git für Windows liegt sie häufig unter `C:\Program Files\Git\bin`. Starte nach einer Änderung am Suchpfad Terminal und Claude Code neu.

## Test mit zwei Agenten

Lass Claude Code im Testprojekt eine Funktion untersuchen. Prüfe mit `cavemem status`, ob neue Einträge hinzukommen. Frage dann in einem zweiten angebundenen Agenten auf demselben Rechner nach der untersuchten Funktion und dem Befund. Ein erfolgreicher Verbindungstest allein belegt noch keine Aufzeichnung.

Für einen gezielten Einstieg mit Claude Code eignet sich auch [Claude-Mem](../plugins/claude-mem.md). Probiere zunächst ein System aus. So kannst du die Herkunft einer Erinnerung und den zusätzlichen Kontextverbrauch besser beurteilen.

## Erfahrungsstand und Quellen

Am 14. Dezember 2026 mit der Projektdokumentation abgeglichen. Die Beispiele sind Vorschläge für den eigenen Test. Ein lokaler Installationstest steht aus.

[Projektstatus, Installation und CLI](https://github.com/JuliusBrussee/cavemem) · [Technischer Aufbau](https://github.com/JuliusBrussee/cavemem/blob/main/CLAUDE.md)

[Zur Bereichsübersicht](README.md)
