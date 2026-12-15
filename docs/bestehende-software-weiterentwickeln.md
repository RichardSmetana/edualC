# Bestehende Software mit Claude Code weiterentwickeln

Wähle für den ersten Durchgang eine Aufgabe, die ein Benutzer tatsächlich erledigt. Verfolge sie von der Eingabe bis zum sichtbaren Ergebnis. Ein kleiner, vollständig geprüfter Ablauf liefert eine belastbare Grundlage für die nächste Änderung. Dieses Vorgehen funktioniert für Webanwendungen, Desktopprogramme, APIs und Kommandozeilenwerkzeuge.

## Praxisbeispiel für einen vollständigen Durchgang

Eine Übersicht meldet zwei offene Vorgänge. Beim Klick erscheinen ebenfalls zwei Zeilen. Ist der Fehler damit behoben? Erst der Vergleich der beiden IDs zeigt, ob die richtigen Vorgänge sichtbar sind.

1. Lies die [Projektanweisungen](../tipps/claude-md.md) und grenze den [Auftrag](../tipps/sitzungen.md) auf diesen Benutzerweg ein.
2. Erzeuge in einer [isolierten Testkopie](../tipps/testisolation.md) zwei offene und einen abgeschlossenen Vorgang. Setze vorher eine Suche ohne Treffer.
3. Prüfe [Kartenklick, Direktaufruf und Nullfall](../tipps/regressionstests.md). Leite die erwarteten IDs aus den Testdaten ab. Verwende dafür keine Filterfunktion der Anwendung.
4. Kontrolliere in der [Oberfläche](../tipps/ui-audit.md), ob der Link zum Zurücksetzen auch bei leerer Liste anklickbar bleibt.
5. Übernimm [Fix und Regressionstest gemeinsam](../tipps/git-und-hygiene.md). Änderungen an [Backup oder Bereinigung](../tipps/wartung.md) erhalten einen eigenen Auftrag.

## Vom Istzustand zur geprüften Änderung

| Schritt | Vorgehen | Ergebnis |
|---|---|---|
| 1. Bestand aufnehmen | Projektanweisungen und vorhandene Tests lesen. Einstiegspunkt, zuständige Module, Datenzugriffe und Startbefehle für den gewählten Ablauf ermitteln. | Kurze Zuordnung mit Dateipfaden. Vermutungen und offene Fragen sind gekennzeichnet. |
| 2. Verhalten beobachten | Den Ablauf mit definierten Testdaten über den normalen Einstieg ausführen. Eingabe, Systemzustand, erwartetes und tatsächliches Ergebnis festhalten. | Reproduzierbares Beispiel samt Version oder Commit. Ist die Ausführung blockiert, den fehlenden Bestandteil nennen. |
| 3. Abnahme definieren | Ein konkretes Problem nach Nutzerwirkung auswählen. Das gewünschte Verhalten so formulieren, dass ein anderer Mensch es überprüfen kann. | Ein Abnahmekriterium und der kleinste aussagekräftige Test. |
| 4. Änderung umsetzen | Bei einem Fehler zuerst den Test am alten Stand ausführen. Prüfen, ob er aus dem erwarteten Grund fehlschlägt. Anschließend die Ursache beheben und denselben Test wiederholen. | Nachvollziehbarer Vorher-Nachher-Vergleich samt kleiner, prüfbarer Änderung. |
| 5. Gesamtverhalten prüfen | Den Benutzerweg erneut ausführen und angrenzende Fälle prüfen. Vor dem Zusammenführen die vorhandenen relevanten Tests, Builds und CI-Prüfungen laufen lassen. | Testergebnisse, verbleibende Risiken und eine klare Entscheidung über die Freigabe. |
| 6. Wissen sichern | Änderung und Regressionstest gemeinsam committen. Neue fachliche Regeln, Architekturentscheidungen und den nächsten Schritt an der vereinbarten Stelle festhalten. | Eine neue Sitzung kann die Arbeit anhand des Repositorys fortsetzen. |

**Beispiel für ein Abnahmekriterium:** Eine Nutzerin filtert eine Liste, öffnet einen Eintrag und kehrt zurück. Filter und ausgewählte Seite bleiben erhalten. Für eine CLI lässt sich dasselbe Prinzip auf einen Import anwenden: Bei einer fehlerhaften Eingabedatei liefert das Programm den vereinbarten Fehlerstatus und lässt die vorhandenen Daten intakt.

