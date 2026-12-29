<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/RichardSmetana/edualC@00007e286dc8b806fd5b904b19075547b6ce27eb/assets/edualC-logo.png" alt="edualC – Claude Code Tipps &amp; Tools" width="640">
</p>

# edualC · Tipps für Claude Code

Wie richtest du Claude Code unter Windows ein? Welche Regeln gehören in die `CLAUDE.md`? Wie vergleichst du den Tokenverbrauch zweier Modelle? Hier findest du deutschsprachige Schritt-für-Schritt-Anleitungen, kopierbare Vorlagen und Links zu den Originalprojekten.

**Direkt einsteigen** · [Erste Sitzung](tipps/erste-sitzung.md) · [Windows-Einrichtung](tipps/windows-skills-plugins.md) · [CLAUDE.md-Vorlage](vorlagen/CLAUDE.md.example) · [Modellwahl und Kosten](tipps/modellwahl.md)

| Bereich | Was finde ich dort? |
|---|---|
| [Allgemeine Tipps und Vorgehensweisen](tipps/README.md) | Arbeitsabläufe, Tests, Projektwissen und kopierbare Prompts |
| [Befehle](befehle/README.md) | Slash-Befehle mit Zweck und Verfügbarkeit |
| [Plugins](plugins/README.md) | Erweiterungen mit Installation und Einsatzbeispielen |
| [Skills](skills/README.md) | Einzelne Arbeitsweisen für Gestaltung, Analyse und Dateiprüfung |
| [Werkzeuge und Integrationen](werkzeuge/README.md) | Modell-Gateways und Forschungswerkzeuge |

[Alle externen Repositories mit Direktlinks](docs/repositories.md)

## Mit Claude Code an bestehender Software arbeiten

Beginne mit der [ersten Bestandsaufnahme](tipps/erste-sitzung.md). Halte geprüfte Einstiegspunkte und Testbefehle in der [CLAUDE.md](tipps/claude-md.md) fest. Die [CLAUDE.md.example](vorlagen/CLAUDE.md.example) kannst du dafür in dein Projekt kopieren und anpassen.

- **Datensicherung prüfen** · [Restore, Uploadgrenzen und API-Fehler diagnostizieren](tipps/upload-und-restore.md)
- **Handbücher pflegen** · [Aus gemeinsamen Quellen mehrere Handbücher erzeugen und prüfen](tipps/dynamische-dokumentation.md)
- **Praxisbericht** · [Wie Claude Code und GPT-6.3 Astra Planung, Umsetzung und Review aufteilen](tipps/arbeitsteilung.md)
- **Auftrag planen** · [Entwicklungsablauf](docs/bestehende-software-weiterentwickeln.md) und [Sitzungsübergabe](tipps/sitzungen.md)
- **Fehler reproduzieren** · [Testumgebung isolieren](tipps/testisolation.md) und [Grenzfälle mit Testdaten prüfen](tipps/regressionstests.md)
- **Änderung abnehmen** · [Oberflächen vergleichen](tipps/ui-audit.md), [Wiederherstellung prüfen](tipps/wartung.md) und [Commits trennen](tipps/git-und-hygiene.md)

## Hybride KI-Entwicklung

- [OpenCode, Ollama, Claude, Codex und OpenRouter kombinieren](tipps/hybride-ki-architektur.md) · Agenten, Datenschutz, Modellwahl und Speicherbudgets für lokale KI-Server

## Schneller arbeiten und den Verbrauch vergleichen

- [Braucht Sonnet mehr Tokens als Opus?](tipps/modellwahl.md) · Modellwahl, Aufwand und ein Messblatt für zwei Testläufe
- [Eigene Skills erstellen](skills/eigene-skills.md) · [Kopiervorlage für den UI-Vergleich](vorlagen/ui-vergleich/SKILL.md.example)
- [Welche Vorschläge eines UI-Reviews sollte ich übernehmen?](tipps/ui-entscheidungen.md) · Belege prüfen und Fachentscheidungen schützen

## Welche Erweiterung passt zu meiner Aufgabe?

