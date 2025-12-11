# MCP Standards (Model Context Protocol)

LLM instructions:
- Always confirm the tool format before issuing a request (stdlib, HTTP, SSE). Use `search-docs` before touching unfamiliar modules (Radix, Nest modules, AWS SDK, FastAPI plugins).
- Write a short MCP summary in each reflection: `MCP:` plus the tool name, response size goal, and token budget (architecture explanations 50% of budget, status checks 15%, guard confirmations 35%).
- Enforce the Agentic AI Foundation safety points (Dec 2025 release): log every `search-docs` invocation, avoid hallucinations by citing official docs, and escalate to a human when encountering missing documentation or high uncertainty.
