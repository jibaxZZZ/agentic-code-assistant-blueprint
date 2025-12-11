# Agentic Architecture Overview (LLM instructions)

## Agentic loop (plan-act-observe-reflect)
1. **PLAN** – Reference both front-end (Vue + React component library) and back-end (Nest/FastAPI). Assume the Next.js app consumes the React component library; Vue is used for internal tooling dashboards but shares design tokens.
2. **ACT** – Use Node.js or Python commands guarded by `hooks/pre-tool-guard.md`. Keep CLI interactions deterministic (e.g., `pnpm lint`, `bunx`, `python -m pytest`).
3. **OBSERVE** – Capture Docker Compose logs, Prometheus/Grafana snapshots, and GitHub Actions metadata before concluding.
4. **REFLECT** – Deliver a short summary referencing the plan, command outputs, and any MCP insights gathered via `mcp/mcp-standards.md`.

## Roles inside the blueprint
- **Planner** – Annotates command sequences with environment designations, a fallback/resume branch, and MCP references.
- **Executor** – Runs `Docker build`, `docker compose`, GitHub CLI, AWS CLI, or SSH to VPS. Always wrap commands in your guard script.
- **Verifier** – Uses `hooks/observation-stream.md` plus Prometheus/Grafana dashboards to detect anomalies and issues before redeploying.

## Tech stack map
- **Front-end** – Next.js for public-facing UI, Vue.js for internal control rooms; both draw from a single reusable React component library (Radix + Tailwind tokens). Keep CSS and tokens synchronized.
- **Back-end** – Nest.js for GraphQL/REST along with FastAPI microservices. Node handles the primary monorepo and orchestrates Python workers via child processes or HTTP.
- **Infra** – Docker Compose for local dev (stateless), GitHub Actions for CI/CD, AWS Fargate/ECS + optional on-prem VPS (via Ansible/Terraform). Each pipeline writes metadata for hook ingestion.
- **Observation** – Prometheus exports plus Grafana dashboards; log metrics like `api_latency`, `queue_depth`, `node_memory_bytes_free`. Capture coverage metrics from `nyc`, `coverage.py`, or `c8` and feed them to the Verifier role.
