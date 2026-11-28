# Contributing to `spec-reuse`

Thank you for helping improve `spec-reuse`!

## How to Contribute

1. **Fork & Branch**: Fork `LazyAutomatar/spec-reuse` and create a feature branch (`feat/<name>` or `fix/<name>`).
2. **Keep It Tool- & Stack-Agnostic**:
   - Rules and skills must work across any language/framework (`.NET`, `TypeScript`, `Python`, `Go`, `Rust`, etc.) and any coding agent (**Antigravity, Claude Code, Codex CLI, Cursor, Gemini CLI**).
   - Never hardcode agent-specific tool names, local paths, or personal repository assumptions inside `skills/*/SKILL.md` or `rules/AGENTS.md`.
3. **Keep `rules/AGENTS.md` & Templates Lean**: `rules/AGENTS.md` and `templates/` snippets load unconditionally into agent sessions. Keep additions concise to minimize fixed per-session token overhead.
4. **Test Locally**:
   - **Universal (`npx skills`)**: `npx skills add .` in a test workspace, or validate **Antigravity** (`agy plugin validate --strict .`), **Claude Code** (`claude --plugin-dir .`), or **Gemini CLI**.
   - Start a fresh session and verify both `feature` and `save-feature` behave as documented.
5. **Open a Pull Request**: Describe the change, why it helps, and which agent harness(es) you verified it on.

## Reporting Issues

- Include your Agent / Harness (Antigravity, Claude Code, Codex CLI, Cursor, Gemini CLI, etc.), OS, and reproduction steps.
- Never include API keys, tokens, or proprietary source code in issue reports.
