# Speichern fehlgeschlagen – was steht wirklich in der Datenbank?

Ein Formular ändert einen Hauptdatensatz und zwei verknüpfte Einträge. Der dritte Schreibaufruf scheitert. Der Entwurf ist weiter sichtbar, aber zwei Datensätze enthalten bereits die neuen Werte. Wer nur das Formular prüft, übersieht den Teilfehler.

## Vier Ergebnisse unterscheiden

| Beobachtung | Reaktion der Anwendung | Gegenprobe in der Testkopie |
|---|---|---|
| Speicherung bestätigt | Gespeicherten Stand als neue Vergleichsbasis verwenden | Neu laden und alle betroffenen IDs und Werte prüfen |
| Sicher abgebrochen | Eingaben behalten und Fehler anzeigen | Fehler vor Abschluss erzwingen und gespeicherten Zustand mit dem Ausgangsstand vergleichen |
| Konflikt mit einer zweiten Sitzung | Konflikt erklären, Entwurf erhalten und Änderungen abgleichen | Zweite Sitzung ändert oder löscht den Datensatz vor dem ersten Speicherversuch |
| Ergebnis unbekannt | Unsicherheit anzeigen und gespeicherten Stand abfragen | Antwort nach erfolgreichem Commit unterbrechen und Daten unabhängig nachlesen |

**Ein ausbleibender HTTP-Erfolg beweist keinen Rollback.** Auch das Erstellen der Antwort kann nach einem erfolgreichen Datenbank-Commit scheitern. Vor einer Wiederholung muss geklärt sein, ob ein zweiter Aufruf Duplikate oder weitere Nebenwirkungen erzeugen kann.

## Regressionstest für Claude Code

```text
Arbeite nur in einer isolierten Testkopie mit synthetischen Daten.
Lege einen Hauptdatensatz und zwei abhängige Einträge an.
Halte IDs, Werte, Verknüpfungen und Anzahl vor dem Speichern fest.
Erzwinge einen Fehler beim letzten abhängigen Schreibvorgang.
Lies danach den gespeicherten Stand über eine unabhängige Verbindung.
Prüfe getrennt, was die Oberfläche meldet und ob der Entwurf erhalten ist.
Teste danach eine verlorene Antwort nach erfolgreichem Commit,
einen Doppelklick und eine konkurrierende Änderung in einer zweiten Sitzung.
Belege, welche Schritte tatsächlich ausgeführt und welche simuliert wurden.
```

## Welche Daten gehören zusammen?

Wenn die Fachregel verlangt, dass alle Änderungen gemeinsam gelingen oder scheitern, sollte der Server den gesamten Vorgang koordinieren. Prüfe dort auch, ob inzwischen weitere verknüpfte Datensätze hinzugekommen sind. Ein einzelner HTTP-Aufruf allein garantiert keine vollständige Transaktion.

Bei mehreren über `ATTACH` verbundenen SQLite-Dateien im WAL-Modus gilt die Absturzgarantie während des Commits pro Datei. Ein erfolgreicher Rollback-Test vor dem Commit deckt einen Rechnerausfall mitten im Commit nicht ab. [SQLite zur Atomarität bei ATTACH](https://www.sqlite.org/lang_attach.html)

## Ein subtiler Fehler beim Wiederholen

Ein Feld enthielt ursprünglich „Original“. Die erste Sitzung möchte „Test“ speichern. Die zweite hat inzwischen „TEST“ gespeichert. Ein Vergleich, der sämtliche Zeichenketten in Kleinbuchstaben umwandelt, kann den Auftrag irrtümlich als erledigt einstufen.

Verwende für den Vergleich dieselben feldspezifischen Regeln wie beim Speichern. Ein vereinheitlichtes Kürzel und ein Freitext können unterschiedliche Regeln haben. Prüfe zusätzlich, ob eine gelöschte ID als Konflikt erkannt wird.

## Ungespeicherte Eingaben schützen

- Vergleiche die aktuellen Werte mit dem zuletzt geladenen oder bestätigten Stand. Wer alle Änderungen zurücknimmt, kann ohne Nachfrage wechseln.
- Prüfe Registerwechsel, Suche, Zurück, Import und erneutes Zeichnen nach einem Sprachwechsel. Beim Wechsel zum nächsten Datensatz dürfen keine alten Eingaben mitwandern.
- Teste „Weiterschreiben“, „Verwerfen“ und „Speichern und fortfahren“. Bei einer fehlgeschlagenen Speicherung müssen Entwurf und aktuelle Ansicht erhalten bleiben.
- Halte vertrauliche Entwürfe im Arbeitsspeicher. Dokumentiere ausdrücklich, welche Formulare und Browser geprüft wurden.

**Erfahrungsstand vom 17. Dezember 2026** · Der Teilfehler wurde laut Testbericht mit synthetischen Daten ausgelöst. Die fehlerhafte Gleichsetzung von „Test“ und „TEST“ wurde separat an der Vergleichsfunktion reproduziert. Ein Stromausfall während des Commits wurde nicht simuliert.

[Testumgebung isolieren](testisolation.md) · [Wartungsfunktionen](wartung.md) · [Alle Tipps](README.md)
