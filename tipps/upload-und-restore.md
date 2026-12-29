# Sicherungen wiederherstellen und Uploadfehler systematisch untersuchen

Eine erfolgreich heruntergeladene Sicherungsdatei ist noch kein Nachweis, dass sie sich über die Anwendung wiederherstellen lässt. Teste den gesamten Benutzerweg einschließlich Webserver, Datenbank und Anmeldung nach der Wiederherstellung.

## Praxisfall: JSON.parse meldet einen unerwarteten Buchstaben

Eine Webanwendung erwartete JSON als Antwort auf einen Restore-Auftrag. Tatsächlich erreichte eine andere Antwort den Browser. Der JavaScript-Fehler allein verrät nicht, ob die Datei abgelehnt wurde oder ob Daten bereits geschrieben wurden.

1. Öffne in den Browser-Entwicklerwerkzeugen den Netzwerk-Reiter und untersuche den betroffenen Request: URL, HTTP-Status, Content-Type, Dateigröße und Antwortanfang. Prüfe, ob eine HTML-Fehlerseite, PHP-Warnung, Weiterleitung zur Anmeldung oder eine leere Antwort vorliegt.
2. Gleiche Zeitpunkt und Request mit den Webserver- und PHP-Protokollen ab. Verarbeite Originalantworten und Protokolle lokal. Entferne personenbezogene Daten und Zugangsinformationen aus Fehlerberichten.
3. Prüfe die **wirksame Konfiguration der Web-SAPI** (mod_php oder PHP-FPM). Die Konfiguration von `php -i` im Terminal kann abweichen. Untersuche auch vorgeschaltete Webserver und Reverse-Proxys.
4. Ermittle vor einer Wiederholung, ob der Restore bereits begonnen oder abgeschlossen wurde. Ein verlorener Erfolgsresponse darf nicht automatisch einen weiteren Schreibvorgang auslösen.

| Mögliche Ursache | Was zu prüfen ist |
|---|---|
| `upload_max_filesize` | Höchstgröße einer einzelnen PHP-Upload-Datei |
| `post_max_size` | Gesamter POST-Request einschließlich Multipart-Overhead. Bei Überschreitung können `$_POST` und `$_FILES` leer bleiben. |
| Webserver-/Proxy-Limit | Der Request kann vor dem ersten Aufruf des Anwendungscodes abgewiesen werden. |
| Temporärer Speicher | Freier Platz, Pfad, Schreibrechte und tatsächliche Upload-Fehlercodes |
| Timeout oder Verbindungsabbruch | Serverzustand und Ergebnis des Schreibvorgangs |
| PHP-Warnung vor JSON | Laufzeit-/Startwarnungen im Log statt im HTTP-Body ausgeben (`display_errors=Off`, `log_errors=On`; wirksame Web-Konfiguration prüfen). |

Rechenbeispiel mit fiktiven Größen: Eine 138-MiB-Sicherung lässt sich nicht durch ein 64-MiB-Uploadlimit übertragen. Auch eine Datei knapp unter `post_max_size` kann wegen Multipart-Overhead zu groß sein. Passe Limits gezielt an den vorgesehenen Betrieb, Ressourcen und Vertrauensbereich an. Prüfe nach einem erforderlichen Dienst-Reload erneut über HTTP. Veröffentliche keine frei zugängliche phpinfo-Seite.

## Verbesserungen in der Anwendung

- Vor dem Upload bekannte wirksame Grenzen anzeigen und zu große Dateien verständlich ablehnen. Beim Erzeugen des Backups schon darauf hinweisen, wenn es voraussichtlich nicht über dieselbe Oberfläche eingespielt werden kann.
- Serverseitig Grenzen und Berechtigungen weiterhin durchsetzen. Liefert eine Infrastrukturkomponente HTTP 413, muss das Frontend den Status auch bei einer HTML-Antwort erklären können.
- API-Antworten zentral auswerten: HTTP-Status, erwartete Medienart, JSON-Syntax und Anwendungsfehler unterscheiden. Keine rohe HTML-Seite oder internen Stacktrace in die Oberfläche übernehmen.
- Bei unklarem Ausgang nach dem Request einen eigenen Zustand anzeigen. Den tatsächlich gespeicherten Stand prüfen, bevor eine Wiederherstellung wiederholt wird.
- Einen dokumentierten administrativen Restore-Weg für große Archive vorsehen, sofern das Projekt ihn tatsächlich unterstützt. Nicht durch bloßes Umgehen der Browserprüfung behaupten, das Serverlimit sei aufgehoben.

## Was gehört ins Archiv?

