# FreeLLMAPI mit Claude Code ausprobieren

FreeLLMAPI bündelt Zugänge zu mehreren Modellanbietern. Du arbeitest weiter in Claude Code. Welches Modell die Anfrage beantwortet, entscheidet die Konfiguration des Gateways. Ein kostenloses Kontingent bei einem Anbieter verschafft dir damit keinen zusätzlichen Zugriff auf Claude Opus oder Sonnet.

## Eine Sitzung zum Testen

1. Installiere Claude Code sowie Node.js mit npm und npx. Du brauchst ein laufendes FreeLLMAPI-Gateway. Die [Schnellstartanleitung](https://github.com/tashfeenahmed/freellmapi#quick-start) beschreibt die lokale Einrichtung mit Docker.
2. Öffne bei der lokalen Standardinstallation `http://localhost:3001`. Hinterlege unter **Keys** die Schlüssel deiner Anbieter. Lege die Reihenfolge der Ersatzmodelle fest und kopiere den gemeinsamen Schlüssel (Unified API Key) aus dem Dashboard.
3. Starte im Terminal in einem Testordner die folgende Sitzung. Gib bei der Einrichtung die Gateway-Adresse und den gemeinsamen Schlüssel an. Der Launcher übergibt die Einstellungen an den gestarteten Prozess.

```sh
npx freellmapi launch
```

Stelle eine kleine Anfrage, etwa „Antworte nur mit TEST-OK“. Prüfe im Gateway, welches Modell sie verarbeitet hat. Eine passende Antwort allein verrät dir den Anbieter nicht. Beende die Sitzung und starte `claude` wie gewohnt, um wieder deine bisherige Konfiguration zu verwenden.

## Dauerhaft einrichten

Führe die Befehle einzeln im Terminal aus. Prüfe zuerst die Vorschau. Der zweite Befehl schreibt unter anderem die Gateway-Adresse und die Zugangsdaten in `~/.claude/settings.json`.

```sh
npx freellmapi --dry-run setup-claude
npx freellmapi setup-claude
npx freellmapi doctor
```

`doctor` prüft die wirksame Adresse und Erreichbarkeit. Umgebungsvariablen können Dateieinstellungen übersteuern. Bei einem einmaligen Start über `launch` sieht ein zweites Terminal die Variablen des gestarteten Prozesses normalerweise nicht.

**Für die Praxis** empfiehlt das Projekt persönliche Experimente. Verfügbare Modelle, Kontingente und unterstützte Werkzeugaufrufe variieren. Auch ein lokal laufendes Gateway kann Quelltext an externe Anbieter weiterleiten. Verwende für den ersten Test Beispieldaten und halte Schlüssel aus Git heraus.

## Erfahrungsstand und Quellen

Am 14. Dezember 2026 mit der Projektdokumentation abgeglichen. Die Beispiele sind Vorschläge für den eigenen Test. Ein lokaler Installationstest steht aus.

[Projekt](https://github.com/tashfeenahmed/freellmapi) · [CLI und Konfiguration](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/cli/01-generators.md) · [Parallelbetrieb mit Claude-Abo](https://github.com/tashfeenahmed/freellmapi/discussions/1541)

[Zur Bereichsübersicht](README.md)
