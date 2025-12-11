# Command: security-audit

Use for secrets, dependency updates, and security tooling. Follow this pattern:
- `PLAN:` mention the audit scope (dependencies, secrets, runtime config) and tools (npm audit, pnpm audit, safety, bandit, trivy, gh secret scan).
- `EXECUTE:` include the commands run (`pnpm audit --json`, `python -m pip check`, `trivy fs ./`, `gh secret list`, or `safety check`).
- `METADATA:` note `job`, `findings`, `severity`, `affected_files`, `expiration` (if secrets are expiring soon), and `metrics` (e.g., number of CVEs, secret counts).
- `ROTATE PLAN:` describe how to rotate credentials using placeholders (`PRD_AWS_SECRET_ACCESS_KEY`).
- `REFLECT:` mention human validation steps, such as verifying the new secret injection in GitHub Actions or running coverage to ensure no regressions.
