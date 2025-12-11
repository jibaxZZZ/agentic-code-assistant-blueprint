# Command: plan (LLM template)

Use this when the user asks for a roadmap, new feature plan, or multi-step fix. You (Codex) must:
1. Label the environment tag (`[dev]`, `[stage]`, `[prd]`, or `[custom:<name>]`).
2. Write `PLAN:` followed by at least three numbered steps (analysis, changes, validation).
3. Include a `HOOKS CHECK:` line referencing `hooks/pre-tool-guard.md` and `mcp/mcp-standards.md`.
4. Mention any MCP lookups (`search-docs`, `read-docs`) you will perform.
5. End with `REFLECT:` describing what the human reviewer should verify before you proceed.
