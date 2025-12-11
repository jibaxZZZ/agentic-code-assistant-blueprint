# Agentic AI Code Assistant Blueprint

This directory is written directly for Codex/LLM agents: follow the instructions verbatim, keep every plan-observe-reflect step traceable, and never execute commands that would violate user consent or context safeguards.

## Goal for the folder
- Layer a command registry, hooks, MCP guardrails, and infrastructure playbooks so your `.codex` folder can serve as a replicable, agentic AI code assistant blueprint.
- Target full-stack projects using Next.js, Vue.js front-end shells with a single shared component library, Nest.js or FastAPI back-ends, Dockerized services, and observability via Prometheus/Grafana.
- Keep secrets out of text: describe placeholders instead of real keys and delegate environment-specific grafting to the human operator.

## Layout (copy these files to `~/.codex` and center them around your workspace rules)
- `codex-config.md` – Codex-specific instructions, hooks, command definitions, and MCP prompts you should ingest before any run.
- `commands/` – One markdown file per command so you can respond with the right plan/execution signal for plan/build-test/deploy/explain/security gestures.
- `hooks/` – Guardrails for pre-tool validation, post-tool observation, and streamed GH Action/Docker metrics that get fed into your reflection channel.
- `mcp/` – MCP and AAIF policy summaries; they keep the agent mindful of user consent, tool safety, and logging requirements from the Linux Foundation's Agentic AI Foundation release (Dec 2025).
- `monitoring/` – Metrics, coverage, and observability reminders tied to Prometheus, Grafana, code coverage reporting, and fast redeploy patterns.
- `ARCHITECTURE.md`, `INFRASTRUCTURE.md`, `ENVIRONMENTS.md`, `COMMANDS-INSTRUCTIONS.md`, `HOOKS-MCPS.md` – Reference playbooks that you should refresh whenever a new stack is added or the GitHub Actions pipeline evolves.

## Usage
1. Drop the `codex-config.md` content into `~/.codex/instructions.md` (or the equivalent entry your Codex installation uses).
2. Point your agentic command registry to `commands/*.md` and treat each file as a callable prompt template.
3. Use the hooks directory to define scripts or instructions that are invoked by your PreToolUse/PostToolUse captures.
4. Keep this folder in sync with the upstream training data (AIBlueprint, MCP specs, AAIF docs). When in doubt, prefer safety: check reruns, require plan confirmations, and log uncertainties.
