# Skills und Plugins unter Windows installieren

Für einen ersten Versuch in Claude Desktop öffnest du **Code**, wählst einen lokalen Projektordner und startest eine **lokale Sitzung**. Die Menünamen unten entsprechen der englischen Oberfläche. Je nach Version siehst du **Plugins** oder **Customize**.

| Was liegt vor? | Geeigneter Weg |
|---|---|
| Ein Plugin im Katalog | Über das Pluszeichen neben der Eingabe installieren |
| Ein einzelner Skill im Katalog oder als ZIP | Über die Seitenleiste zum Konto hinzufügen |
| Ein entpackter Skill mit `SKILL.md` | Im Explorer für dich oder für das Projekt ablegen |
| Ein GitHub-Repository mit Plugin, Hooks oder Dienst | Installationsanleitung des Projekts verwenden |

## Plugin in Claude Code installieren

1. Klicke neben dem Eingabefeld auf **+**.
2. Wähle **Add plugins** oder **Plugins → Browse plugins**. Fehlt der letzte Eintrag, öffne **Plugins → Manage plugins**.
3. Suche beispielsweise nach [Superpowers](../plugins/superpowers.md). Prüfe Anbieter und enthaltene Funktionen. Wähle den Geltungsbereich und installiere das Plugin.
4. Öffne **Plugins → Manage plugins** und prüfe, ob es aktiviert ist. Hier kannst du es auch deaktivieren oder entfernen.

| Auswahl | Wirkung |
|---|---|
| **Local** | Nur für dich in diesem Projekt. Für einen ersten Test geeignet. Die Einstellung steht in `.claude/settings.local.json`. |
| **User** | Für deine Projekte auf diesem Rechner. Die Einstellung steht in `%USERPROFILE%\.claude\settings.json`. |
| **Project** | Gemeinsame Einstellung in `.claude/settings.json`. Nach dem Commit erhalten andere die Konfiguration. Sie müssen das Plugin pro Klon noch installieren. |

Die lokale Desktop-Sitzung und die CLI lesen auf demselben Rechner dieselben Einstellungen. Bei einer **WSL-Sitzung in Desktop** sind Plugins laut Anthropic nicht verfügbar. Lokale und persönliche Plugin-Installationen gelten auch nicht automatisch in Cloud-Sitzungen.

[Desktop-Menüs und Sitzungsarten](https://code.claude.com/docs/en/desktop#install-plugins) · [Installation und Geltungsbereiche](https://code.claude.com/docs/en/plugins/install)

## Skill über die Seitenleiste hinzufügen

- **Aus dem Verzeichnis** öffnest du **Customize → Skills → + → Browse skills** und klickst beim gewünschten Skill auf **Add**.
- **Für eine eigene ZIP-Datei** öffnest du **Plugins → Add → Upload plugin**. Bei der Variante mit **Customize** lautet der Weg **Customize → Skills → + → Create skill → Upload a skill**.

Bei einem Download von GitHub entpackst du zuerst das Archiv. Suche den einzelnen Ordner mit der Datei `SKILL.md` und packe diesen Ordner samt Unterordnern als ZIP. Prüfe vor dem Upload, dass keine Schlüssel oder privaten Projektdateien enthalten sind. Ein vollständiges Plugin kann zusätzlich Hooks oder Dienste benötigen, die beim Kopieren eines Skills fehlen würden.

[Verzeichnis durchsuchen](https://support.claude.com/en/articles/14328846-browse-skills-connectors-and-plugins-in-one-directory) · [Eigene Skills hochladen](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## Einzelnen Skill im Windows-Explorer einrichten

1. Öffne mit **Win + E** den Explorer. Gib für deine persönlichen Skills `%USERPROFILE%` in die Adressleiste ein. Für einen Projektskill öffnest du stattdessen den Projektstamm.
2. Lege dort bei Bedarf den Ordner `.claude` und darin `skills` an. Kopiere den vollständigen Skill-Ordner hinein.
3. Kontrolliere die Struktur. Für einen Ordner namens `mein-skill` muss der Pfad auf `.claude\skills\mein-skill\SKILL.md` enden. Achte auf doppelte Ordnerebenen und die versteckte Endung `.md.txt`.
4. Öffne im Projekt eine lokale Code-Sitzung und gib `/skills` ein. Prüfe Name und Herkunft. Über `/` findest du direkt aufrufbare Skills. Bei einem Plugin kann der Name einen Präfix enthalten.

[Skill-Ordner, Namen und Synchronisierung](https://code.claude.com/docs/en/skills)

## Wenn die Suche kein Ergebnis liefert

Der Katalog hängt von den verfügbaren Marktplätzen und den Freigaben deiner Organisation ab. Die folgenden Projektseiten enthalten die jeweiligen Installationswege. Gib `/plugin` in der interaktiven Claude-Code-CLI ein. `claude plugin`, `npm` und `npx` gehören ins Terminal.

**Fehlt ein GitHub-Plugin im Code-Tab?** [Marktplatz und Installation in PowerShell getrennt prüfen](windows-plugin-fehlt.md).

| Erweiterung | Besonderheit | Repository |
|---|---|---|
| [Ponytail](../plugins/ponytail.md) | Als Plugin installieren und mit `/ponytail-help` prüfen. | [GitHub](https://github.com/DietrichGebert/ponytail) |
| [Taste Skill](../skills/taste-skill.md) | Wahlweise das Plugin oder nur `design-taste-frontend` einrichten. | [GitHub](https://github.com/Leonxlnx/taste-skill) |
| [Claude-Mem](../plugins/claude-mem.md) | Benötigt Hooks und einen Hintergrunddienst. Nach der Installation Claude Code neu starten. | [GitHub](https://github.com/thedotmack/claude-mem) |
| [Cavemem](../werkzeuge/cavemem.md) | Separates npm-Werkzeug. Die eigenständige Entwicklung ist eingefroren. | [GitHub](https://github.com/JuliusBrussee/cavemem) |
| [FreeLLMAPI](../werkzeuge/freellmapi.md) | Separates Modell-Gateway mit eigener Konfiguration. | [GitHub](https://github.com/tashfeenahmed/freellmapi) |

Stand 14. Dezember 2026. Die Menüwege sind anhand der Herstellerdokumentation beschrieben. Ein lokaler Windows-Test steht aus.

[Weitere Tipps](README.md) · [Plugins](../plugins/README.md) · [Skills](../skills/README.md)
