# Hooks, MCP, and Observers (LLM-facing)

## Hook summary
- **`pre_tool_use`** – This is your guardrail. Before executing any CLI line, run the safe parser in `commands/hooks/guard`. Validate for `rm -rf`, unsanitized `npm install`, or `python` commands that touch `prod` secrets. Ask for human confirmation if the matcher flags `sudo`, `curl | bash`, or any network-executing operation.
- **`post_tool_use`** – After a command, run formatters (`pnpm lint`, `python -m black`) and capture diffs with `git status --short`. Append this data to the `STATUS:` block in your response so downstream agents can compare outputs.
- **`observation_stream`** – After deployments or tests, stream GH Actions logs, Docker Compose health checks, and Prometheus alerts (via `monitoring/metrics.md`). If an MCP request was involved, reference `mcp/mcp-standards.md` in the MONITOR section.

## MCP expectations
Use MCP as your documentation and consent gate. Stick to the Model Context Protocol spec (June 2025) and the Agentic AI Foundation guidelines from December 2025. Always perform `search-docs` before touching unfamiliar modules (Radix, Tailwind, AWS SDKs, Nest guns). Keep your token budgets aligned with instruction: architecture queries 50%, status checks 15%, guard/confirmation 35%.

## Observation playback
Every GH Actions/Docker run must produce structured metadata:
```
METADATA:
  job: <job-name>
  exit: <code>
  timings: <ms>
  coverage: <percentage>
  metrics: <prometheus/grafana snapshot>
```
Use this block in your reflection so human supervisors know exactly what happened.
