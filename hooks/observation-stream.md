# Hook: observation-stream

Stream structured logs and metrics after heavy operations (deployments, major tests):
- Format:
```
OBSERVE:
  job: <GitHub Actions job>
  env: <ENV>
  metrics:
    prometheus_snapshot: <url-or-json>
    grafana_panel: <url>
    docker_health: <status>
```
- Include MCP context if relevant (e.g., `MCP: search-docs aws ecs deploy`).
- Mention anomalies in `REFLECT:` so humans know if the plan diverged.
