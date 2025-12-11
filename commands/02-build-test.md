# Command: build-test

Triggered when the user asks to run or explain CI, lint, unit, integration, or coverage tasks. Use the following structure:
- `PLAN:` with environment, toolchain (Node + npm/pnpm or Python + poetry/venv), and what will be executed.
- `EXECUTE:` include the actual commands (e.g., `pnpm lint`, `pnpm test:api`, `python -m pytest services/auth`, `nyc report --reporter=text-summary`).
- `METADATA:` list `job`, `exit`, `duration_ms`, `coverage` (from `nyc`, `coverage.py`, or `c8`), `metrics` (if there were Prometheus/Grafana snapshots), and `artifacts` (reports, coverage files).
- `REFLECT:` mention successes, failures, and whether test coverage moved (mention thresholds like `>=80%`).

Tips:
- Keep watchers in mind: mention `Prometheus/Grafana` only when there are metrics to share.
- If tests hit slow paths, mention GitHub Actions job names to help humans correlate logs.
