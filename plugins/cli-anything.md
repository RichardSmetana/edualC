# CLI-Anything

Bestehende Software per Kommandozeile steuern.

Das Plugin analysiert den Quellcode einer Anwendung und erzeugt eine dazu passende CLI. So kann ein Agent wiederkehrende Bedienabläufe skripten. Unter Windows nennt das Projekt [Git for Windows](https://github.com/git-for-windows/git) für seine Bash-Aufrufe. Die WSL-Alternative des Projekts bezieht sich auf die Kommandozeile. Beachte die [Einschränkung für Desktop-Sitzungen](../tipps/windows-skills-plugins.md).

```text
/plugin marketplace add HKUDS/CLI-Anything
/plugin install cli-anything
```

**Konkretes Beispiel mit [GIMP](https://gitlab.gnome.org/GNOME/gimp):** Im Terminal zuerst [den Quellcode holen](https://developer.gimp.org/core/submit-patch/) und Claude im übergeordneten Verzeichnis starten.

```sh
git clone --recurse-submodules https://gitlab.gnome.org/GNOME/gimp gimp
claude
```

Danach in Claude Code `/cli-anything ./gimp` eingeben. Erkennt eine ältere Version den Befehl trotz geladenem Plugin nicht, dokumentiert das Projekt die Form `/cli-anything:cli-anything ./gimp`. [Repository und Schnellstart](https://github.com/HKUDS/CLI-Anything)

[Zur Bereichsübersicht](README.md)
