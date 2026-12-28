# Portfolio Climate Risk and Emissions Analytics

Synthetic learning project built Dec 2026 for internship preparation. Architecture: ingest -> validate -> analyse -> report -> monitor.

- Calculated financed emissions and carbon intensity by holding, sector and region using documented coverage and estimation rules.
- Compared portfolio metrics with benchmarks, separating allocation effects from company level emissions changes over time.
- Flagged stale or inconsistent emissions data with confidence scores so analysts know where estimates need review.

Run: `python3 main.py`  Tests: `python3 -m pytest -q` or unittest.
