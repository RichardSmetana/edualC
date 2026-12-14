# watermarks-remover

Untersucht eigene Texte und Dateien auf unterstützte Herkunftsmerkmale, etwa Unicode-Zeichen oder eingebettete Metadaten. Je nach Format sind unterschiedliche Merkmale prüf- oder entfernbar. Ein leerer Prüfbericht belegt keine menschliche Urheberschaft. Der Skill heißt `remove-ai-marks`.

**Installation im Terminal**

```sh
npx skills add https://github.com/guillaumemeyer/watermarks-remover --skill remove-ai-marks
```

## Lokalen Dienst starten

Der vollständige Skill benötigt zusätzlich den HTTP-Dienst des Projekts. Lade das Repository herunter und richte die im Projekt beschriebenen Abhängigkeiten ein. Öffne PowerShell im entpackten Projektstamm. Mit installiertem Python-Launcher startest du den Dienst unter Windows so:

```powershell
py service/scripts/server.py --host 127.0.0.1 --port 8765
```

Lass das Fenster geöffnet. Teste zunächst eine Kopie einer eigenen Datei. Für reine Textbearbeitung bietet das Projekt auch `clean-user-facing-text` ohne Dienst an.

[Projekt](https://github.com/guillaumemeyer/watermarks-remover) · [Installationsname](https://www.skills.sh/guillaumemeyer/watermarks-remover/remove-ai-marks)

[Zur Bereichsübersicht](README.md)