## Fehler und UI gezielt prüfen

| Fragestellung | Geeignete Prüfung |
|---|---|
| Liefert eine Berechnung auch an Grenzwerten das richtige Ergebnis? | Tabellarische Unit-Tests mit fachlich begründeten Sollwerten. |
| Bleiben Daten bei Fehlern, Wiederholung oder Migration konsistent? | Integrationstest mit isolierter Datenbank, repräsentativem Altbestand und überprüftem Endzustand. |
| Lässt sich eine Aufgabe über die ausgelieferte Oberfläche erledigen? | Ein End-to-End-Test über Browser, Desktopoberfläche, API oder CLI, passend zum Produkt. |
| Wirken zwei Menüpunkte redundant? | Ziel, Parameter, Filter, Berechtigungen und Rücksprungverhalten vergleichen, bevor ein Zugang entfällt. |
| Ist die Oberfläche besser bedienbar? | Eine typische Aufgabe vor und nach der Änderung durchführen. Klickwege, Tastaturfokus, Verständlichkeit von Fehlern und Bedienung bei kleiner Fensterbreite prüfen. Screenshots unter gleichen Bedingungen ergänzen den Funktionstest. |

### Führt die Kennzahl zur richtigen Liste?

Wenn eine Übersichtskarte „3 offene Vorgänge“ anzeigt, können in der Zielliste trotzdem drei falsche Datensätze stehen. Ein belastbarer Browser-Test verwendet gemischte Beispieldaten mit bekannten IDs. Er setzt zunächst störende Filter, klickt auf die Karte und vergleicht Anzahl **und** IDs mit den erwarteten Vorgängen. Fehlende, zusätzliche und doppelte IDs getrennt ausgeben. Bei paginierten Listen unterscheiden, ob die Kennzahl alle Treffer oder nur die aktuelle Seite zählt.

Einen Direktlink in einem neuen Tab desselben Browserkontexts als erste Adresse laden. So bleiben dauerhaft gespeicherte Filter erhalten, ohne dass ein vorheriger Aufruf der Zielroute sie schon bereinigt hat. Prüfen, welche Filter tatsächlich gespeichert werden. Ein nur im Arbeitsspeicher gehaltener Filter lässt sich beim Kartenklick im ursprünglichen Tab testen.

## Werkzeuge nach Bedarf einsetzen

