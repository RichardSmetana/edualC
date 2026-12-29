# Wartungswerkzeuge, Backups und Löschfunktionen prüfen

Ein Reset kann eine Vorlage mit neuer ID anlegen und dadurch vorhandene Verweise beschädigen. Prüfe deshalb immer, welche Daten nach dem Vorgang noch zusammenpassen müssen.

## Erst die Nebenwirkungen erfassen

Erstelle für jedes Werkzeug eine Zeile mit Einstieg, Berechtigung, Datenziel, gelesenen und geschriebenen Dateien, externen Diensten, Sicherung und Wiederherstellung. Untersuche auch Installations-Hooks, Diagnoseprogramme und dieselbe Funktion in der Oberfläche.

| Aktion | Sinnvolle Schutzmaßnahme |
|---|---|
| Passwort zurücksetzen | Unbekannten Benutzer ablehnen. Kontoanlage separat auslösen und absichern. Passwort verdeckt erfassen, aus Argumenten und Protokollen heraushalten. |
| Migration | Probelauf mit Zählwerten, erneuten Lauf prüfen, bei unvollständiger Sicherung vor der Änderung abbrechen. |
| Daten leeren | Berechtigung und Ziel serverseitig prüfen. Auswirkungen auf zugehörige Dokumente und Fremdschlüssel sichtbar machen. Wiederherstellung testen. |
| Kommandozeilenwerkzeug | Webaufrufe vor der Initialisierung abweisen. Ungültige Optionen vor dem ersten Datenzugriff zurückweisen. |
| Dateibereinigung | Nur eindeutig erlaubte Dateien am geprüften Ziel behandeln. Verknüpfungen, fehlende Konfiguration, wiederholte Ausführung und Teilfehler prüfen. |

## Vorschlag für eine gemeinsame Schutzlogik

1. Optionen, Betriebsart, Berechtigungen und Ziel prüfen. Unbekannte Kennungen konservativ behandeln. Testläufe ohne gültige Testkennung abbrechen.
2. Standardmäßig einen Probelauf mit Ziel und Zählwerten anbieten. Bereits das Erzeugen eines Repository-Objekts kann eine Migration auslösen. Teste deshalb auch den Probelauf auf Schreibfreiheit.
3. Schreibvorgänge brauchen eine eindeutige Auswahl und bei folgenreichen Aktionen eine Bestätigung. Erstelle eine konsistente Sicherung und prüfe sie vor dem Eingriff.
4. Datenbankänderungen soweit möglich in einer Transaktion ausführen. Für Dateien eine eigene Wiederherstellungsstrategie vorsehen. Bei Teilfehlern muss erkennbar sein, welcher Stand gilt.
5. Dokumentiere Exit-Codes, Ergebnis und betroffene Anzahl. Protokolliere keine Namen, Passwörter oder Datensatzinhalte.

## Was muss nach dem Leeren erhalten bleiben?

Ein Import speichert seine Spaltenbelegung in derselben Tabelle wie die Synchronisation ihre Einstellungen. Eine Löschfunktion leert die Tabelle und schreibt danach eine bekannte Einstellung zurück. Ein Test mit nur dieser Einstellung besteht, obwohl alle später hinzugekommenen Schlüssel verloren gehen.

**Besserer Test:** Lege in der isolierten Testkopie einen zusätzlichen Schlüssel an, den der Anwendungscode nicht kennt. Vergleiche die vollständigen Schlüssel-Wert-Paare vor und nach dem Aufruf. Protokolliere bei Abweichungen nur synthetische Bezeichner. Im Anwendungscode dürfen nur die ausdrücklich dem Import zugeordneten Schlüssel gelöscht werden.

| Prüffall | Beobachtbares Ergebnis |
|---|---|
| Zwei importierte Zeilen, Spaltenbelegung und Quellname | Beide Zeilen und genau die vereinbarten Importangaben verschwinden. |
| Synchronisation, andere Einstellungen und unbekannter Schlüssel | Alle bleiben mit unveränderten Werten erhalten. |
| Zweites Leeren und neuer Import | Beim zweiten Leeren geht nichts Weiteres verloren. Der neue Import lässt sich verwenden. |
| Simulierter Fehler nach dem ersten Datenbankschritt | Bei vereinbartem atomarem Verhalten entspricht die Datenbank nach dem Rollback dem Ausgangsstand. |
| Gemeinsam genutztes Bild | Eine unabhängige Vorlage kann das Bild weiterhin laden. Prüfe Datei und Verweis. |
| Automatisch erzeugte Standardvorlagen | Nach erneutem Öffnen sind nur die erwarteten Vorgaben vorhanden. Eine leere Tabelle wäre hier das falsche Prüfkriterium. |

**Wenn beim UI-Umbau ein Datenfehler auffällt**, trenne die Korrektur vom Umbau. Zeige zuerst, dass der neue Test am alten Stand aus dem erwarteten Grund scheitert. Korrigiere den Datenzugriff, wiederhole den Test und prüfe vergleichbare Löschfunktionen. Halte ungeklärte Abhängigkeiten separat fest. Ein Warntext allein behebt keinen Datenverlust.

## Den Bestätigungsdialog im Browser prüfen

