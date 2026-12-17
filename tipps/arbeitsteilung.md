# Claude Code und GPT-6.3 Astra im selben Projekt einsetzen

Ein Abschlussbericht meldete drei lokale Commits. Der Vergleich mit dem lokal gespeicherten Stand des Remote-Branches ergab vier. Die drei Commits des aktuellen Auftrags waren korrekt aufgezählt. Eine frühere Änderung wartete aber ebenfalls auf die Veröffentlichung. Genau dafür lohnt sich ein zweiter Blick auf das Repository.

Dieser Praxisbericht beschreibt die Arbeit an einer bestehenden Verwaltungsanwendung. „GPT-6.3 Astra“ ist die im Projekt verwendete Bezeichnung für die zweite Assistenz in ChatGPT/Codex. Die Rollen lassen sich auch mit anderen Modellen oder zwei getrennten Sitzungen besetzen.

## Wer übernimmt welche Aufgabe?

| Rolle | Verantwortung | Ergebnis |
|---|---|---|
| Projektverantwortliche Person | Erklärt den tatsächlichen Arbeitsablauf, entscheidet über Zielkonflikte und prüft die Bedienung | Fachliche Vorgaben und Freigabe |
| GPT-6.3 Astra | Zerlegt das Vorhaben, formuliert Aufträge, prüft ausgewählte Änderungen und hält übertragbare Erkenntnisse fest | Abnahmekriterien, belegte Befunde und nächster Auftrag |
| Claude Code | Verfolgt den Ablauf im Code, implementiert Änderungen, erstellt Testdaten und führt Tests in isolierten Kopien aus | Diff, Tests, Screenshots, Bericht und vereinbarte Commits |

Die Übergabe erfolgte über kopierte Aufträge und Berichte. Wo ein gemeinsamer Dateizugriff möglich war, konnte die zweite Assistenz den Bericht direkt mit dem Arbeitsstand vergleichen. Ohne diesen Zugriff bleibt eine Einschätzung auf die übergebenen Belege beschränkt.

## Was GPT-6.3 Astra konkret beigetragen hat

- **Planung und Priorisierung.** Aus dem Wunsch nach besserer Lesbarkeit entstanden getrennte Aufgaben für Kontrast, Typografie, Abstände und Bedienwege. Als beim Umbau eines Menüs ein möglicher Datenverlust auffiel, bekam die Korrektur einen eigenen Auftrag vor der weiteren UI-Arbeit.
- **Anforderungen präzisieren.** Die Projektleitung brauchte das Löschen und erneute Erstellen eines einzelnen Dokuments. Astra übernahm diese Vorgabe in die Aufträge und grenzte sie vom Leeren eines ganzen Bestands ab.
- **Tests schärfen.** Für eine gefilterte Liste genügt die Zeilenzahl allein nicht. Zwei Zeilen können die falschen Einträge enthalten. Gefordert wurden deshalb die erwarteten IDs, eine Gegenprobe am alten Stand, ein Direktaufruf mit gespeicherten Filtern und ein leerer Bestand.
- **Quellcode lesen.** Astra verglich die Ereignisbehandlung zweier Abbruchknöpfe, verfolgte Löschaufrufe bis zu den Datenbankbefehlen und prüfte nach dem Umbau, welche Schlüssel tatsächlich entfernt werden.
- **Oberfläche beurteilen.** Auf einer Aufnahme bei 1024 × 768 mit großer Schrift war vom Navigationspfad nur ein Zeichen zu sehen. Nach der Korrektur war auf der Vergleichsaufnahme der Pfad wieder lesbar. Die übrigen Messreihen stammten von Claude Code.
- **Git und Testberichte abgleichen.** Astra prüfte Arbeitsverzeichnis, Commit-Reihenfolge, Dateiumfang und ausgewählte Diffs. Die vollständigen PHP- und Browserläufe wurden von Claude Code gemeldet. Astra hat sie bei diesem Review nicht selbst wiederholt.
- **Wissen weitergeben.** Während Claude Code an der Anwendung arbeitete, pflegte Astra verallgemeinerte Anleitungen, Vorlagen und Links in edualC ein und las die veröffentlichten Dateien zur Kontrolle zurück.

## Vier Fälle, in denen die Aufteilung geholfen hat

### 1. Ein bestandener Test übersieht verlorene Einstellungen

Eine Löschroutine sicherte eine bekannte Einstellung, leerte die gesamte Tabelle und schrieb den gesicherten Wert zurück. Der entscheidende Prüfauftrag war, zusätzlich einen **unbekannten Schlüssel** einzufügen. So ließ sich zeigen, ob auch künftige Einstellungen überleben. Claude Code wies den Fehler am alten Stand nach und begrenzte das Löschen auf die zugehörigen Importangaben.

Beim Abgleich mit benachbarten Funktionen fanden sich vier weitere pauschale Löschbefehle. Die Folgetests deckten auch wiederholtes Leeren und einen erzwungenen Fehler während der Transaktion ab. [Prüfplan für Löschfunktionen](wartung.md)

### 2. Zwei gleiche Beschriftungen erfüllen nur manchmal denselben Zweck

Bei einer Neuanlage führten zwei Abbruchknöpfe zur selben Funktion. Beim Bearbeiten einer bestehenden Person diente der obere Knopf als Rückweg zur Liste. Der Auftrag begrenzte die Bereinigung auf den passenden Zustand. Claude Code konnte anschließend beide Bedienwege getrennt testen. [Dopplungen beurteilen](ui-duplikate.md)

### 3. Ein erfolgreicher Lauf lässt eine Frage offen