- **Superpowers** unterstützt die Planung größerer Änderungen und die systematische Fehlersuche. Für einen isolierten Fehler genügen häufig Reproduktion, Test und Korrektur. [Projekt und Installation](https://github.com/obra/superpowers)
- **Playwright CLI** eignet sich für die interaktive Prüfung von Weboberflächen. Einen dauerhaft wichtigen Benutzerweg als automatisierten Test im Projekt ablegen und in CI ausführen. Bei APIs, CLI- oder Desktopprogrammen die bereits vorhandenen Testwerkzeuge der Plattform verwenden. [Playwright CLI](https://github.com/microsoft/playwright-cli)
- **Claude Codes `/code-review`** eignet sich für einen zweiten Blick auf folgenreiche Änderungen, etwa an Berechtigungen oder Datenhaltung. Die Befunde anhand von Code und Tests prüfen. [Befehlsreferenz](https://code.claude.com/docs/en/commands)
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) kann bei einem abgegrenzten Webdesign-Durchgang helfen. [Ponytail](https://github.com/DietrichGebert/ponytail) ist sinnvoll, wenn kleine Aufträge regelmäßig zu großen Umbauten führen. [unlazy](https://github.com/Leonxlnx/unlazy) unterstützt vertiefte Untersuchungen. [claude-mem](https://github.com/thedotmack/claude-mem) hilft bei der Suche nach früherem Sitzungskontext. Diese Erweiterungen einzeln ergänzen, sobald ein konkreter Bedarf besteht. [Plugins](../plugins/README.md) · [Skills](../skills/README.md)

## Wissen über Sitzungen erhalten

Vorhandene Projektdateien und den bestehenden Issue-Tracker weiterverwenden. Bei einem Projekt ohne Dokumentation genügt folgender Einstieg:

| Ablage | Was dort hingehört |
|---|---|
| `CLAUDE.md` | Kurze, dauerhafte Arbeitsregeln, verifizierte Start- und Testbefehle, Testumgebung und Pfade zur vertiefenden Dokumentation. |
| `docs/ARCHITEKTUR.md` | Eine anhand des Codes überprüfte Karte der Einstiegspunkte, Module und Datenspeicher. Verweise auf betroffene Dateien helfen bei späteren Änderungen. |
| Aktives Issue oder `docs/STATUS.md` | Ziel, letzter geprüfter Stand, ausgeführte Tests, offene Frage und genau der nächste Schritt. Einen Ort als maßgeblich festlegen. |
| Tests im Repository | Ausführbare Geschäftsregeln und Regressionstests. Ein späterer Verstoß wird auch nach einem Sitzungswechsel sichtbar. |

Claude Code lädt Projektanweisungen bei jeder Sitzung. Umfangreiche Referenzen in der `CLAUDE.md` mit einem gewöhnlichen Dateipfad und einem Leseanlass nennen. Ein `@path`-Import lädt den Inhalt mit und erhöht den Kontextbedarf. Auto Memory kann persönliche Arbeitsmuster ergänzen. Für das Team relevante Entscheidungen versionieren. [Speicher und Projektanweisungen](https://code.claude.com/docs/en/memory)

## Tokenverbrauch begrenzen

1. **Den Suchraum benennen.** Erst nach Einstiegspunkten suchen, anschließend nur die betroffenen Dateien und Tests lesen. Bereits bestätigte Zusammenhänge aus der Architekturübersicht verwenden.
2. **Mit kleinen Tests beginnen.** Während der Korrektur den betroffenen Test ausführen. Aus langen Ausgaben reichen zunächst Testname, Fehlermeldung und relevante Stackframes.
3. **Aufgaben trennen.** Vor einem Themenwechsel den Stand sichern. Mit `/clear` eine frische Sitzung beginnen oder mit `/resume` eine frühere fortsetzen.
4. **Kontext gezielt verdichten.** `/context` zeigt die Kontextbelegung, `/usage` die verfügbaren Nutzungsdaten. Während einer langen Untersuchung etwa `/compact Bewahre Reproduktion, Abnahmekriterium, betroffene Dateien und nächsten Test` verwenden.
5. **Aufwendige Reviews gezielt starten.** Für eine Textkorrektur genügt oft der Diff. Bei Änderungen an Datenformaten, Berechtigungen oder Migrationen lohnt eine unabhängige Prüfung.

[Anthropics Hinweise zu Kosten und Kontext](https://code.claude.com/docs/en/costs)

## Kopierbare Arbeitsaufträge

**Erste Sitzung: Bestand und Abnahmekriterium**

```text
Lies die vorhandenen Projektanweisungen und ermittle einen zentralen,
lokal prüfbaren Benutzerweg. Begründe die Auswahl in einem Satz.
Verfolge den Weg von der Eingabe bis zum Ergebnis. Nenne die beteiligten
Dateien, Schnittstellen, Datenzugriffe und vorhandenen Tests.
Reproduziere den Ablauf mit isolierten Testdaten, sofern die Testumgebung
eindeutig identifiziert ist. Trenne Beobachtungen von Annahmen.
Priorisiere höchstens drei Verbesserungen nach Nutzerwirkung. Formuliere
für die wichtigste ein Abnahmekriterium und einen passenden Test.
Aktualisiere die vorhandene Projektübersicht und Übergabe. Belasse die
Anwendungslogik in diesem Durchgang auf dem bisherigen Stand.
```

**Folgesitzung: eine Änderung bis zur Abnahme**

```text
Lies die Projektübergabe und setze die oberste vereinbarte Verbesserung um.
Prüfe zuerst den Istzustand. Bei einem Fehler zeige, dass der neue
Regressionstest vor der Korrektur aus dem erwarteten Grund scheitert.
Setze die Änderung um, wiederhole den Test und prüfe den normalen
Benutzerweg. Berichte, was du tatsächlich ausgeführt hast und was offen
ist. Aktualisiere die Übergabe mit dem nächsten konkreten Schritt.
```
