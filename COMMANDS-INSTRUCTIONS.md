# Commands and Instruction Templates (entrypoint)

This file is the summary; the canonical templates live in `commands/`. When you receive a request, do not invent new command structures—pick the file that matches best and follow its GUIDES.

## Command selection hints
- Use `commands/01-plan.md` for high-level planning, PI, and MVP summaries.
- Use `commands/02-build-test.md` whenever CI/CD, lint, or coverage is requested.
- Use `commands/03-deploy-release.md` for Docker build/push, AWS/VPS deploy, GitHub Actions release flows.
- Use `commands/04-explain.md` to describe architecture, components, or diff reasoning.
- Use `commands/05-security-audit.md` to run audits, dependency checks, or environment rotations.

## Instruction pattern for each command file
1. Always start with `PLAN:` and list steps with environment tags.
2. Reference the required toolchain (Node.js, Python, Docker, GitHub Actions, AWS CLI, SCP to VPS)
3. Include `METADATA:` block after execution with job, exit code, and relevant metrics.
4. End with `REFLECT:` mentioning what succeeded, what needs human verification, and whether logs/observability callouts exist.
