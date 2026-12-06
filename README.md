# edualC · Praxisreferenz für Claude Code

Deutschsprachige Anleitung zu fünf Slash-Befehlen, vier Plugins, drei Agent Skills, FreeLLMAPI, Google Harness² und der Plugin-Einreichung. Jeder Eintrag nennt den Einsatzzweck und verlinkt auf die weiterführende Dokumentation.

**Stand:** 3. Dezember 2026. Die Installationsbeispiele wurden mit der Projektdokumentation abgeglichen. Ein lokaler Funktionstest steht aus.

| Gesucht | Abschnitt |
|---|---|
| Bestehende Software analysieren, testen und schrittweise verbessern | [Praxisleitfaden mit kopierbaren Arbeitsaufträgen](docs/bestehende-software-weiterentwickeln.md) |
| Diagnose, Nutzungsstatistik, Speicher | [Slash-Befehle](#slash-befehle) |
| claude-mem, Ponytail, Superpowers, CLI-Anything | [Plugins](#plugins) |
| Taste Skill, unlazy, watermarks-remover | [Einzelne Skills](#einzelne-skills) |
| Alternatives Modell-Backend | [FreeLLMAPI](#freellmapi) |
| Agenten-Konfigurationen vergleichen | [Google Harness²](#google-harness2) |
| Eigenes Plugin ins Verzeichnis einreichen | [Einreichung](#einreichung) |

**Wo eingeben?** Befehle mit `/` gehören in die laufende interaktive Claude-Code-Sitzung, jeweils als eigene Eingabe. Befehle mit `npx`, `git` oder `uv` gehören ins Terminal. Die `npx`-Beispiele setzen Node.js mit npm voraus. Bei der Auswahl eines Zielagenten im Skills-Installer **Claude Code** wählen.

## Slash-Befehle

| Eingabe in Claude Code | Wann verwenden? | Ergebnis und Verfügbarkeit |
|---|---|---|
| `/insights` | „Bei welchen Aufgaben muss ich Claude oft korrigieren?“ | Erstellt einen HTML-Bericht über die jüngsten Sitzungen auf diesem Rechner, mit Projektarten, Arbeitsmustern und wiederkehrenden Problemen. In Cloud-Sitzungen nicht verfügbar. |
| `/doctor` | Installation, Konfiguration oder Erweiterungen verhalten sich unerwartet. | Der mitgelieferte Diagnose-Skill untersucht unter anderem Einstellungen, Erweiterungen und CLAUDE.md. Vorgeschlagene Korrekturen werden nach Bestätigung angewandt. |
| `/skill-doctor` | Viele Skills sind installiert. Welche belegen Kontext und welche werden tatsächlich genutzt? | Zeigt Kontextbedarf und Nutzungshäufigkeit. Erfordert Claude Code ab 2.1.252 und aktivierten Abruf der Feature-Flags. |
| `/usage` | „Wie weit ist mein Nutzungslimit ausgeschöpft?“ | Zeigt je nach Konto Sitzungskosten, Tariflimits und Aktivitätsstatistiken. Bei unterstützten Gateways können dort erfasste Ausgaben erscheinen. |
| `/consolidate-memory` | Vorhandene Erinnerungen zusammenführen oder veraltete Einträge bereinigen. | Der Name taucht in Community-Quellen auf. Die aktuelle offizielle Befehlsliste führt ihn nicht. In der eigenen Sitzung über `/help` und `/skills` prüfen. Der dokumentierte Befehl `/memory` öffnet die Speicherverwaltung und zeigt Auto-Memory-Einträge an. |

**Wenn ein Befehl fehlt:** Im Terminal mit `claude --version` die CLI-Version feststellen. In derselben Claude-Code-Sitzung mit `/help` die verfügbaren Befehle und mit `/skills` die geladenen Skills prüfen. Bei `/skill-doctor` zusätzlich den Feature-Flag-Abruf berücksichtigen. Für `/consolidate-memory` ist die Installation von claude-mem keine belegte Voraussetzung.

[Anthropic-Befehlsreferenz](https://code.claude.com/docs/en/commands) · [Anthropic-Speicherdokumentation](https://code.claude.com/docs/en/memory) · [Community-Beleg für die Bezeichnung consolidate-memory](https://claudecodemod.com/mods/sidekick)

## Plugins

### claude-mem · Projektwissen über Sitzungen hinweg

Das Plugin erfasst Arbeitsschritte aus Sitzungen, verdichtet sie und stellt später passenden Kontext bereit. Beispiel: In einer neuen Sitzung zu einem Firmwareprojekt nachfragen, warum bei der letzten Fehlersuche ein bestimmter Lösungsweg verworfen wurde. Der Nutzen hängt davon ab, ob die frühere Sitzung bereits erfasst wurde.

```text
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

Nach der Installation Claude Code neu starten, damit die Hooks geladen werden.

[Repository und Funktionsweise](https://github.com/thedotmack/claude-mem) · [Installation](https://github.com/thedotmack/claude-mem/blob/main/docs/public/introduction.mdx)

### Ponytail · Änderungsumfang klein halten

Sinnvoll bei einem klar eingegrenzten Bugfix. Der Skill lenkt Claude auf vorhandene Funktionen, kleine Änderungen und vermeidbare Abstraktionen. Die gewünschte Intensität lässt sich pro Arbeitsphase anpassen.

```text
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

Danach mit `/ponytail lite` beginnen. `/ponytail-help` zeigt die verfügbaren Befehle, `/ponytail off` schaltet den Modus aus. [Repository und Befehle](https://github.com/DietrichGebert/ponytail)

### Superpowers · Größere Änderungen planen, umsetzen und prüfen

Das Plugin bündelt Skills für Anforderungsklärung, Implementierungspläne, testgetriebene Entwicklung und systematisches Debugging. Beispielauftrag: „Plane die automatische Wiederverbindung meines BLE-MIDI-Empfängers. Kläre zuerst das Verhalten bei Verbindungsabbruch und lege dafür überprüfbare Tests fest.“

Installation über Anthropics offiziellen Marketplace:

```text
/plugin install superpowers@claude-plugins-official
```

Alternativer Installationsweg über den Marketplace des Projekts:

```text
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

Als Einstieg dienen die Skills `superpowers:brainstorming` und `superpowers:writing-plans`. [Plugin](https://github.com/obra/superpowers) · [Marketplace mit Installationsbefehlen](https://github.com/obra/superpowers-marketplace)

### CLI-Anything · Bestehende Software per Kommandozeile steuern

Das Plugin analysiert den Quellcode einer Anwendung und erzeugt eine dazu passende CLI. So kann ein Agent wiederkehrende Bedienabläufe skripten. Unter Windows nennt das Projekt Git for Windows oder WSL als Voraussetzung für seine Bash-Aufrufe.

```text
/plugin marketplace add HKUDS/CLI-Anything
/plugin install cli-anything
```

**Konkretes Beispiel mit GIMP:** Im Terminal zuerst den Quellcode holen und Claude im übergeordneten Verzeichnis starten.

```sh
git clone https://gitlab.gnome.org/GNOME/gimp.git gimp
claude
```

Danach in Claude Code `/cli-anything ./gimp` eingeben. Erkennt eine ältere Version den Befehl trotz geladenem Plugin nicht, dokumentiert das Projekt die Form `/cli-anything:cli-anything ./gimp`. [Repository und Schnellstart](https://github.com/HKUDS/CLI-Anything)

## Einzelne Skills

| Projekt | Einsatz | Installation im Terminal |
|---|---|---|
| **Taste Skill** | Frontend-Gestaltung mit einheitlicher Typografie, Bildwahl und Layoutregeln. Für die eigene Website beispielsweise eine bestehende Seite überarbeiten und in mehreren Browserbreiten prüfen lassen. Der Installationsname lautet `design-taste-frontend`. | `npx skills add https://github.com/Leonxlnx/taste-skill --skill design-taste-frontend` |
| **unlazy** | Zerlegt umfangreiche Aufgaben in überprüfbare Teilschritte. Geeignet, wenn der Agent eine Migration vorzeitig für fertig erklärt. Nach Installation beispielsweise `/unlazy tree 3 Prüfe die Migration einschließlich bestehender Konfigurationsdateien` aufrufen. Mit größerer Tiefe wächst der Arbeitsaufwand. | `npx skills add Leonxlnx/unlazy -a claude-code` |
| **watermarks-remover** | Untersucht eigene Texte und Dateien auf unterstützte Herkunftsmerkmale, etwa Unicode-Zeichen oder eingebettete Metadaten. Je nach Format sind unterschiedliche Merkmale prüf- oder entfernbar. Ein leerer Prüfbericht belegt keine menschliche Urheberschaft. Der Skill heißt `remove-ai-marks`. | `npx skills add https://github.com/guillaumemeyer/watermarks-remover --skill remove-ai-marks` |

[Taste Skill](https://github.com/Leonxlnx/taste-skill) · [unlazy](https://github.com/Leonxlnx/unlazy) · [watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) · [Installationsname remove-ai-marks](https://www.skills.sh/guillaumemeyer/watermarks-remover/remove-ai-marks)

## FreeLLMAPI

**tashfeenahmed/freellmapi** verbindet Claude Code mit einem anderen Modell-Backend. Das Projekt bietet einen API-Zugang und einen Konfigurationsgenerator für Claude Code. Die Anfragen laufen bei dieser Konfiguration über das gewählte Gateway. Anbieter, Modell und Kontingent bestimmen, was verfügbar ist.

Zuerst im Terminal die vorgesehenen Änderungen anzeigen:

```sh
npx freellmapi --dry-run setup-claude
```

Für die dauerhafte Einrichtung mit den Zugangsdaten des Dienstes:

```sh
npx freellmapi setup-claude
```

Der Generator sichert die bestehende Konfiguration und schreibt unter anderem Backend-Adresse, Authentifizierung und Modell in `~/.claude/settings.json`. Wer seinen bisherigen Zugang parallel behalten will, findet im Projekt auch den sitzungsbezogenen Modus `launch`. Ein Wechsel beim Erreichen des Abo-Limits erfolgt laut Projektdiskussion manuell.

[Repository](https://github.com/tashfeenahmed/freellmapi) · [CLI-Dokumentation](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/cli/01-generators.md) · [Parallelbetrieb mit Claude-Abo](https://github.com/tashfeenahmed/freellmapi/discussions/1541)

## Google Harness2

**google-research/harness2** ist ein eigenständiges Forschungsframework. Es variiert Komponenten rund um ein Modell, etwa Prompts, Werkzeuganweisungen und Speicher. Es untersucht, welche Änderungen bei einer Aufgabe helfen und welche Erkenntnisse auf spätere Aufgaben übertragbar sind. Die Modellgewichte bleiben dabei gleich.

**Lokale Demo unter Linux** mit Git, Python 3.12 und `uv`. Sie benötigt keine Modell-Zugangsdaten.

```bash
git clone https://github.com/google-research/harness2.git
cd harness2
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

Die Demo schreibt ihre Ergebnisse nach `runs/demo`. Modellgestützte Benchmarks haben zusätzliche Abhängigkeiten und können API-Kosten verursachen. [Repository und Demo](https://github.com/google-research/harness2) · [Benchmark-Setup](https://github.com/google-research/harness2/blob/main/docs/SETUP.md)

## Einreichung

`pre-submission-checklist` ist der Seitenname der **offiziellen Checkliste für die Einreichung ins Claude-Pluginverzeichnis**. Sie ist eine Dokumentationsseite. Ein gleichnamiger Claude-Code-Slash-Befehl ist durch diese Quelle nicht belegt.

1. Im Entwicklerportal das Plugin zur Einreichung auswählen und **Validate** ausführen.
2. Gemeldete Befunde anhand der Checkliste den betroffenen Plugin-Dateien zuordnen und beheben.
3. Nach der Einreichung berücksichtigt das Verzeichnis neue Commits des gewählten Branches oder Tags. Dabei läuft zusätzlich ein Sicherheitsscan.

[Offizielle Checkliste mit Befunden und Abhilfen](https://claude.com/docs/plugins/pre-submission-checklist) · [Entwicklerportal](https://claude.ai/directory/manage)

## Projektinformationen und Mitarbeit

| Feld | Angabe |
|---|---|
| Zielgruppe | Deutschsprachige Entwickler und Administratoren, die Claude Code einrichten oder erweitern |
| Projektpflege | [Richard Smetana](https://github.com/RichardSmetana) |
| Korrekturen und Ergänzungen | [Issue eröffnen](https://github.com/RichardSmetana/edualC/issues/new) oder einen Pull Request mit Quelle und betroffener Claude-Code-Version einreichen |
| Lizenz | [MIT](LICENSE) |

Die eigenen Texte und Beispiele dieses Repositorys dürfen auch kommerziell genutzt, verändert und weitergegeben werden. Bei Kopien oder wesentlichen Auszügen müssen der Copyright- und der Lizenzhinweis erhalten bleiben. Für die verlinkten Drittprojekte gelten deren jeweilige Lizenzen.
