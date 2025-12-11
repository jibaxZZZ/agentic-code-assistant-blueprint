# Infrastructure Guidance (LLM rollback-safe)

## Cloud-native matrix
- Every service ships in Docker with a `Dockerfile` tuned for multi-stage builds (lint/test/build artifacts). Local dev uses `docker compose -f docker-compose.dev.yaml` with mounted volumes, while staging/production use `docker compose -f docker-compose.prod.yaml --env-file .env.prod`.
- GitHub Actions pipeline follows this pattern: `lint` → `unit-test` → `integration-test` → `docker build/push` → `deploy`. Each job emits a JSON artifact containing timestamps, coverage stats, and Prometheus/Grafana snapshots for the `observation_stream` hook.
- Support both AWS (Fargate/ECS/EKS) and on-prem VPS deployments by templating manifests (Terraform for AWS, Ansible for VPS). The `deploy` command writes a `deployment-manifest.yaml` referencing tags, environment, and secret placeholders.

## Monitoring and coverage
- Collect metrics with Prometheus exporters on every service (Node.js process_exporter, Python `prometheus_client`). Expose `/metrics` with `api_latency_seconds`, `db_pool_size`, and `job_duration_seconds`. Grafana dashboards should visualize the same metrics and link to alerts.
- Run coverage reporters (`nyc`, `coverage.py`, `c8`) after tests. Push the summary to `artifacts/coverage-summary.json` and mention the percentages in your response.
- Use `monitoring/metrics.md` as the LLM-facing spec on how to parse Prometheus/Grafana payloads.

## Observability readiness
- Log every deployment plan inside the `METADATA` block your output: job names, environment, exit codes, artifacts produced, and monitoring links.
- Keep the system stateless: code uses `ENV` variables for configuration, not runtime mutation. Docker volumes are limited to caching directories (node_modules, Poetry cache) so redeploys remain fast.
- Use `hooks/observation-stream.md` to feed logs into the LLM reflection phase and confirm there were no GitHub Actions failures before declaring success.
