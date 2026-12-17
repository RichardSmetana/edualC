# Braucht Sonnet mehr Tokens als Opus?

Für eine konkrete Aufgabe kann das vorkommen. Ein niedrigerer Preis pro Token sagt wenig darüber aus, wie viele Versuche bis zur bestandenen Abnahme nötig sind. Vergleiche deshalb den gesamten Weg bis zum gleichen Ergebnis.

## Vier Messwerte auseinanderhalten

| Frage | Messung | Häufiger Fehlschluss |
|---|---|---|
| Was belegt gerade das Kontextfenster? | [`/context`](../befehle/context.md) | Die Belegung sei der gesamte Verbrauch der Sitzung. |
| Wie viel wurde verarbeitet? | Eingabe, Ausgabe und Cache-Lese- und Schreibvorgänge getrennt erfassen, soweit verfügbar | Eine hohe kumulierte Tokenzahl entspreche ebenso vielen neu berechneten Eingabetokens. |
| Was kostet die Aufgabe? | Bei API-Nutzung die tatsächliche Abrechnung, beim Abo die Veränderung des angezeigten Limits über [`/usage`](../befehle/usage.md) | Ein angezeigter Dollarwert sei automatisch eine zusätzliche Abbuchung. |
| Wie lange dauert es? | Zeit vom Auftrag bis zur Abnahme, davon Testlaufzeit und manuelle Korrekturen | Ein schnelleres Modell beschleunige den externen Testprozess. |

## Modell und Aufwand wählen

Als Ausgangspunkt für Sonnet 5.5 und Opus 5.5 eignet sich **Mittel**. Die Stufen sind je Modell kalibriert. Verfügbarkeit und Standardwerte können sich ändern.

| Aufgabe | Startvorschlag | Wann wechseln? |
|---|---|---|
| Einzelne Beschriftung, bekannte Dokuänderung | Haiku oder Sonnet mit klarer Vorgabe | Wenn Abhängigkeiten übersehen werden |
| CSS, Formular, klar reproduzierbarer Fehler | Sonnet, mittel | Wenn die Gegenprobe trotz Korrektur scheitert |
| Mehrere gekoppelte Module, unklare Ursache | Opus, mittel | Aufwand erhöhen, wenn widersprüchliche Befunde bleiben |
| Datenmigration, komplexe Geschäftsregel | Opus mit gezieltem Review und isoliertem Test | Vor dem Eingriff offene Fachfragen klären |

Das sind Vorschläge für einen Versuch. Im Modellmenü oder mit [`/model` und `/effort`](../befehle/modell-und-aufwand.md) kannst du sie anpassen. Der Schnellmodus betrifft die Antwortgeschwindigkeit und kann bei Abos Nutzungsguthaben kosten. Lass ihn für den ersten Vergleich aus.

## Reproduzierbarer Vergleich in zwei Sitzungen

1. Zwei isolierte Kopien desselben Commits, gleiche Testdaten, gleiche Anweisungen und dieselben aktivierten Erweiterungen verwenden. Alle Ausgangsfehler festhalten.
2. Je eine frische Sitzung starten. Nur das Modell wechseln. Auftrag, Aufwand, Testskript und Abbruchkriterium gleich lassen.
3. Je Lauf Ausgangs- und Endwerte erfassen. Bei kumulierten Zählern die Differenz im selben Messfenster bilden. Andere Sitzungen, Cache-Effekte und Limit-Resets vermerken. Fehlende Werte mit „unbekannt“ markieren.
4. Ergebnis mit denselben Tests und einer Sichtprüfung bewerten. Fehlversuche, Nachfragen und Nacharbeit mitzählen. Weitere typische Aufgaben mit vertauschter Reihenfolge wiederholen.
5. Erst danach eine zweite Variable wie den Aufwand oder ein Plugin ändern.

| Lauf | Modell / Aufwand | Eingabe / Ausgabe / Cache | Kosten oder Limitänderung | Dauer / davon Tests | Korrekturen | Abnahme |
|---|---|---|---|---|---|---|
| A | Sonnet / mittel | | | | | |
| B | Opus / mittel | | | | | |

**Beispiel mit fiktiven Zahlen.** Ein erster Versuch benötigt 30.000 Tokens, zwei Korrekturen weitere 25.000 und 20.000. Ein anderer Lauf erreicht das gleiche Ergebnis mit 60.000 Tokens. Der zweite Lauf verbraucht 15.000 Tokens weniger. Für einen Preisvergleich fehlen noch Tarif und Aufteilung der Tokens.

## Zwei Zwischenstände derselben Sitzung auswerten

Zeigt ein Werkzeug zuerst 7,5 Millionen und später 8,7 Millionen verarbeitete Tokens für dieselbe laufende Sitzung, beträgt die Differenz rund 1,2 Millionen. Die beiden Gesamtstände zu addieren würde den ersten Teil doppelt zählen. Bei gerundeten Anzeigen bleibt auch die Differenz eine Näherung.

Mit [Copy in Ponytail](../plugins/ponytail.md#die-leiste-in-claude-code) kannst du vor und nach einem Arbeitsschritt die Aufschlüsselung sichern. Vergleiche nur dieselbe Sitzung und denselben Zählerumfang. Trenne Testlaufzeit, Implementierung und zusätzliche Reviews. Entferne vor dem Teilen Projektname, Sitzungstitel und Sitzungskennung. Für eine öffentliche Dokumentation genügen meist gerundete Werte.

## Wo zuerst optimieren?

- Viele erfolgreiche Testzeilen → lokal zusammenfassen. Exit-Code, Fehler und übersprungene Tests beibehalten.
- Wiederholte Einarbeitung → [Projektregeln](claude-md.md), [Übergabe](sitzungen.md) und [eigene Skills](../skills/eigene-skills.md).
- Lange Browserläufe → zuerst den betroffenen Weg prüfen, den vollständigen Lauf zur Abnahme einplanen.
- Unklare Designentscheidung → zwei oder drei repräsentative Ansichten vorab vergleichen.

## Quellen und Erfahrungsstand

Die Modellvorschläge sind keine gemessene Rangliste. Funktionsumfang und Begriffe am 15. Dezember 2026 bei Anthropic geprüft.

[Modellkonfiguration](https://code.claude.com/docs/en/model-config) · [Kosten und Kontext](https://code.claude.com/docs/en/costs) · [Schnellmodus](https://code.claude.com/docs/en/fast-mode) · [Weitere Tipps](README.md)