Die Tests für den Eingabefokus bestanden. Beim Lesen des Diffs fiel auf, dass die Wiederherstellung getippter Werte ausdrücklich für die Neuanlage vorgesehen war. Ob Änderungen an bestehenden Datensätzen beim Wechsel der Ansicht erhalten bleiben, brauchte einen eigenen Test. Daraus entstand der Folgeauftrag zum Schutz ungespeicherter Eingaben. Im anschließenden Test scheiterte der letzte von mehreren Schreibvorgängen. Die Eingaben blieben sichtbar, obwohl bereits ein Teil der Daten gespeichert war. Der [Prüfplan für Speicherfehler](speicherfehler.md) trennt diese Beobachtungen.

### 4. Die Einzelprüfung besteht, die Summe bleibt falsch

Die erste Fassung bestand 69 Prüfungen für Anzeigeformate. Astra führte anschließend die Funktionen für Betragsvergleich und Summierung gemeinsam mit zwei synthetischen Werten aus. Für 100 und −90 ergab sich 190. Claude Code stellte die Summenbildung auf den gespeicherten Betrag mit Vorzeichen um. Beim erneuten Vergleich lieferten die beiden Rechenwege 190 und 10. Das [ausführbare Beispiel](formatierung.md) zeigt, wie man den Unterschied mit wenigen Zeilen nachstellt.

## Wann lohnt sich der zweite Durchgang?

| Vorteil | So wird er überprüfbar |
|---|---|
| Eine zweite Perspektive deckt blinde Flecken auf | Gib zuerst Ziel, Ausgangsstand und Diff weiter. Lass die zweite Sitzung eigene Prüffragen formulieren, bevor sie die Schlussfolgerung der ersten liest. |
| Wartezeit lässt sich nutzen | Während eines Browserlaufs kann die zweite Sitzung Testfälle entwerfen oder eine getrennte Dokumentation pflegen. Der gemessene Anwendungsstand bleibt stabil. |
| Fachentscheidungen überstehen einen Sitzungswechsel | Übernimm bestätigte Regeln mit ihrem Test in die [CLAUDE.md](claude-md.md). Halte offene Fragen in der [Übergabe](sitzungen.md) fest. |
| Der Auftrag bleibt überschaubar | Gib dem umsetzenden Modell die betroffenen Dateien und Abnahmekriterien. Reiche beim Review nur die relevanten Belege nach. |

Für eine einzelne Textkorrektur reicht meist eine Sitzung. Bei Löschfunktionen, gemeinsam genutzten Komponenten oder widersprüchlichen Testergebnissen lohnt sich die zusätzliche Prüfung eher. Beide Modelle können dieselbe Annahme übernehmen. Ein reproduzierbarer Gegenversuch wiegt deshalb mehr als zwei übereinstimmende Einschätzungen.

**Kosten und Zeit wurden hier nicht vergleichend gemessen.** Ein zweiter Kontext kann zusätzliche Tokens kosten. Vergleiche bei ähnlichen Aufgaben die Gesamtkosten beider Sitzungen, die Zeit bis zur Abnahme, Nacharbeiten und übersehene Fehler. [Messblatt zur Modellwahl](modellwahl.md)

## Zwei Aufträge zum Kopieren

### Für Claude Code · Umsetzung

```text
Prüfe in einer isolierten Kopie, ob beim Leeren eines Imports unabhängige
Einstellungen verloren gehen. Verwende nur synthetische Daten und ergänze
einen unbekannten Schlüssel. Zeige den Fehler zuerst am alten Stand.
Ändere nur den betroffenen Datenzugriff. Prüfe danach dieselben Fälle,
erneutes Leeren, erneuten Import und einen erzwungenen Teilfehler.
Nenne Ausgangsstand, geänderte Dateien, Testbefehle, Exit-Codes und Lücken.
Melde verwandte Fundstellen getrennt. Keine Veröffentlichung.
```

### Für die zweite Sitzung · Review

```text
Prüfe lesend, welche Daten laut Auftrag verschwinden und welche bleiben
müssen. Vergleiche Ausgangsstand und tatsächlichen Diff. Suche zuerst
selbst nach einem Fall, in dem der Test trotz Datenverlust bestehen könnte.
Gleiche danach deine Befunde mit dem Abschlussbericht ab.
Nenne je Befund die Fundstelle, mögliche Auswirkung und kleinste Gegenprobe.
Trenne selbst beobachtete Ergebnisse, übernommene Testberichte und Annahmen.
Wenn der Zugriff fehlt, benenne den fehlenden Beleg. Ändere keine Dateien.
Empfiehl abschließend genau den nächsten sinnvollen Schritt.
```

## Übergabe ohne vertrauliche Daten

Übermittle nur freigegebene Ausschnitte. Entferne echte Datensätze, Zugangsdaten, persönliche Pfade und identifizierende Bildinhalte. Nutze für Screenshots eine [isolierte Testkopie](testisolation.md). Wenn zwei Sitzungen parallel arbeiten, sollte nur eine denselben Code verändern. Halte den geprüften Commit und lokale Abweichungen fest, damit die Abnahme zum getesteten Stand passt.

**Erfahrungsstand vom 17. Dezember 2026** · Grundlage sind Projektaufträge, lokale Git-Vergleiche, ausgewählte Quelltexte, Screenshots und die abgegebenen Testberichte. Die beiden Kopiervorlagen sind verallgemeinerte Beispiele. Der Bericht erlaubt keine Rangfolge der Modelle.

[Git-Stand prüfen](git-und-hygiene.md) · [Regressionstests](regressionstests.md) · [Alle Tipps](README.md)
