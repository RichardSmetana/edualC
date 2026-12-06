# FreeLLMAPI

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

[Zur Bereichsübersicht](README.md)
