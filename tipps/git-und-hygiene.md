# Git, Repository-Pflege und Datenschutz

## Vor dem ersten Eingriff

Im Projektstamm zeigen diese Befehle den aktuellen Branch, die Arbeitskopie, vorgemerkte Änderungen und die lokal bekannten Branch-Zuordnungen.

```sh
git status --short --branch
git diff --stat
git diff --cached --stat
git branch -vv
git log -1 --oneline
```

Prüfe fremde Änderungen, bevor du dieselbe Datei bearbeitest. Ein sauberer Arbeitsbaum sagt nichts darüber aus, ob alle Commits veröffentlicht wurden. Lokal bekannte Remote-Branches können veraltet sein.

## Einen gemischten Arbeitsstand trennen

1. Bestimme, welche Änderung eine andere voraussetzt. Eine neue Route braucht zunächst den Router. Nimm die Grundlage vor der darauf aufbauenden Fehlerkorrektur ab.
2. Bei vorhandenem sauberem Ausgangsstand lassen sich getrennte Änderungen in einem eigenen Worktree prüfen. Beispiel für einen neuen lokalen Branch aus HEAD im Projektstamm:

   ```sh
   git worktree add -b review/ui ../review-ui HEAD
   ```

   Offene Änderungen im ursprünglichen Ordner werden dabei nicht übernommen. Ein Worktree teilt Git-Objekte mit dem Hauptprojekt. Datenpfade und Dienste müssen separat isoliert werden.
3. Wähle zusammengehörige Änderungen mit `git add -p` aus. Neue Dateien einzeln hinzufügen. Prüfe `git diff --cached --stat`, `git diff --cached --check` und den vollständigen vorgemerkten Diff lokal. Teste den zu übernehmenden Stand ohne zusätzliche, unveröffentlichte Änderungen.
4. Bei einem separaten Ausgangsstand kann ein vorwärts und rückwärts geprüfter Patch die Trennung belegen. Vergleiche die betroffenen Dateien und beachte LF/CRLF, bevor du Bytegleichheit behauptest.

## Einen Commit zwischen Rechnern übertragen

Ein Git-Bundle transportiert versionierte Git-Objekte. Lokal geänderte und ignorierte Dateien sind separat zu sichern. Vor der Weitergabe prüfen, welche Historie und damit welche älteren Inhalte das Bundle einschließt.

Beispiel für einen ausdrücklich freigegebenen Zweig `review/ui` auf Basis von `main`. Beide Rechner benötigen die gemeinsame Vorgeschichte. Auf dem Quellrechner im Repository ausführen:

```sh
git bundle create ../review-ui.bundle main..review/ui
```

Die Datei geschützt in den übergeordneten Ordner des Zielrepositories übertragen. Im Zielrepository zuerst prüfen:

```sh
git bundle verify ../review-ui.bundle
git bundle list-heads ../review-ui.bundle
```

Nur bei passender Basis, erwartetem Branch und freiem Zielnamen separat einlesen:

```sh
git fetch ../review-ui.bundle refs/heads/review/ui:refs/heads/review/import
git log --oneline main..review/import
git diff --stat main...review/import
```

Diese Schritte lassen den aktuellen Branch unverändert. Vor einer Übernahme den Diff prüfen und die Tests am importierten Stand ausführen.

## Was kann weg?

| Fund | Entscheidung |
|---|---|
| Alter Regressionstest | Behalten, bis die Regel entfällt oder eine gleichwertige Abdeckung nachgewiesen ist. |
| Einmal-Diagnose | Dokumentation, Aufgabenplanung, dynamische Aufrufe, Datenzugriffe und verbleibenden Nutzen prüfen. |
| Zwei ähnliche Messskripte | Gemeinsame Funktion oder Schalter einführen. Beide Fassungen mit identischen Daten vergleichen. Zeitabhängige Messungen gesondert beurteilen. |
| Auditbilder und Rohprotokolle | Bereinigte, verlinkte Belege und reproduzierbare Messwerkzeuge auswählen. Übrige Ausgaben gezielt ignorieren und außerhalb des Projekts ablegen. |
| Abhängigkeiten und große Schriftdateien | Wiederherstellung aus dem Paketmanager und tatsächliche Ausgabe testen. Automatische Installations-Hooks dokumentieren. |
| Archiv, Git-Bundle, Datenbank oder Zugangsdaten | Außerhalb des Webstamms geschützt aufbewahren. Eine Ignore-Regel schützt keine bereits versionierten Inhalte. |

## Wenn sensible Daten auftauchen

- Unterbrich die Veröffentlichung, begrenze den Zugriff und informiere die verantwortliche Stelle. Ersetze offengelegte Zugangsdaten unverzüglich. Gib im Chat nur Pfad, Kategorie, Anzahl und betroffene Stände an.
- Prüfe den aktuellen Stand, alle relevanten historischen Dateinamen, Branches, Tags, Remotes, Kopien und Sicherungen. Ein gelöschter Test kann in früheren Commits noch Daten enthalten. Ein Musterscan kann auch Namen oder Bilder übersehen.
- Trenne die fachliche Korrektur der Testdaten von einer möglichen Historienbereinigung. Plane Letztere mit den Verantwortlichen, prüfe sie zuerst an einer geschützten Kopie und vergleiche den aktuellen Dateibaum. Keine pauschale Überschreibung unbekannter Remote-Stände.
- Koordiniere die Umstellung aller Klone. Prüfe auch Pull Requests, Forks, Serverreste und die Hinweise des Hosters. Alte Sicherungen bleiben schutzbedürftig. Ein erfolgreicher Push allein belegt keine vollständige Entfernung.
- Für die Zukunft vor dem Commit die vorgemerkten Inhalte und in CI den vorgesehenen Umfang prüfen. Nutze synthetische Muster, keine Ausschlussliste echter Personenwerte. Protokolliere Treffer ohne ihre Inhalte.

## Auftrag für die Bestandsaufnahme

```text
Arbeite nur lesend. Prüfe versionierte Pfade und Referenzen. Öffne keine
Nutzdaten oder Sicherungen. Gruppiere Funde nach Behalten, Zusammenführen,
Auslagern, Entfernen oder Ungeklärt. Nenne pro Vorschlag Beleg, mögliche
Abhängigkeiten, Risiko und Gegenprobe. Keine Datei löschen oder verschieben.
```

[Git-Diff](https://git-scm.com/docs/git-diff) · [Worktrees](https://git-scm.com/docs/git-worktree) · [Bundles](https://git-scm.com/docs/git-bundle) · [GitHub zum Entfernen sensibler Daten](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) · [Weitere Tipps](README.md)
