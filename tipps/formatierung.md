# Warum stimmt die Summe trotz richtiger Einzelbeträge nicht?

Die Tabelle zeigt **100,00 €** und **−90,00 €**. Darüber steht **190,00 €**. Beide Zeilen sind richtig formatiert. Die Summe verwendet jedoch Werte aus einer Vergleichsfunktion, die das Vorzeichen entfernt. Für den Saldo müssen **10,00 €** herauskommen.

## So grenzt du den Fehler mit Claude Code ein

1. Lege zwei synthetische Beträge in derselben Währung an. Schreibe den erwarteten Saldo vor dem Test auf.
2. Verfolge für beide Zeilen den gespeicherten Betrag bis zur Anzeige, Sortierung und Summierung. Notiere jeweils den verwendeten Wert und Datentyp.
3. Suche die erste Stelle, an der aus −90 der Wert 90 wird. Prüfe, welche anderen Funktionen diesen Wert verwenden. Ein Abgleich kann eigene fachliche Regeln haben.
4. Korrigiere die Quelle der Summe. Verwende für die Sortierung den vorzeichenrichtigen Zahlenwert. Formatiere erst bei der Ausgabe.
5. Prüfe die sichtbare Gesamtsumme und die Reihenfolge der Zeilen in der tatsächlichen Ansicht. Ein isolierter Test der Währungsformatierung erfasst die falsche Feldauswahl im aufrufenden Code nicht.

## Kleine Gegenprobe mit Node.js

Speichere das Beispiel als `saldo-test.cjs` und starte es mit `node saldo-test.cjs`. Es rechnet mit ganzen Cent. Die erste Prüfung reproduziert den alten Fehler, die zweite prüft den erwarteten Saldo.

```js
const assert = require('node:assert/strict');
const rows = [
  { cents: 10000, currency: 'EUR' },
  { cents: -9000, currency: 'EUR' },
  { cents: 15000, currency: 'CHF' }
];

function totals(valueOf) {
  const sums = new Map();
  for (const row of rows) {
    sums.set(row.currency, (sums.get(row.currency) ?? 0) + valueOf(row));
  }
  return Object.fromEntries(sums);
}

assert.deepEqual(totals(r => Math.abs(r.cents)), { EUR: 19000, CHF: 15000 });
assert.deepEqual(totals(r => r.cents), { EUR: 1000, CHF: 15000 });
console.log('OK: 10 EUR und 150 CHF');
```

Das Beispiel zeigt den Unterschied der beiden Rechenwege. Ergänze im Projekt einen Test, der mit den echten Anwendungsfunktionen vom Einlesen bis zur Anzeige läuft.

## Welche Grenzfälle gehören in die Abnahme?

| Eingabe | Prüfkriterium |
|---|---|
| 100 und −100 in derselben Währung | Der Saldo ist eine echte Null. |
| −100 und −50 | Die Summe ist −150. Aufsteigend kommt −100 zuerst. |
| Fehlender oder ungültiger Betrag | Keinen Nullbetrag erfinden. Unvollständige Summen kennzeichnen. |
| Fehlende Währung | Nur bei einer belegten fachlichen Vorgabe eine Standardwährung einsetzen. |
| 100 EUR und −20 CHF | Beide Währungen mit ihrem jeweiligen Vorzeichen getrennt ausweisen. |
| Reines Kalenderdatum | Ein Wechsel der Zeitzone darf das Datum nicht um einen Tag verschieben. |
| 12:75 oder 14:30:88 | Minuten und Sekunden vor der Umwandlung prüfen. Auch ausgeblendete Sekunden müssen gültig sein. |
| Suche nach dem sichtbaren Datum | Mit ISO-Datum und lokaler Schreibweise dieselben Datensätze finden. |

Ein JavaScript-Datum kann überzählige Minuten in die nächste Stunde übertragen. In einem zweiten Fehlerfall ignorierte der Parser die Sekunden ganz. Teste beide Fälle separat. [MDN zum Verhalten des Date-Konstruktors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/Date)

## Auftrag zum Kopieren

```text
Prüfe mit synthetischen Werten, ob Liste, Sortierung und Summen denselben
vorzeichenrichtigen Betrag verwenden. Nenne je Schritt Feldname und Wert.
Teste fehlende Werte, Null, Gutschriften und mehrere Währungen.
Prüfe ungültige Uhrzeiten vor der Datumsumwandlung.
Halte Bildschirmdarstellung, Eingabefelder, Speicherung, Export und
Druckvorlagen getrennt. Ändere keine fachliche Zuordnungsregel.
Zeige eine Gegenprobe am alten Stand und prüfe die sichtbare Ausgabe.
```

**Erfahrungsstand vom 17. Dezember 2026** · Die beiden Rechenwege und ungültigen Uhrzeiten wurden lokal mit JavaScript-Funktionen einer Anwendung geprüft. Das Cent-Beispiel wurde separat mit Node.js ausgeführt. Die Tabelle enthält weitere empfohlene Prüfungen.

[Regressionstests](regressionstests.md) · [Oberflächen vergleichen](ui-audit.md) · [Alle Tipps](README.md)
