# Mit Claude Code mehrere Handbücher aus einem Repository erstellen

Eine neue Exportfunktion betrifft oft mehrere Lesergruppen. Interessenten wollen wissen, welche Formate es gibt. Anwender brauchen die Klickfolge. Wer die Anwendung betreut, muss Berechtigungen prüfen können. Für den Serverbetrieb ist der Speicherort relevant. Pflege die gemeinsamen Fakten einmal und wähle pro Handbuch die passenden Abschnitte aus.

## Aufbau und Pflege

1. **Bestand erfassen.** Lass Claude vorhandene Anleitungen, Tests und die sichtbaren Funktionen abgleichen. Halte Widersprüche fest. Ein alter Installationsbericht kann längst ersetzte Arbeitsschritte enthalten.
2. **Bausteine anlegen.** Gib jeder Funktion eine stabile ID, Quellen, Zielgruppen und einen Prüfstatus. Verknüpfe möglichst konkrete Funktionen oder Konfigurationsschlüssel. Ein Hash der gesamten Anwendung erzeugt bei jeder kleinen Änderung zu viele Prüffälle.
3. **Aufgaben trennen.** Ein Skript liest technische Fakten aus. Claude formuliert Anleitungen. Menschen prüfen die beschriebenen Abläufe. Der reguläre Build verwendet versionierte Texte und lokale Werkzeuge ohne KI-Aufruf.
4. **Gezielt aktualisieren.** Lass dir bei Änderungen die betroffenen IDs ausgeben. Gib Claude nur die relevanten Texte und die geänderten Quellen. Bestätige einen Abschnitt erst nach Prüfung. Änderungen an gemeinsam genutzten Vorlagen, Bildern und Schriften müssen den Cache aller betroffenen Bücher ungültig machen.
5. **Ausgaben erstellen.** Eine mögliche Kombination ist Python für die Steuerung, Markdown und YAML für Texte und Reihenfolge, Typst für PDF sowie Pandoc für weitere Formate. Halte die Werkzeuge getrennt von den Abhängigkeiten der Anwendung.

## Was bedeutet „vollständig“?

| Prüfung | Was du daraus ableiten kannst |
|---|---|
| Automatisch erfasst | Das Element steht im Inventar. |
| Beschrieben | Es gibt eine redaktionelle Erklärung. |
| Mit dem Quellcode abgeglichen | Die angegebene Implementierung wurde geprüft. |
| Fachlich bestätigt | Jemand hat den Ablauf in einer passenden Testumgebung nachvollzogen und das Ergebnis festgehalten. |

Beispiel aus einem Testlauf mit 522 erfassten Elementen. Für 438 gab es eine Erklärung, 84 standen nur im automatisch erzeugten Verzeichnis. Das ergibt 84 % redaktionelle Abdeckung. Für die fachliche Prüfung lag noch keine Bestätigung vor. Weise für jedes Handbuch aus, welche Elemente überhaupt erwartet werden. Fehlt diese Liste, bleibt die Quote offen.

## Abnahme vor einem Release

- Baue alle Formate in einer sauberen Kopie ohne alte Ausgaben. Vergleiche anschließend den inkrementellen Build mit dem vollständigen Lauf.
- Teste den Standardpfad und einen externen Ausgabeordner. Wenn Typst die Eingabedatei außerhalb des Projektstamms ablehnt, erzeuge die Zwischenprodukte innerhalb des Projekts und kopiere nur fertige Dateien ans Ziel.
- Teste auch ein Quellarchiv ohne Git-Historie. Übergib Version, Commit und Stichtag beim Export oder kennzeichne fehlende Angaben. Ein technischer Ersatzwert wie der 1. Januar 1980 gehört nicht aufs Titelblatt.
- Prüfe bei PDFs Seitenformat, Text, Lesezeichen und gerenderte Seiten mit großen Tabellen oder Screenshots. Text auf jeder Seite schließt abgeschnittene Inhalte nicht aus.
- Prüfe in HTML lokale Sprungziele und Bilder. Öffne die Ausgabe auch ohne Netzwerk. Vergleiche Markdown mit dem letzten geprüften Stand und untersuche Änderungen an Metadaten gesondert.
- Erzeuge Screenshots ausschließlich mit synthetischen Testdaten. Prüfe auch eingebettete Bilder, QR-Codes und Dateieigenschaften vor der Veröffentlichung.
- Provoziere einen Fehler in einer Testkopie, etwa durch Entfernen eines verlinkten Bildes. Die Prüfung muss den betroffenen Baustein melden.

## Prüfstatus und Cache in derselben Sitzung

Prüfe insbesondere Abläufe, in denen ein Generator einen Freigabestatus liest, eine Bestätigung speichert und danach im selben Prozess nochmals den Status abfragt. Ein veralteter In-Memory-Cache kann weiterhin den vorherigen Wert liefern, obwohl die Datei korrekt aktualisiert wurde.

- Teste die Zustandsänderung mit anschließendem erneuten Lesen **ohne Prozessneustart**.
- Vergleiche das Ergebnis mit einem neuen Prozess und mit einem vollständigen Neuaufbau.
- Unterscheide die automatisch inventarisierten, nur im Inventar aufgeführten und redaktionell beschriebenen Einträge. Markiere eine fehlende fachliche Abnahme ausdrücklich.
- Unterscheide bei PDF-Kontrollen eine gerenderte Seitenübersicht (z. B. Kontaktbogen), die Kontrolle ausgewählter Seiten in Originalgröße und eine vollständige visuelle Seitenprüfung. Protokolliere welche Prüfung tatsächlich erfolgt ist.

## Kurze Ergänzung für CLAUDE.md

```markdown
Bei Änderungen an sichtbaren Funktionen, Konfiguration und Betrieb:
- Ermittle über den Dokumentationsindex die betroffenen Kapitel.
- Aktualisiere gemeinsame Fakten und zielgruppenspezifische Schritte.
- Markiere zu erneuernde Screenshots und offene fachliche Prüfungen.
- Führe die dokumentierten Tests und den Handbuch-Build aus.
- Melde geprüfte Formate, Abweichungen und ungetestete Abläufe.
- Bearbeite die Quellen. Generierte Ausgaben werden beim Bau ersetzt.
```

## Kopierbarer Prüfauftrag

> Prüfe den Dokumentationsgenerator in einer isolierten Kopie ohne Produktivdaten. Ermittle zuerst aus der Projektanleitung die verfügbaren Befehle. Führe die Tests und einen vollständigen Build aus. Vergleiche vorhandene und neue Dokumente pro Format. Prüfe Pfade, Versionsdaten, interne Links, Abbildungen und PDF-Layout. Teste eine gezielte Quelländerung und einen fehlenden Verweis. Nenne je Befund den reproduzierbaren Auslöser, die betroffenen Bücher und einen Korrekturvorschlag. Lass fachliche Freigaben unverändert. Veröffentliche nichts.

[Zur Übersicht](../README.md) · [Testumgebung isolieren](testisolation.md) · [Regressionstests](regressionstests.md)
