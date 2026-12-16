# Welche doppelten Schaltflächen und Titel kann ich entfernen?

Zwei Schaltflächen heißen „Abbrechen“ und rufen dieselbe Funktion auf. Eine steht im Seitenkopf, die andere neben „Anlegen“. Soll eine davon weg? Prüfe zuerst, wann beide sichtbar sind und wie weit der Weg zur verbleibenden Aktion wäre.

## Beispiel mit einem gemeinsam genutzten Formular

Eine Anwendung verwendet dasselbe Formular für Neuanlage und Bearbeitung. Bei der Neuanlage zeigen Seitenkopf und Formular jeweils Titel, Erklärung und „Abbrechen“. Beim Bearbeiten führt die obere Schaltfläche dagegen zurück zur Liste. Wer das Element aus der gemeinsamen Vorlage entfernt, verliert womöglich den Rückweg.

1. Öffne beide Zustände mit synthetischen Daten. Prüfe im Browser, was tatsächlich sichtbar und per Tastatur erreichbar ist. Zwei Fundstellen im Quellcode können zu verschiedenen Bildschirmbreiten gehören.
2. Verfolge beide Aktionen bis zur ausgeführten Funktion. Prüfe zusätzlich Formularzuordnung, Standardaktion bei Enter, ungespeicherte Eingaben und Ziel nach dem Abbruch.
3. Erstelle eine Vorschau mit einem Titel, einer Erklärung und der Gruppe „Abbrechen“ und „Anlegen“. Beschränke die Änderung auf die Neuanlage. Bewahre die Orientierung über die Navigationsleiste und den zugänglichen Namen des Formulars.
4. Vergleiche bei großer Schrift und schmalem Fenster auch das Ende des Formulars. Wenn die einzige verbleibende Aktion weit außerhalb des sichtbaren Bereichs liegt, kann die Wiederholung sinnvoll sein.

## Vorschläge vor der Umsetzung sortieren

| Gruppe | Beispiel | Vorgehen |
|---|---|---|
| A · Dopplung belegt | Derselbe Erklärungstext steht zweimal direkt untereinander, ohne eigene Funktion. | Eine Fassung in der Vorschau entfernen. Verweise wie `aria-describedby` prüfen. |
| B · Entscheidung offen | Ein zweiter Abbruchknopf spart bei langen Formularen einen Rückweg. | Beide Varianten mit gleicher Aufgabe vergleichen. Bis zur Entscheidung erhalten. |
| C · Eigener Zweck | Der aktuelle Ort steht im Navigationspfad und als Seitenüberschrift. | Beide Funktionen bewahren. |

## Auftrag für Claude Code

```text
Prüfe die Oberfläche lesend auf doppelte Aktionen, Überschriften und Hinweise.
Erfasse je Fund Ansicht, Zustand, sichtbare Elemente, Zweck und Codebeleg.
Sortiere nach A (belegte Dopplung), B (Entscheidung offen) und C (eigener Zweck).
Erstelle nur für A eine Vorschau in einer isolierten Kopie mit Testdaten.
Beginne mit einem Formular, das Neuanlage und Bearbeitung gemeinsam nutzen.
Prüfe beide Modi, Rückweg, Tastatur, ungespeicherte Eingaben und Sprachwechsel.
Ändere keine Fachlogik. Liefere vergleichbare Vorher-/Nachher-Bilder und
nenne ungeprüfte Zustände. Warte vor der Übernahme auf die Sichtfreigabe.
```

## Woran erkenne ich eine Verbesserung?

Vergleiche bei identischen Daten, Fenstermaßen und Schriftgrößen den Abstand vom oberen Fensterrand zum ersten Eingabefeld und die Anzahl vollständig sichtbarer Felder. Prüfe auch die Zahl der Schritte bis zum Abbrechen. Dokumentiere einen längeren Bedienweg selbst dann, wenn der neue Kopf weniger Platz braucht.

**Erfahrungsstand vom 16. Dezember 2026** · Die unterschiedliche Belegung der Schaltfläche je nach Formularzustand wurde im Quellcode nachvollzogen. Der Umbau und seine Platzersparnis sind Vorschläge. Eine visuelle Abnahme steht aus.

[UI-Kritik prüfen](ui-entscheidungen.md) · [Vergleich unter gleichen Bedingungen](ui-audit.md) · [Alle Tipps](README.md)
