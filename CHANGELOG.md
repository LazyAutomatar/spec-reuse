# Changelog

All notable changes to `spec-reuse` are documented in this file.

## [1.1.0] — 2026-11-28

### Changed
- **Universal Cross-Agent Expansion & Rebrand (`agy-reuse` → `spec-reuse`)**:
  - Updated [`skills/feature/SKILL.md`](skills/feature/SKILL.md), [`skills/save-feature/SKILL.md`](skills/save-feature/SKILL.md), and [`rules/AGENTS.md`](rules/AGENTS.md) to remove harness-specific tool names and commands so workflows run identically across Google Antigravity, Claude Code, OpenAI Codex CLI, Cursor, Gemini CLI, and `npx skills`.
  - Upgraded [`plugin.json`](plugin.json) with `displayName`, `version`, `description`, `logo`, and `suggestedPrompts` for Antigravity Marketplace discovery.

### Added
- **Multi-Harness Manifests**: [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json), [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json), and [`gemini-extension.json`](gemini-extension.json).
- **Drop-In Rule Snippets**: [`templates/AGENTS.snippet.md`](templates/AGENTS.snippet.md) (Codex / `CLAUDE.md` / `AGENTS.md`) and [`templates/cursor-reuse.mdc`](templates/cursor-reuse.mdc) (Cursor).
- **Starter Blueprint Examples**: [`examples/Features/CATALOG.md`](examples/Features/CATALOG.md) featuring `01-env-config-validator` and `02-release-preflight-check`.

## [1.0.0] — 2026-11-28

### Added
- **Auto-Routing & Advisor Rule** ([`rules/AGENTS.md`](rules/AGENTS.md)): Checks local feature catalogs before building common cross-app capabilities and suggests `/save-feature` after reusable implementations.
- **`/feature` Skill** ([`skills/feature/SKILL.md`](skills/feature/SKILL.md)): Token-efficient feature porting workflow with automatic catalog discovery (`$FEATURE_CATALOG_PATH`, `./Features/CATALOG.md`, `./.agents/features/CATALOG.md`, `../Features/CATALOG.md`).
- **`/save-feature` Skill** ([`skills/save-feature/SKILL.md`](skills/save-feature/SKILL.md)): Extracts, sanitizes, and registers reusable components into `Features/<id>/SPEC.md`, `references/`, and `CATALOG.md`.
- **Starter Templates**: [`CATALOG.template.md`](skills/feature/references/CATALOG.template.md) and [`SPEC.template.md`](skills/feature/references/SPEC.template.md).
- **Documentation & Repository Hygiene**: `README.md` with light/dark SVG logo and architecture diagram, `LICENSE` (MIT), `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, and GitHub issue templates.
