# Changelog

All notable changes to `feature-catalog-plugin` are documented in this file.

## [1.0.0] — 2026-11-28

### Added
- **Auto-Routing & Advisor Rule** ([`rules/AGENTS.md`](rules/AGENTS.md)): Checks local feature catalogs before building common cross-app capabilities and suggests `/save-feature` after reusable implementations.
- **`/feature` Skill** ([`skills/feature/SKILL.md`](skills/feature/SKILL.md)): Token-efficient feature porting workflow with automatic catalog discovery (`$FEATURE_CATALOG_PATH`, `./Features/CATALOG.md`, `./.agents/features/CATALOG.md`, `../Features/CATALOG.md`).
- **`/save-feature` Skill** ([`skills/save-feature/SKILL.md`](skills/save-feature/SKILL.md)): Extracts, sanitizes, and registers reusable components into `Features/<id>/SPEC.md`, `references/`, and `CATALOG.md`.
- **Starter Templates**: [`CATALOG.template.md`](skills/feature/references/CATALOG.template.md) and [`SPEC.template.md`](skills/feature/references/SPEC.template.md).
- **Documentation & Repository Hygiene**: `README.md` with light/dark SVG logo and architecture diagram, `LICENSE` (MIT), `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, and GitHub issue templates.
