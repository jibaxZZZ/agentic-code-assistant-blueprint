# Hook: post-tool-observe

After command execution, you must:
- Run `git status --short`, `pnpm lint`, or `python -m black` as appropriate.
- Collect diffs and mention them as `DIFFS:` in your response.
- Record metrics (coverage percentages, lint totals) and feed them into the `METADATA:` block.
- If coverage drops or lint fails, flag it under `REFLECT:` with a severity label.
