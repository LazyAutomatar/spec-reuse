# Contributing to `feature-catalog-plugin`

Thank you for helping improve `feature-catalog-plugin`!

## How to Contribute

1. **Fork & Branch**: Fork `LazyAutomatar/feature-catalog-plugin` and create a feature branch (`feat/<name>` or `fix/<name>`).
2. **Keep It Stack-Agnostic**: Rules and skills in this plugin must work across any language or framework (`.NET`, `TypeScript`, `Python`, `Go`, `Rust`, etc.) without hardcoded local paths or personal repository assumptions.
3. **Keep `rules/AGENTS.md` Lean**: `rules/AGENTS.md` is loaded into every session. Keep additions concise to minimize fixed per-session token overhead.
4. **Test Locally**:
   - Copy or symlink the plugin into `~/.gemini/config/plugins/feature-catalog`.
   - Start a fresh Antigravity session and verify both `/feature` and `/save-feature` behave as documented.
5. **Open a Pull Request**: Describe the change, why it helps, and how you verified it.

## Reporting Issues

- Include your Antigravity version / client (IDE, Desktop 2.0, or `agy` CLI), OS, and reproduction steps.
- Never include API keys, tokens, or proprietary source code in issue reports.
