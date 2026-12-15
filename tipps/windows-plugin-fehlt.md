# Marktplatz in PowerShell sichtbar, Plugin fehlt in Claude Desktop

Ein Marktplatz ist ein Katalog. Sein Eintrag sagt noch nichts darüber aus, ob ein bestimmtes Plugin installiert und aktiv ist. Öffne PowerShell im Projektordner und vergleiche die beiden Listen.

```powershell
claude plugin marketplace list
claude plugin list
```

| Beobachtung | Nächster Schritt |
|---|---|
| PowerShell erkennt `claude` nicht | [CLI und Suchpfad prüfen](#cli-und-suchpfad-prüfen) |
| Der gewünschte Marktplatz fehlt | [Quelle hinzufügen](#quelle-und-plugin-einrichten) |
| Nur der Marktplatz erscheint | Die Zeile mit `claude plugin install` für das gewünschte Plugin ausführen |
| Das Plugin erscheint | Bei `Scope` den Geltungsbereich und bei `Status` die Aktivierung prüfen. Dann [die Sitzung kontrollieren](#in-der-app-prüfen). |

## Wo gebe ich was ein?

- **Claude Desktop unter Windows** bietet im lokalen Code-Tab neben der Eingabe **+ → Add plugins** oder **+ → Plugins → Browse plugins**. Prüfe bei Bedarf **Manage plugins**. Ist das Plugin im Katalog verfügbar, kannst du es dort installieren.
- **PowerShell** führt Befehle aus, die mit `claude plugin` beginnen. Diesen Weg kannst du auch verwenden, wenn die App kein Feld zum Hinzufügen eines GitHub-Marktplatzes anbietet.
- **Interaktive Claude-Code-CLI** startest du in PowerShell mit `claude`. Dort gibst du Slash-Befehle wie `/plugin` selbst ein. Wenn der Desktop-Chat eine solche Zeile als Nachricht beantwortet, ist damit keine Installation bestätigt.

## CLI und Suchpfad prüfen

```powershell
Get-Command claude -All
$env:Path -split ';'
```

Findet PowerShell keinen Befehl, fehlt die CLI möglicherweise oder ihr Ordner steht nicht im Suchpfad. Eine installierte Desktop-App allein belegt keine erreichbare CLI. In PowerShell heißt die Variable `$env:Path`, in cmd.exe `%PATH%` und in Bash `$PATH`.

Fehlt die CLI, kannst du sie mit WinGet installieren. Öffne anschließend ein neues PowerShell-Fenster.

```powershell
winget install Anthropic.ClaudeCode
```

```powershell
claude --version
```

Erst wenn eine Versionsnummer erscheint, mit den Plugin-Befehlen fortfahren. Ohne WinGet helfen die [offiziellen Installationswege für Windows](https://code.claude.com/docs/en/setup).

## Quelle und Plugin einrichten

Prüfe bei Drittanbietern vorab den Herausgeber, die Dateien unter `.claude-plugin/` sowie vorhandene Hooks und die aufgerufenen Skripte. Hooks können automatisch laufen. Nutze zum Ausprobieren ein Testprojekt ohne vertrauliche Daten.

Wähle ein Beispiel. Führe die Zeilen einzeln in PowerShell aus. Ist die Quelle bereits registriert, überspringe die erste Zeile. Die Beispiele installieren das Plugin für dein Benutzerkonto auf diesem Rechner. Für einen Versuch nur im aktuellen Projekt ersetze `--scope user` durch `--scope local`. Der Geltungsbereich des Plugins und die Registrierung der Quelle sind getrennte Einstellungen.

### Taste Skill

[Repository prüfen](https://github.com/Leonxlnx/taste-skill) · [Anwendungsbeispiel](../skills/taste-skill.md)

```powershell
claude plugin marketplace add Leonxlnx/taste-skill
claude plugin install taste-skill@taste-skill --scope user
```

### Ponytail

[Repository prüfen](https://github.com/DietrichGebert/ponytail) · [Anwendungsbeispiel](../plugins/ponytail.md)

```powershell
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail --scope user
```

Bei `ponytail@ponytail` steht links vom `@` der Plugin-Name und rechts der registrierte Marktplatzname. Die beiden Namen können unterschiedlich sein.

## Plugin aktiv, aber der Start-Hook scheitert

Ein installierter Marktplatz, ein aktiviertes Plugin, ein geladener Skill und ein erfolgreich ausgeführter Hook sind vier verschiedene Prüfungen. Lies zuerst die Fehlermeldung. Ruft der Hook `node` auf, prüfe in einer neuen PowerShell:

```powershell
Get-Command node -All
node --version
```

Prüfe bei einem Bash-Hook in Git Bash zusätzlich `command -v node` und `node --version`. Fehlt Node.js, prüfe die benötigte Version. Wenn die LTS-Version geeignet ist, kannst du sie mit `winget install OpenJS.NodeJS.LTS` installieren. Beende danach die Desktop-App vollständig und starte sie neu. Ein bereits laufender Prozess kann den alten Suchpfad behalten.

Prüfe in einer neuen Sitzung, ob der Start-Hook jetzt ohne Fehlermeldung läuft. Ein manuell erfolgreicher Test mit geändertem PATH belegt nur diesen Test. Diese Unterscheidung war bei [Ponytail](../plugins/ponytail.md) in einer Windows-Installation entscheidend.

Bei einem lokal kopierten Skill prüfe zusätzlich den direkten Pfad zum Einstieg, etwa `Test-Path "$HOME\.claude\skills\impeccable\SKILL.md"`. Eine zusätzliche Verzeichnisebene nach dem Entpacken kann die Erkennung verhindern. Wenn Claude selbst eine Antwort liefert, obwohl der Skill fehlt, dokumentiere diesen Lauf separat.

## In der App prüfen

1. Kontrolliere in PowerShell mit `claude plugin list`, ob das Plugin aktiviert ist. Bei einer abgebrochenen Installation mit **Strg+C** prüfe zuerst diese Liste.
2. Öffne in Claude Desktop eine neue **lokale Code-Sitzung** im selben Projekt. Lokale Desktop-Sitzungen und die CLI nutzen auf demselben Rechner die gleichen Einstellungen. Eine Cloud- oder WSL-Sitzung ist für diesen Vergleich ungeeignet.
3. Prüfe **Plugins → Manage plugins**. Falls deine Sitzung Slash-Befehle unterstützt, kannst du Änderungen mit `/reload-plugins` laden und mit `/skills` nach dem Skill suchen. Achte auch auf den angezeigten Anbieter oder Namenspräfix.
4. Suche bei Taste Skill nach `design-taste-frontend`. Bei Ponytail kannst du mit `/ponytail-help` die Befehlshilfe aufrufen. Das prüft, ob die Sitzung die Erweiterung kennt. Für eine Bewertung der Ergebnisse brauchst du zusätzlich eine konkrete Testaufgabe.

## Typische Meldungen

| Meldung | Bedeutung und Abhilfe |
|---|---|
| `Plugin "marketplace" not found` | Bei `claude plugin install marketplace add …` wird „marketplace“ als Plugin-Name gelesen. Verwende die beiden getrennten Befehle im Beispiel. |
| `SSH not configured, cloning via HTTPS` | Git wechselt auf HTTPS. Prüfe die abschließende Erfolgs- oder Fehlermeldung. |
| `userConfig options not yet set` | Nach einer erfolgreichen Installation sind noch Einstellungen offen. Anzahl und Optionen hängen von der Version ab. Wenn die CLI für Ponytail dazu auffordert, öffne mit `claude` die interaktive Sitzung und gib dort `/plugin configure ponytail@ponytail` ein. |

### Marktplatz wieder entfernen

Nur wenn du die Quelle bewusst entfernen möchtest, prüfe zuerst mit `claude plugin marketplace list` ihren registrierten Namen. Das Entfernen kann auch daraus installierte Plugins deinstallieren. Für den Marktplatz mit dem Namen `taste-skill` lautet der PowerShell-Befehl:

```powershell
claude plugin marketplace remove taste-skill
```

## Quellen und Prüfstand

[Desktop-Menüs](https://code.claude.com/docs/en/desktop#install-plugins) · [Marktplätze und Plugins](https://code.claude.com/docs/en/plugins/install) · [Slash-Befehle](https://code.claude.com/docs/en/commands)

Stand 14. Dezember 2026. Die Installationswege wurden mit der Dokumentation abgeglichen. Die Meldungen sind gekürzte Praxisbeispiele. Der Konfigurationsaufruf folgt dem Hinweis der jeweiligen CLI-Version. Eine eigene Installation und ein GUI-Test stehen aus.

[Windows-Grundlagen](windows-skills-plugins.md) · [Weitere Tipps](README.md)
