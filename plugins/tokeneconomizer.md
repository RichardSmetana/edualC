# TokenEconomizer von Microsoft

Das Plugin kann wiederkehrende Projektkenntnisse aus Sitzungen ableiten, wenig genutzte Werkzeuge erkennen und auf wiederholte Fehlversuche reagieren. Es eignet sich für Projekte mit vielen ähnlichen Aufträgen.

## Installation und Kontrolle

Prüfe zuerst mit `claude plugin list`, ob das Plugin schon vorhanden ist. Die folgende PowerShell-Variante benötigt Git und die Claude-Code-CLI. Wähle einen dauerhaften Ordner außerhalb deiner Projekte. Prüfe nach dem Klonen die Hooks und Skripte, bevor du den Marktplatz hinzufügst. Der Klon muss erhalten bleiben.

```powershell
git clone https://github.com/microsoft/TokenEconomizer.git
claude plugin marketplace add "$PWD/TokenEconomizer"
claude plugin install tokeneconomizer@tokeneconomizer
```

Starte eine neue interaktive Claude-Code-Sitzung im gewünschten Projekt. Prüfe dort `/tokeneconomizer:status`. Die Projektdokumentation empfiehlt nach der Einrichtung und nach Claude-Code-Updates auch `/tokeneconomizer:toolprune refresh-catalog`.

## Woran erkenne ich einen Nutzen?

Vergleiche bei wiederkehrenden Aufgaben, ob Claude den richtigen Test schneller findet und erfolglose Befehle seltener wiederholt. Prüfe gelernte Regeln nach Änderungen am Build. Kontrolliere vor einer Werkzeugbeschränkung, ob selten benötigte Wiederherstellungs- und Prüfwerkzeuge erreichbar bleiben.

Bei vertraulichen Projekten kläre vorab, welche Sitzungsdaten gespeichert und verarbeitet werden. Keine Produktivprotokolle zum Ausprobieren verwenden.

**Erfahrungsstand:** Als aktiviert in einer Windows-Konfiguration beobachtet. Die tatsächliche Kostenersparnis und die Ausführung jedes Hooks wurden dort nicht gemessen. Die Installationsfolge stammt aus der Projektdokumentation.

[TokenEconomizer auf GitHub](https://github.com/microsoft/TokenEconomizer) · [Messprotokoll](../tipps/modellwahl.md) · [Bereichsübersicht](README.md)
