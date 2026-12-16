# Aus einer UI-Kritik einen überprüfbaren Auftrag machen

Ein Review schlägt vor, eine Löschfunktion zu entfernen. Die Nutzer brauchen sie täglich, um ein einzelnes Dokument bei der Erstellung zu korrigieren. Gleichzeitig liegt im selben Menü eine Aktion zum Leeren eines ganzen Bestands. Wie trennt man die beiden Fälle?

## Erst die Benutzeraufgabe klären

| Befund | Prüfschritt | Mögliche Entscheidung |
|---|---|---|
| „Löschen ist gefährlich“ | Einzelaktion und Sammelaktion getrennt vom Menü über die API bis zu Dateien und Datenbank verfolgen | Benötigte Einzelkorrektur erhalten. Massenaktion getrennt absichern. |
| „Der Titel steht dreimal da“ | Überschrift, Navigation, aktiven Reiter und zugängliche Namen prüfen | Doppelte Beschreibung entfernen, Orientierung und Rückweg bewahren. |
| „Kürzel sind unverständlich“ | Klären, wer den Bildschirm einsehen kann | Vertrauliche Kurzdarstellung erhalten, optional mehr Details anbieten. |
| „Der Status ist abgeschnitten“ | Am aktuellen Stand mit langem Status, enger Breite und großer Schrift nachstellen | Spaltenpriorität ändern. Zusätzliche Klicks für häufige Aktionen messen. |
| „Heute zeigt den falschen Monat“ | Tatsächlich auf „Heute“ klicken und sichtbaren Zeitraum mit Browserdatum vergleichen | Ein Bild eines anderen Monats allein belegt keinen Fehler. |
| „Technische Spalten stören“ | Sortierung, Suche, Export und benötigte Werte prüfen | Verständliche Überschriften und wählbare Spalten. Gemischte Währungen sichtbar halten. |

Bei mehrfach sichtbaren Titeln oder Aktionen hilft der [Vergleich von Formularzuständen und Bedienwegen](ui-duplikate.md).

## Beispiel für eine sichere Überarbeitung

1. Alle Zugangswege erfassen. Vor dem Entfernen eines Menüeintrags prüfen, ob der alternative Weg für dieselben berechtigten Nutzer erreichbar ist.
2. Sammelaktionen in der Datenverwaltung gruppieren. Beschreibe Ziel, Folgen und abhängige Dateien konkret. Zeige nur zuverlässig ermittelte Anzahlen. Eine vorhandene Sicherung erst nach überprüfbarem Nachweis behaupten.
3. Bei hoher Tragweite die Bestätigung bewusst gestalten. Fokus auf Abbrechen, Escape schließt, Enter löst keine unbeabsichtigte Aktion aus. Eine Texteingabe kann hier sinnvoll sein. Die serverseitige Berechtigung und Schutzlogik müssen unabhängig davon greifen.
4. In isolierten Kopien Abbruch, falsche Eingabe und Erfolg prüfen. Beim Abbruch darf kein Löschauftrag gesendet werden. Beim Erfolg Zielmenge, abhängige Dateien und unbeteiligte Kontrollobjekte prüfen.
5. Die Einzelaktion separat testen. Ist eine erneute Erstellung vorgesehen, mit einem synthetischen Dokument den vollständigen Ablauf prüfen. Fachregeln zu Freigabe, Historie oder Nummerierung bleiben eigene Entscheidungen.

## Wie viel Gestaltung lohnt sich?

Miss die Arbeitsfläche ab dem ersten nutzbaren Inhalt. Bei 800 Pixeln Fensterhöhe und einem Kopfbereich von 320 Pixeln bleiben 480 Pixel. Sinkt der Kopfbereich auf 260 Pixel, wächst die nutzbare Höhe um 60 / 480 = 12,5 Prozent. Berücksichtige feste Fußleisten und Überlagerungen in beiden Messungen.

Prüfe zusätzlich, ob mehr Zeilen vollständig sichtbar sind und Beschriftungen lesbar bleiben. Vergleiche bei geänderter Zeilenzahl den Anteil gekürzter Titel und dieselben Datensätze. Ein pauschales Flächenziel rechtfertigt keine kleineren Schriften.

## Auftrag zum Kopieren

```text
Prüfe zuerst, welche Empfehlung eine Fachentscheidung verändert.
Trenne belegte Duplikate, visuelle Vorschläge und offene Fachfragen.
Erstelle in einer isolierten Kopie eine Vorschau für Liste, Formular
und Kalender. Vergleiche Normal- und Großschrift bei identischem Inhalt.
Prüfe leere Listen, lange Texte, Tastatur und ungespeicherte Eingaben.
Behalte die vereinbarte Einzelkorrektur und alle Zugangswege bei.
Warte vor der Übernahme in die laufende Anwendung auf die Sichtprüfung.
```

**Praxisbeobachtung:** Ein lokaler Webserver kann bereits uncommittete Dateien ausliefern. Erstelle die Vorschau in einem getrennten Verzeichnis mit eigener Testkonfiguration. Ein eigener Git-Branch im selben Arbeitsordner reicht dafür nicht.

[UI-Messung](ui-audit.md) · [Wartungsfunktionen](wartung.md) · [Impeccable](../skills/impeccable.md) · [Tipps](README.md)
