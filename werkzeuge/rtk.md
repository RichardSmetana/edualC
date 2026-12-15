# RTK – Rust Token Killer

RTK kürzt Ausgaben unterstützter Befehle, bevor sie in den Modellkontext gelangen. Starte mit einer manuellen Gegenprobe. So bleibt sichtbar, was der Filter auslässt.

## Windows und PowerShell

```powershell
winget install rtk-ai.rtk
```

Öffne nach der Installation ein neues Terminal in einem Testrepository.

```powershell
rtk --version
git status
rtk git status
rtk gain
```

Vergleiche neue, veränderte und vorgemerkte Dateien. Prüfe bei eigenen Testskripten auch Warnungen, übersprungene Tests, Fehler und Exit-Codes. Für eine Commit-Freigabe den vollständigen Diff lesen.

## Optionale Automatik

`rtk init -g` richtet die globale Integration für Claude Code ein. Prüfe zuvor bestehende Hooks und den angebotenen Umfang. Ein optionaler API-Proxy ist eine separate Entscheidung. Starte Claude anschließend neu und prüfe mit `rtk gain --history`, ob die tatsächlich genutzte Shell und die gewünschten Befehle erfasst werden.

**Erfahrungsstand:** Befehle aus der Projektanleitung. Die angezeigte Einsparung betrifft aufbereitete Ausgaben. Sie lässt sich nicht pauschal auf Sitzungskosten oder Abo-Limits übertragen.

[RTK auf GitHub](https://github.com/rtk-ai/rtk) · [Messprotokoll](../tipps/modellwahl.md) · [Bereichsübersicht](README.md)
