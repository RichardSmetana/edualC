# Regressionstests und synthetische Testdaten

Eine Liste kann drei Zeilen enthalten und trotzdem die falschen drei Vorgänge zeigen. Gute Tests vergleichen die fachlich erwartete Menge und prüfen, ob der Benutzer sein Ziel erreicht.

## Ein Beispiel mit festem Stichtag

Die Beispielregel lautet „offen und älter als 30 Kalendertage“. Stichtag ist der 31. März 2026 in der festgelegten Projektzeitzone. Fehlt das Leistungsdatum, gilt in diesem Beispiel der erste Tag des Abrechnungsmonats. Ohne beide Angaben wird der Vorgang bei der Altersprüfung ausgeschlossen.

| ID | Status | Leistungsdatum | Abrechnungsmonat | Über 30 Tage offen? |
|---|---|---|---|---|
| A | offen | 28.02.2026 | – | Ja, 31 Tage |
| B | offen | 01.03.2026 | – | Nein, genau 30 Tage |
| C | offen | 02.03.2026 | – | Nein, 29 Tage |
| D | bezahlt | 28.02.2026 | – | Nein |
| E | ausgeschlossen | 28.02.2026 | – | Nein |
| F | offen | – | 02/2026 | Ja, Ersatzdatum 01.02.2026 |
| G | offen | – | – | Nein, kein verwertbares Datum |

Damit sind **A und F** über der Grenze. Die Liste aller offenen Vorgänge enthält **A, B, C, F und G**. Kläre vor der Umsetzung, ob das Alter in deinem Projekt ab Leistung, Ausstellung oder Fälligkeit zählt. Lege auch die Behandlung eines Jahres ohne Monat fest.

## Vom Fehler zum belastbaren Test

1. Schreibe die erwarteten IDs unabhängig vom Produktivcode auf. Karte und Liste dürfen dieselbe Regel verwenden. Der Test braucht eine eigene fachliche Erwartung.
2. Setze zuerst einen störenden Status, einen alten Zeitraum und eine Suche ohne Treffer. Klicke über die normale Oberfläche auf die Karte. Prüfe Adresse, sichtbare Filter, Hinweis, Anzahl, fehlende, zusätzliche und doppelte IDs.
3. Lade den Direktlink als erste Adresse in einem neuen Tab desselben Browserkontexts. Prüfe vorher, welche Filter wirklich gespeichert sind. Vergleiche den normalen Menüweg separat.
4. Prüfe einen echten Nullbestand und einen durch Suche ausgeblendeten Bestand. Die Leermeldungen müssen sich unterscheiden. Teste, ob der Rücksprunglink tatsächlich anklickbar ist. Ein erzwungener Klick würde eine Überlagerung verdecken.
5. Öffne einen Datensatz und gehe zurück. Prüfe Filter, Treffer und Seitennummer. Bei Paginierung die gesamte Treffermenge über alle Seiten vergleichen. Ein festes Zeilenlimit darf Fehler nicht verdecken.
6. Lass den Test auf dem alten Stand aus dem erwarteten Grund scheitern. Ein fehlender Selektor oder ein falscher Tab belegt den fachlichen Fehler noch nicht. Wiederhole denselben Test nach der Korrektur. Bei einer Teständerung wiederhole auch die Gegenprobe.

## Daten skalieren

| Profil | Ziel | Daten |
|---|---|---|
| Klein | Schnelle Fehlersuche | Wenige feste Fälle, Nullbestand, Sonderzeichen und Grenzwerte |
| Alltag | Lesbarkeit und typischer Ablauf | Unterschiedliche Textlängen, fehlende Felder, Familienzuordnungen, Teilzahlungen und Duplikate |
| Last | Laufzeit und Speicher | Viele verknüpfte Datensätze, lange Historie, mehr Treffer als auf eine Seite passen |

Ein Generator für diese Profile ist ein **Entwurf zum Übernehmen**. Speichere Seed, Generatorversion, Stichtag, Zeitzone und Sollwerte gemeinsam. Prüfe die Werte nach dem Import. Ein leeres Datumsfeld kann dabei unbeabsichtigt einen Standardwert erhalten. Wenn Testfälle fehlen, muss der Test das melden.

Beginne mit vollständig erfundenen Daten. Falls später Verteilungen nötig sind, verwende nur freigegebene, lokal aggregierte Größenklassen. Seltene Kombinationen zusammenfassen oder auslassen. Keine Rohdaten, Zuordnungstabellen oder Originalstatistiken ins Repository übernehmen.

## Was ein bestandener Test belegt

- **Zeichenkodierung:** Prüfe die einzelnen Felder einer gemischt kodierten Importzeile separat. Ein korrektes „ö“ in einer Spalte belegt noch keine fehlerfreie zweite Spalte.
- **Dokumente:** Prüfe erst das generierte HTML, dann das echte PDF. Kontrolliere Zeichen, Seitenzahl, Umbrüche, QR-Code und Schriftverfügbarkeit. Entfernte Schriftdateien erfordern einen Test mit den tatsächlich unterstützten Zeichensätzen.
- **Testläufe:** Erfasse Befehl, Umgebung, Commit, lokale Abweichungen, Exit-Code und übersprungene Fälle. Verwende den dokumentierten Exit-Code. Prüfe zusätzlich, ob die erwarteten Fälle ausgeführt wurden. Ein Test mit leerer Eingabemenge kann grün bleiben.
- **Automatisierung:** Ein gemeinsamer Teststarter soll die Fehlercodes der Teilprozesse weitergeben. Führe schnelle Tests zuerst aus. Halte lange Browser- und Lasttests getrennt und archiviere bei Fehlern nur bereinigte Belege.

## Drei Gegenproben über mehrere Komponenten hinweg

- **Geldbeträge** · [Einzelwerte und Saldo](formatierung.md) mit einem positiven und einem negativen Betrag vergleichen. Prüfe, welches Feld die Summenfunktion tatsächlich erhält.
- **Speichern** · [Fehler vor und nach dem Commit](speicherfehler.md) getrennt auslösen. Lies den gespeicherten Stand unabhängig vom geöffneten Formular.
- **Datei-Upload** · In einer isolierten Kopie eine bekannte synthetische CSV über die Dateiauswahl hochladen. Vergleiche die Dateigröße vor dem Versand und am Server. Die Gesamtgröße der Multipart-Anfrage enthält zusätzliche Felder und Begrenzungen. Prüfe anschließend die importierten Werte nach einem Neuladen.

Bei einem untersuchten Upload kam laut Testbericht eine 54 Byte große Testdatei über den Netzwerkfilter des Testwerkzeugs mit 0 Byte an. Der direkte lokale Kontrollversuch übertrug alle 54 Byte. Wer nur den Dateidialog prüft oder die Serverantwort simuliert, übersieht den Unterschied. Bewahre die Netzwerksperre einschließlich der Prüfung von Weiterleitungen. Verwende ausschließlich bekannte Testdateien.

## Kopierbarer Review-Auftrag

```text
Prüfe diesen Regressionstest auf falsche Erfolgsmeldungen. Welche
Erwartung stammt aus derselben Funktion wie das tatsächliche Ergebnis?
Welche Testdaten müssen zwingend vorhanden sein? Nenne die Gegenprobe,
mit der du eine falsche ID, ein Duplikat und einen verdeckten Link
erkennst. Verwende nur eine isolierte Testkopie.
```

[Testisolation](testisolation.md) · [UI prüfen](ui-audit.md) · [Weitere Tipps](README.md)
