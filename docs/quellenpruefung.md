# Quellenprüfung

## Modellwahl, Erweiterungen und GUI-Praxis vom 15. Dezember 2026

Die neuen [Modell- und Verbrauchshinweise](../tipps/modellwahl.md) beziehen sich auf die offizielle Dokumentation zu Befehlen, Aufwand, Kosten und Schnellmodus. Für TokenEconomizer, Context Mode, RTK, Playwright CLI und Impeccable wurden die jeweiligen Projektanleitungen herangezogen. Die [Repository-Liste](repositories.md) enthält die Direktlinks.

Manuelle Beobachtungen zu Impeccable und Ponytail sind in den Artikeln gekennzeichnet. Die übrigen Installationsbeispiele sind keine Zertifizierung der Windows-Kompatibilität. Es liegt kein kontrollierter Leistungsvergleich vor.

## Ergänzung vom 15. Dezember 2026

Die [neuen Praxisleitfäden](../tipps/README.md) unterscheiden dokumentierte Funktionen von empfohlenen Arbeitsweisen. Die Hinweise zu Projektanweisungen, Befehlen und Kontext beziehen sich auf die Claude-Code-Dokumentation. Weitere Quellen stehen direkt bei den Beispielen zu Git, Playwright, PHP und WCAG. Die Befehle zum Anlegen eines Worktrees und zum Übertragen eines Prüfbranches per Bundle wurden in temporären Git-Repositories ausprobiert.

## Stand vom 14. Dezember 2026

Geprüft wurden die von der [Startseite](../README.md) aus verlinkten Markdown-Seiten. Die Quellen stehen beim jeweiligen Thema. Von 50 verschiedenen externen Linkzielen ließen sich 46 direkt einsehen. Die vier übrigen sind unten aufgeführt. Links mit unterschiedlichen Abschnittsankern zählen separat.

## Was wurde abgeglichen?

| Bereich | Grundlage und Ergebnis |
|---|---|
| [Windows](../tipps/windows-skills-plugins.md) | Anthropic beschreibt mehrere Menüvarianten. Konto-Upload, lokale Skill-Ordner und Plugin-Geltungsbereiche sind getrennt erklärt. Die [Windows-Fehlersuche](../tipps/windows-plugin-fehlt.md) unterscheidet Registrierung, Installation und Aktivierung. |
| [Befehle](../befehle/README.md) | Die offizielle Referenz bestätigt die vier Einträge zu Diagnose, Skill-Nutzung, Bericht und Verbrauch. Für `consolidate-memory` ersetzt das Projekt von Myra Agents eine unpassende Quelle. Der Skill ist als Drittanbieterangebot gekennzeichnet. |
| [Plugins](../plugins/README.md) | Installationsnamen und Beispiele mit den Projektanleitungen abgeglichen. Der GIMP-Klon folgt der Entwickleranleitung einschließlich Submodulen. |
| [Skills](../skills/README.md) | Skill-Namen und Installationswege geprüft. Bei `remove-ai-marks` den separaten Dienst ergänzt. |
| [Werkzeuge](../werkzeuge/README.md) | Projektstatus von Cavemem, Demo von Harness² und CLI von FreeLLMAPI abgeglichen. Eine Diskussion mit einer Frage zum Parallelbetrieb wurde als Beleg entfernt. |
| [Vorgehensweisen](../tipps/README.md) | Angaben zu Installation, Kontext, Projektwissen, Browserprüfung und Plugin-Einreichung mit den verlinkten Anleitungen verglichen. Die Beispielaufträge sind eigene Vorschläge. |

## Repository-Links

Das [Verzeichnis](repositories.md) enthält 27 direkt geprüfte GitHub-Repositories und ein GitLab-Projekt. Alle zehn Einzelartikel unter Plugins, Skills und Werkzeuge verlinken ihr jeweiliges Hauptprojekt. Auch in den drei Bereichsübersichten sind die Repositories direkt anklickbar.

## Grenzen

- Die GitLab-Seite von GIMP ließ sich nicht direkt abrufen. Die [Entwickleranleitung von GIMP](https://developer.gimp.org/core/submit-patch/) bestätigt die Adresse.
- Das Entwicklerportal `claude.ai/directory/manage` ist in der [offiziellen Checkliste](https://claude.com/docs/plugins/pre-submission-checklist) verlinkt. Der angemeldete Ablauf wurde nicht geprüft.
- Das GitHub-Profil und das Formular für neue Issues ließen sich im Webabruf nicht direkt öffnen. Sie dienen als Kontaktwege.
- Die Prüfung betrifft die Dokumentation. Es gab keine Installation, keinen lokalen GUI-Test und keinen Test mit API-Schlüsseln. Bei ausführbaren Beispielen wurden Befehle mit den Anleitungen verglichen. Lokale Adressen wie `localhost` sind keine externen Quellen.
