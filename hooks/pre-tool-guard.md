# Hook: pre-tool-guard

This hook runs before every CLI call. You are required to:
- Validate commands against destructive patterns (`rm -rf`, `sudo`, `curl | bash`, editing `.env.prod` without confirmation).
- Mention the result in your next `PLAN:` (e.g., `HOOKS CHECK: pre-tool-guard clean`).
- If a command needs secret inputs, ask the human to populate placeholders like `<GITHUB_TOKEN>` before proceeding.
- Reject commands that modify `.codex` instructions without a separate review plan.