| Datenart | Regel |
|---|---|
| Benutzerdaten, Vorlagen und notwendige Einstellungen | Konsistent sichern und beim Restore auf Vollständigkeit prüfen. |
| SQLite-Dateien | Konsistente Sicherungsmethode verwenden. Eine unkoordinierte Kopie nur der Hauptdatei kann im WAL-Betrieb unvollständig sein. |
| Lokale Installationskennung, Testmarker und Pfadangaben | Zweck und Geltungsbereich untersuchen. Nicht ungeprüft vom Quellsystem auf das Ziel übertragen. |
| Temporäre Dateien, Sperren, Caches | Nur aufnehmen, wenn eine begründete Wiederherstellungsanforderung besteht. |
| Schlüssel und Zugangsdaten | Bewusst entscheiden, ob sie benötigt werden. Verschlüsselt sichern und gesondert schützen. Keine Aufnahme in Git oder KI-Testdaten. |

Eine Installationskennung kann legitime Aufgaben haben, etwa die Trennung von Test- und Produktivinstanzen. Entferne sie nicht pauschal aus der Anwendung. Wenn sie ausschließlich lokal gilt, erhalte sie beim Restore am Ziel. Akzeptiere ältere Sicherungen mit solch einem Marker nur nach einer ausdrücklichen Kompatibilitätsregel für den exakt bekannten Archivpfad. Verhindere, dass ein Archiveintrag Pfade außerhalb des erlaubten Ziels beschreibt.

## Restore absichern und beweisen

1. Archiv vor dem Schreiben prüfen: gültiges Format, erlaubte Pfade, Schema-/Versionskompatibilität, Integrität, ausreichend Platz und erwartete Inhalte. Absolute Pfade, Pfadtraversal und unzulässige Verknüpfungen ablehnen.
2. Einen konsistenten Rückfallstand erzeugen und parallele Schreibzugriffe kontrollieren. Fehlende Voraussetzungen führen zum Abbruch.
3. Dateien zunächst in einem isolierten Staging-Bereich vorbereiten. Eine Datenbanktransaktion allein schützt keine ersetzten Dateien. Den Austausch mehrerer Dateien und den Rückfall bei Teilfehlern ausdrücklich entwerfen.
4. Nach dem Restore tatsächliche Datenbankintegrität, Referenzen, Dateiinhalte und erwartete Anmeldung prüfen. Bei Fehlschlag nachvollziehbar zurückrollen. Ein erfolgreicher ZIP-Test genügt nicht.
5. Tests mit synthetischen Daten unter einem realen Webserver wiederholen. PHP-CLI-Tests oder der integrierte Entwicklungsserver ersetzen keinen Test der produktiv vorgesehenen Web-SAPI.

| Regressionstest | Erwartetes Ergebnis |
|---|---|
| Sicherung erzeugen, Zustand ändern und wiederherstellen | Gesicherter fachlicher Zustand und zugehörige Dateien stimmen wieder überein. |
| Altes Archiv mit bekannter lokaler Kennung | Kompatibilitätsregel greift, gültige Zielkennung bleibt erhalten. |
| Zielkennung fehlt / Testinstanz | Vorgesehene Initialisierung bzw. Testschutz bleibt wirksam. Kein unbemerkter Wechsel zur Produktion. |
| Beschädigtes, unvollständiges oder unerlaubtes Archiv | Ablehnung vor Datenänderung. |
| Fehler während des Dateiaustauschs | Rückfallstand bleibt nutzbar oder wird nachvollziehbar wiederhergestellt. |
| Datei oberhalb des Uploadlimits, HTML 413, HTML-Anmeldeseite, leere oder defekte JSON-Antwort | Verständliche Rückmeldung, keine irreführende Erfolgsmeldung. |
| Verbindung bricht nach erfolgreicher Speicherung ab | Unklarer Ausgang wird erkannt und tatsächlicher Stand geprüft. |

## Auftrag für Claude Code

```text
Untersuche Backup und Restore vom UI bis zur Datenbank und Webserver-
Konfiguration. Reproduziere den Fehler zuerst mit synthetischen Daten.
Ermittle die tatsächlich empfangene HTTP-Antwort und die wirksamen
Uploadgrenzen. Prüfe die Rolle lokaler Installationskennungen.
Erhalte die Schutzmechanismen und bestehende Archivkompatibilität.
Korrigiere die Ursache mit möglichst kleinen Änderungen und ergänze
Regressionstests für übergroße Uploads, Nicht-JSON-Antworten, fehlerhafte
Archive, Teilfehler und den vollständigen Backup-Restore-Rundlauf.
Prüfe auch über einen eigenen Webserver mit der vorgesehenen SAPI.
Keine Produktivdaten ändern oder veröffentlichen. Keine Fachlogik
außerhalb des Auftrags ändern. Dokumentiere Messwerte, erwartete
Nebenwirkungen, tatsächlich bestandene und nicht ausgeführte Tests.
```

[Wartung und Löschen](wartung.md) · [Speicherfehler](speicherfehler.md) · [Testisolation](testisolation.md) · [Übersicht](README.md)
