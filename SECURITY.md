# Security Policy

## Scope & Design Guarantees

`spec-reuse` consists strictly of Markdown rules, skills, manifests, and starter templates—it executes **no** background binaries, network requests, or telemetry.

When using `save-feature` to extract reusable blueprints from a project into a shared or public `Features/` catalog:
- **No Secrets**: API keys, passwords, tokens, certificates, and internal hostnames must never be copied into `references/` or `SPEC.md`.
- **Placeholder Sanitization**: App-specific namespaces, user paths, and private repository URLs are replaced with generic placeholders (`<AppName>`, `<TargetNamespace>`, `<GitHubRepo>`).

## Reporting a Vulnerability

If you discover a security issue or a prompt/rule flaw that could leak sensitive files or secrets into a catalog:
1. **Do not** open a public GitHub issue with sensitive details.
2. Report it privately via [GitHub Security Advisories](https://github.com/LazyAutomatar/spec-reuse/security/advisories/new).
3. Include reproduction steps and the affected file path (`rules/AGENTS.md`, `templates/*`, or `skills/*/SKILL.md`).
