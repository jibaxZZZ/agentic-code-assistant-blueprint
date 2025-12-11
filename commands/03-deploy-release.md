# Command: deploy-release

Use for builds targeting Docker registries, AWS, VPS, or GitHub Actions release flows.
Structure your response:
- `PLAN:` describe the Docker image tag, `ENV`, and target host (AWS Fargate/ECS/EKS or on-prem VPS via SSH/Ansible).
- `PREP:` mention `docker build --file Dockerfile`, `docker compose -f docker-compose.prod.yaml`, and any env files (`.env.prod`, `.env.stage`).
- `EXECUTE:` show commands that build, test, push images, update manifests, and trigger GH Actions workflows (`workflow_dispatch` or `gh workflow run`). If using AWS CLI, include `aws ecs update-service` or `aws eks update-kubeconfig` commands.
- `METADATA:` include `job`, `exit`, `artifact`, `registry`, `deployment_manifest`, and `metrics` (link to Grafana/Prometheus dashboards). Mention code coverage numbers pulled from `artifacts/coverage-summary.json`.
- `ROLLBACK:` describe how to revert (e.g., use GitHub Actions job `rollback-release`, `aws ecs update-service --force-new-deployment --image <previous-tag>`).
- `REFLECT:` mention whether monitoring hooks (`hooks/observation-stream.md`) saw alerts or anomalies.