| Aufgabe | Einstieg | Repository |
|---|---|---|
| Gestaltung kritisieren und gezielt verbessern | [Impeccable](skills/impeccable.md) | [GitHub](https://github.com/pbakaus/impeccable) |
| Einzelne Browserabläufe schnell prüfen | [Playwright CLI](werkzeuge/playwright-cli.md) | [GitHub](https://github.com/microsoft/playwright-cli) |
| Befehlsausgaben vor der Übergabe an Claude kürzen | [RTK](werkzeuge/rtk.md) | [GitHub](https://github.com/rtk-ai/rtk) |
| Große Werkzeugausgaben gezielt durchsuchen | [Context Mode](plugins/context-mode.md) | [GitHub](https://github.com/mksglu/context-mode) |
| Wiederholte Einarbeitung und Fehlversuche reduzieren | [TokenEconomizer](plugins/tokeneconomizer.md) | [GitHub](https://github.com/microsoft/TokenEconomizer) |
| Ein anderes Modell für eine Sitzung ausprobieren | [FreeLLMAPI](werkzeuge/freellmapi.md) | [GitHub](https://github.com/tashfeenahmed/freellmapi) |
| Frühere Entscheidungen in Claude Code wiederfinden | [Claude-Mem](plugins/claude-mem.md) | [GitHub](https://github.com/thedotmack/claude-mem) |
| Einen Fehler mit möglichst wenig zusätzlichem Code beheben | [Ponytail](plugins/ponytail.md) | [GitHub](https://github.com/DietrichGebert/ponytail) |
| Gespeicherte Beobachtungen mit mehreren Agenten nutzen | [Cavemem](werkzeuge/cavemem.md) · eigenständiges Projekt eingefroren | [GitHub](https://github.com/JuliusBrussee/cavemem) |
| Schrift und Layout im Browser vergleichen | [Taste Skill](skills/taste-skill.md) | [GitHub](https://github.com/Leonxlnx/taste-skill) |

## Häufige Fragen

- [Warum sehe ich den Marktplatz in PowerShell, aber das Plugin fehlt in Claude Desktop?](tipps/windows-plugin-fehlt.md)
- [Wie installiere ich Skills und Plugins in der Windows-Oberfläche?](tipps/windows-skills-plugins.md)
- [Warum zeigt die Tabelle 100 € und −90 €, aber eine Summe von 190 €?](tipps/formatierung.md)
- [Was wurde bei einem Speicherfehler tatsächlich geschrieben?](tipps/speicherfehler.md)
- [Was machen Copy, Review, Audit und Board bei Ponytail?](plugins/ponytail.md#die-leiste-in-claude-code)
- [Welche doppelten Schaltflächen kann ich entfernen?](tipps/ui-duplikate.md)
- [Wie prüfe ich, was beim Leeren eines Datenbestands erhalten bleibt?](tipps/wartung.md#was-muss-nach-dem-leeren-erhalten-bleiben)
- [Wie entwickle ich eine bestehende Anwendung schrittweise weiter?](docs/bestehende-software-weiterentwickeln.md)
- [Wie spare ich Tokens?](docs/bestehende-software-weiterentwickeln.md#tokenverbrauch-begrenzen)
- [Wie erinnert sich Claude in der nächsten Sitzung an Entscheidungen?](docs/bestehende-software-weiterentwickeln.md#wissen-über-sitzungen-erhalten)
- [Warum funktioniert meine Claude-Code-Installation nicht wie erwartet?](befehle/doctor.md)
- [Welcher Skill verbraucht Kontext und wird selten benutzt?](befehle/skill-doctor.md)
- [Wie richte ich ein anderes Modell-Backend ein?](werkzeuge/freellmapi.md)

**Suchen:** Über GitHubs Dateisuche (Taste `t` auf der Repository-Seite) findest du Namen wie `superpowers` oder `skill-doctor`. Für Stichwörter im Text kannst du in der GitHub-Suche beispielsweise `repo:RichardSmetana/edualC Tokenverbrauch` eingeben.

## Projektinformationen und Mitarbeit

Eigene Erkenntnisse lassen sich mit der [Anleitung für neue Einträge](CONTRIBUTING.md) ergänzen. Den Umfang der [Quellenprüfung](docs/quellenpruefung.md) und die Grenzen der Prüfung kannst du separat nachlesen.

| Feld | Angabe |
|---|---|
| Zielgruppe | Deutschsprachige Entwickler und Administratoren, die Claude Code einrichten oder erweitern |
| Projektpflege | [Richard Smetana](https://github.com/RichardSmetana) |
| Korrekturen und Ergänzungen | [Issue eröffnen](https://github.com/RichardSmetana/edualC/issues/new) oder einen Pull Request mit Quelle und betroffener Claude-Code-Version einreichen |
| Lizenz | [MIT](LICENSE) |

Die eigenen Texte und Beispiele dieses Repositorys dürfen auch kommerziell genutzt, verändert und weitergegeben werden. Bei Kopien oder wesentlichen Auszügen müssen der Copyright- und der Lizenzhinweis erhalten bleiben. Für die verlinkten Drittprojekte gelten deren jeweilige Lizenzen.
