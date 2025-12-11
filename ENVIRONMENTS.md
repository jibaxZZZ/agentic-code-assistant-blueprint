# Environment Strategy (dev/stage/prd switch)

## Conventions
- All deployments read from `.env.${ENV}`. Replace `<PLACEHOLDER>` with `DEV_`, `STAGE_`, or `PRD_` prefixes for tokens/keys (e.g., `DEV_AWS_REGION`, `PRD_DB_PASSWORD`). Do not expose values—document only the placeholder name.
- Keep `.env.example` inside the repo with comments describing the intent of each variable.
- GitHub Actions uses matrices keyed by `ENV` and `SERVICE`. Each job loads the matching `.env.${ENV}` before running.

## Environment-specific behaviors
| Environment | Workflow | Notes |
|-------------|----------|-------|
| `dev` | Local `pnpm dev`, `python -m uvicorn` with hot reload | Verbose logs, mocked services, `dev`-only feature flags; allow auto-refresh on failure for rapid experimentation |
| `stage` | `docker compose -f docker-compose.stage.yml` + feature branches | Mirrors production: uses staging DBs, limited traffic, contact `stage` support channel on failure |
| `prd` | GitHub Actions triggers auto deployment, runs smoke tests and load balancer updates | Minimal logs, CSP/Strict-Fetch enforced, automatic rollback triggered via `commands/03-deploy-release.md` metadata if any smoke test fails |

## Secrets and rotation
- Rotate `GITHUB_TOKEN`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `VAULT_TOKEN`, and any service-specific tokens quarterly. Document rotation steps in the `security` command file.
- Use the `.codex` instructions to remind Codex to require explicit confirmation before editing secret names or adding new environment variables.