- Öffne den Dialog per Tastatur. Prüfe Ziel, Folgen und Anfangsfokus auf „Abbrechen“. Eine unbekannte Anzahl darf nicht als Null erscheinen.
- Prüfe Escape, Abbrechen, eine falsche Eingabe und den Wechsel zur Sicherung einzeln. Überwache dabei, ob ein Löschauftrag gesendet wird. Die sichtbare Tabelle allein reicht als Beleg nicht aus.
- Falls ein Bestätigungswort vorgesehen ist, prüfe auch die korrekte Eingabe mit Enter im Textfeld. Bei ausdrücklich getrenntem Bestätigungsknopf soll erst dessen Aktivierung löschen. Teste ihn auch mit der Tastatur.
- Vergleiche nach dem Erfolg den gespeicherten Zustand mit den Erwartungen oben. Prüfe nach Abbruch die Rückkehr des Fokus zum Auslöser.

**Erfahrungsstand vom 16. Dezember 2026** · Der Verlust unbekannter Einstellungen war in einer isolierten Testkopie reproduzierbar. Nach der Korrektur bestanden auch Wiederholung und erneuter Import laut Testbericht. Die Tabelle enthält weitere empfohlene Prüfungen, darunter den gezielt ausgelösten Teilfehler.

## Backup als Benutzerweg testen

Prüfe, welche Kopie des Skripts tatsächlich läuft. Verknüpfungen, externe Starter und geplante Aufgaben können auf ältere Versionen zeigen. Vergleiche vor dem Ersetzen lokale Anpassungen und danach die Prüfsummen.

Lege Sicherungen außerhalb von Webverzeichnissen, Alias-Zielen und Git ab. Beschränke Zugriff und Aufbewahrung. Prüfe die Rücksicherung in einer abgeschotteten Umgebung mit synthetischen Daten. Vergleiche Datensätze, zugehörige Dateien und Referenzen. Eine fehlerfreie Archivprüfung allein bestätigt diesen Ablauf noch nicht.

Für HTTP-Fehler, Uploadgrenzen, lokale Installationskennungen und Restore-Regressionstests siehe [Sicherungen wiederherstellen und Uploadfehler untersuchen](upload-und-restore.md).

## Offline-Sicherung und Betriebssystemskripte prüfen

- Einen laufenden Backupdienst nur kontrolliert anhalten: laufende Aufgaben und einen unbekannten Dienstzustand konservativ behandeln, den vorherigen Dienstzustand merken und die Wiederanlaufstrategie auch bei Fehlern testen.
- Datenträger anhand stabiler Kennungen und des erwarteten Dateisystems prüfen. Eine fehlende oder falsche USB-Platte darf niemals dazu führen, dass stattdessen in das ungemountete Verzeichnis auf der Systemplatte geschrieben wird.
- Ein deduplizierter Btrfs-Bestand benötigt eine Sicherungsmethode, die relevante Dateisystemeigenschaften erhält. Plain-Dateikopien nach NTFS stellen diese Eigenschaften nicht automatisch wieder her. Prüfe gemeinsam genutzte Blöcke, Snapshot-Abhängigkeiten, Hardlinks, Sparse-Dateien, Rechte und Attribute. Bei dateisystemübergreifendem Transport sind geeignete Container oder Stream-Archive eine mögliche Lösung.
- Vor Abschaltung/Trennung der Platte erfolgreiche Prüfung, Schreibabschluss und Aushängen kontrollieren. USB-Port-Deaktivierung, Motor-Standby und tatsächliche Stromunterbrechung sind getrennt zu messen.
- **Pipeline-Fehler einzeln auswerten.** In einem Praxistest endete ein Btrfs-Sender mit SIGPIPE, während der Empfänger Exit-Code 0 lieferte. Die genaue Ursache blieb offen. Die getrennte Verarbeitung des Metadatenstroms über eine temporäre Datei erlaubte es, beide Befehle einzeln zu prüfen. Das ist bei kleinen, kontrollierten Prüfströmen hilfreich. Für große Datenströme müssen Speicherbedarf und Sicherheit der temporären Ablage berücksichtigt werden. Ein erfolgreicher letzter Pipeline-Befehl beweist keinen vollständigen vorherigen Transfer.
- **Teststufen unterscheiden.** Simulierte Dienste, Loop-Geräte in einer Wegwerf-VM, echte Hardware und eine vollständige Rücksicherung auf ein separates Ziel prüfen unterschiedliche Risiken. Ein Hardwaretest einer Voll- und Folgesicherung belegt nicht automatisch die Wiederherstellung des gesamten Backupbestands. Protokolliere jeweils den getesteten Versionsstand.

## Auftrag zum Kopieren

```text
Untersuche das Wartungswerkzeug statisch. Welche Nebenwirkungen treten
bereits vor der Bestätigung auf? Welche bestehenden Verweise könnten
ungültig werden? Entwirf isolierte Tests für Abbruch, fehlende Sicherung,
Teilfehler und Wiederholung. Kennzeichne vorhandene und vorgeschlagene
Schutzmaßnahmen getrennt. Führe keine produktive Wartung aus.
```

[Isolation prüfen](testisolation.md) · [Git und sensible Daten](git-und-hygiene.md) · [Weitere Tipps](README.md)
