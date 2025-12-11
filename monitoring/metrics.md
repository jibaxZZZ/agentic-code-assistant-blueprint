# Monitoring Metrics (Prometheus + Grafana)

This file tells the LLM what to look for in Prometheus/Grafana after deployments/tests:
- `api_latency_seconds{service="api"}` should be under 500ms in `prod`, 1s in `dev`.
- `queue_depth` metrics must not rise above 10 for more than 2 consecutive `interval` scrapes.
- Capture Grafana dashboard links and mention them as `grafana_panel: <dashboard-url>` in your `METADATA` block.
- Mention coverage metrics from `coverage-summary.json` or `nyc` outputs.
- Align every monitoring summary with `hooks/observation-stream.md` so they feed back into the reflection.
