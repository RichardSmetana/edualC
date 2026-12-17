# Hybride KI-Entwicklungsumgebung

Stand: 17.12.2026. Architekturvorschlag, noch nicht praktisch validiert.

## Organisation

```mermaid
flowchart TD
 A[Entwicklungsaufgabe] --> B{Vertrauliche Daten?}
 B -->|Ja oder unklar| L[Isolierte lokale Umgebung]
 L --> O[Ollama]
 B -->|Nein| C[OpenCode oder native CLI]
 C --> D{Komplexität und Budget}
 D --> P[Claude Code / Codex]
 D --> R[OpenRouter / Gemini]
 D --> O
 P --> T[Tests und Review]
 R --> T
 O --> T
 T --> G[Git-Commit]
```

OpenCode ist eine quelloffene Oberfläche (MIT) für mehrere Modellanbieter. Native Claude-Code- und Codex-CLI bleiben Alternativen. Abonnement-Anmeldung, verfügbare Modelle und Gratis-Kontingente sind vor Einsatz anhand der aktuellen Anbieterbedingungen zu prüfen; ein Abo beinhaltet nicht automatisch API-Guthaben.

| Rolle | Backend | Aufgabe |
|---|---|---|
| Datenschutz | Ollama | Lokale Analyse vertraulicher Daten |
| Entwickler | Claude / Codex | Komplexe Änderungen |
| Architekt | Codex / Claude | Planung |
| Reviewer | Unabhängiges Modell | Diff und Regressionen |
| Tester | Ollama / OpenRouter | Synthetische Testdaten |
| Dokumentation | Ollama / günstiges Cloud-Modell | README und Changelog |

Agenten können in OpenCode eigene Modelle und Berechtigungen erhalten. Automatisches Routing ist ein zu implementierendes Konzept, keine garantierte Standardfunktion. Bei ausgeschöpftem Kontingent Anbieter wechseln statt Zugangsdaten zu teilen. Zusatzverbrauch nach API-Preisen separat begrenzen und messen.

## Datenschutz

Cloud-Agenten ausschließlich in einem bereinigten Arbeitsverzeichnis ohne Echtdaten, Datenbankkopien, Secrets, personenbezogene Logs oder entsprechende Git-Historie ausführen. Lokale Agenten in einer separaten Umgebung ohne ausgehenden Internetzugriff betreiben; auch externe MCP-Tools, Telemetrie und Cloud-Fallbacks deaktivieren. Agentenanweisungen und .gitignore allein sind keine Sicherheitsgrenze. Nur synthetische Fixtures und geprüfte Diffs zwischen Umgebungen übertragen. Unklare Daten grundsätzlich lokal behandeln.

## Beispiel: Proxmox mit 128 GiB RAM und AMD Radeon 890M

| Budget | GiB |
|---|---:|
| Ollama (Zielbudget) | 64 |
| Proxmox | 8 |
| ZFS ARC | 8 |
| Hausautomatisierung | 4 |
| Open WebUI / SearXNG | 4 |
| Weitere Container | 8 |
| Reserve | 32 |
| Gesamt | 128 |

Budgets sind keine festen Reservierungen. Bei geringer NAS-Last sind 8 GiB ARC ein Startwert, anhand der Cache-Statistik und I/O-Latenz prüfen. BIOS zunächst mit kleiner UMA-Reservierung testen. Dynamische GPU-Speichernutzung hängt von Firmware, Kernel, AMD-Treiber, Backend und Container-Konfiguration ab; GTT ist nicht gleich dedizierter VRAM. GPU-Speicher kann außerhalb des LXC-Speicherlimits anfallen. Host-Speicher und OOM-Ereignisse überwachen. Keine 64 GiB fest reservieren, bevor Messungen den Bedarf zeigen. Vulkan und ROCm anhand der tatsächlich unterstützten Versionen vergleichen.

## Lokale Modelle

- Qwen3-Coder 30B: erster Baseline-Test für agentisches Coding.
- Qwen3-Coder-Next 80B: quantisiert testen, sofern Modellgewichte, KV-Cache und Laufzeitpuffer ins Budget passen.
- GPT-OSS 120B: bei 64 GiB Zielbudget nicht als Standard einplanen; Speicherbedarf zuerst messen.

Mit einem geladenen Modell und moderatem Kontext beginnen. Kontext schrittweise bis beispielsweise 32k erhöhen. Mit `ollama ps`, `free -h` und Host-GPU-Metriken prüfen, ob GPU-Offload tatsächlich erfolgt. Identische Coding-Aufgaben vergleichen: Tokens/s, Zeit bis zur ersten Antwort, Spitzen-RAM, Werkzeugaufrufe und bestandene Tests. Keine garantierten Geschwindigkeitsangaben ohne Messung.

## Arbeitsablauf

1. Aufgabe und Datenklasse festlegen.
2. Modell und isolierten Arbeitsbereich wählen.
3. Git-Ausgangsstand sichern und Änderungen planen.
4. Implementieren und automatisierte Tests ausführen.
5. Diff unabhängig prüfen; vertrauliche Inhalte bleiben lokal.
6. Geprüfte Änderungen committen und Übergabe dokumentieren.

## Offizielle Einstiege

- [OpenCode](https://opencode.ai/)
- [Ollama](https://ollama.com/)
- [Open WebUI](https://openwebui.com/)
- [OpenRouter](https://openrouter.ai/)
- [Claude Code](https://code.claude.com/)
- [Codex](https://github.com/openai/codex)

Siehe auch [Modellwahl](modellwahl.md), [Arbeitsteilung](arbeitsteilung.md) und [Testisolation](testisolation.md). Anbieterbedingungen und Hardwarekompatibilität wurden für diesen Architekturvorschlag nicht erneut live verifiziert.
