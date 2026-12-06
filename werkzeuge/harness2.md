# Google Harness²

**google-research/harness2** ist ein eigenständiges Forschungsframework. Es variiert Komponenten rund um ein Modell, etwa Prompts, Werkzeuganweisungen und Speicher. Es untersucht, welche Änderungen bei einer Aufgabe helfen und welche Erkenntnisse auf spätere Aufgaben übertragbar sind. Die Modellgewichte bleiben dabei gleich.

**Lokale Demo unter Linux** mit Git, Python 3.12 und `uv`. Sie benötigt keine Modell-Zugangsdaten.

```bash
git clone https://github.com/google-research/harness2.git
cd harness2
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

Die Demo schreibt ihre Ergebnisse nach `runs/demo`. Modellgestützte Benchmarks haben zusätzliche Abhängigkeiten und können API-Kosten verursachen. [Repository und Demo](https://github.com/google-research/harness2) · [Benchmark-Setup](https://github.com/google-research/harness2/blob/main/docs/SETUP.md)

[Zur Bereichsübersicht](README.md)
