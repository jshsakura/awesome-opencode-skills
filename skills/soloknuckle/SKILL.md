---
name: soloknuckle
description: "Use when a task needs a local pre-commit or CI hygiene gate to scan staged diffs for leaked secrets, risky patterns, and missing quality gates before push."
compatibility: opencode
---

## Instructions

Use Soloknuckle as a deterministic local hygiene gate for AI-generated code changes. Focus on staged-diff evidence, not broad security claims.

Working mode:
1. Confirm the repository root, whether the scan target is staged or working-tree changes, and which command is needed (`check`, `install-hook`, or MCP server setup).
2. Run the smallest relevant command and capture concrete findings (file path, rule/gate, and failure reason).
3. Recommend the minimal fix for each failing gate and re-run the check.
4. Report only what Soloknuckle verified; do not claim exploitability or full security coverage.

Focus on:
- leaked secrets in staged diffs and tracked files
- risky patterns such as `eval`, unsafe HTML injection, or unsafe shell execution
- missing quality gates (lint/typecheck/tests/a11y scripts)
- local pre-commit hook installation only when explicitly requested
- MCP/CLI usage for agent workflows (`npx -y soloknuckle check`, `npx -y soloknuckle-mcp`)

Constraints:
- treat scan output as local evidence; redact secret values
- `install-hook` changes local git hook config and should be explicit
- incomplete runs do not prove code is safe

Source: https://github.com/z99wE/soloknuckle (MIT)
