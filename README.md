<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-light.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/logo-dark.svg" />
  <img src="assets/logo.svg" alt="spec-reuse logo" width="80" />
</picture>

# spec-reuse

**Universal Cross-Repo Feature Catalog, Auto-Router & Blueprint Extractor for AI Coding Agents**

[![Version](https://img.shields.io/github/v/tag/LazyAutomatar/spec-reuse?label=version&sort=semver&style=flat-square&color=38BDF8&labelColor=0F172A)](CHANGELOG.md)
[![GitHub Stars](https://img.shields.io/github/stars/LazyAutomatar/spec-reuse?style=flat-square&color=FACC15&labelColor=0F172A)](https://github.com/LazyAutomatar/spec-reuse/stargazers)
[![Runtime Dependencies: 0](https://img.shields.io/badge/runtime%20deps-0-38BDF8?style=flat-square&labelColor=0F172A)](#how-it-works)
[![Supported Agents](https://img.shields.io/badge/agents-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex%20%7C%20Cursor%20%7C%20Gemini%20CLI-818CF8?style=flat-square&labelColor=0F172A)](#quick-start)
[![MIT License](https://img.shields.io/badge/license-MIT-22C55E?style=flat-square&labelColor=0F172A)](LICENSE)
[![Sponsor](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=flat-square&logo=buy-me-a-coffee&logoColor=black&labelColor=0F172A)](https://buymeacoffee.com/yashn0303)

[Quick Start](#quick-start) · [How It Works](#how-it-works) · [The 2 Skills](#the-2-skills) · [Catalog Discovery](#catalog-discovery) · [Examples](examples/Features/CATALOG.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md)

</div>

<br />

Other DRY rules only stop agents from duplicating helpers inside one repository. **`spec-reuse`** gives your AI coding agents **cross-repo institutional memory**: it stops **Google Antigravity, Claude Code, OpenAI Codex CLI, Cursor, Gemini CLI, and Copilot** from reinventing features you already built—and turns working code into clean, secret-sanitized `Features/` blueprints (`SPEC.md` + `references/` + `CATALOG.md`).

| Always-On Rule Cost | Runtime Dependencies | Supported Agents | Supported Stacks |
| :---: | :---: | :---: | :---: |
| **~150 tokens**<br><sub>Scoped progressive reads</sub> | **0**<br><sub>Pure Markdown skills + manifests</sub> | **Universal**<br><sub>Antigravity, Claude Code, Codex, Cursor, Gemini CLI</sub> | **Any Stack**<br><sub>.NET, React, Python, Go, Rust</sub> |

## Quick Start

No Node.js, Python, or external binaries are required by the plugin itself—everything is pure Markdown (`SKILL.md` + `AGENTS.md`) paired with native manifests for each harness.

### Option 1: Universal CLI (`npx skills` — All Agents)

Works with **Antigravity, Claude Code, Codex CLI, Cursor, Gemini CLI, GitHub Copilot**, and other `SKILL.md`-compatible agents:

```bash
npx skills add LazyAutomatar/spec-reuse
```

> [!TIP]
> **Enable Auto-Routing Outside Antigravity/Gemini CLI:** Copy [`templates/AGENTS.snippet.md`](templates/AGENTS.snippet.md) into your repo's `AGENTS.md` or `CLAUDE.md` (or copy [`templates/cursor-reuse.mdc`](templates/cursor-reuse.mdc) to `.cursor/rules/spec-reuse.mdc`) so your agent checks `Features/CATALOG.md` automatically before coding.

### Option 2: Native Harness Installs

<details open>
<summary><strong>Google Antigravity (IDE, Desktop 2.0, `agy` CLI)</strong></summary>

Install via CLI:
```bash
agy plugin install https://github.com/LazyAutomatar/spec-reuse
```

Or clone directly into Antigravity's plugin folder:
```powershell
# Windows (PowerShell)
git clone https://github.com/LazyAutomatar/spec-reuse.git "$env:USERPROFILE\.gemini\config\plugins\spec-reuse"
```
```bash
# macOS / Linux
git clone https://github.com/LazyAutomatar/spec-reuse.git ~/.gemini/config/plugins/spec-reuse
```
> Open **Customizations → Installed** in Antigravity, confirm `spec-reuse` is enabled, and start a new session.

</details>

<details>
<summary><strong>Claude Code (Plugin Marketplace)</strong></summary>

Inside Claude Code, add the marketplace and install:
```text
/plugin marketplace add LazyAutomatar/spec-reuse
/plugin install spec-reuse@spec-reuse-marketplace
```
Or pass locally with `claude --plugin-dir ./spec-reuse`.

</details>

<details>
<summary><strong>OpenAI Codex CLI</strong></summary>

Install both skills via `npx skills add`:
```bash
npx skills add LazyAutomatar/spec-reuse -a codex
```
Then append [`templates/AGENTS.snippet.md`](templates/AGENTS.snippet.md) to your repository or global `AGENTS.md` so Codex checks your catalog before implementing common capabilities.

</details>

<details>
<summary><strong>Cursor</strong></summary>

Install the skills and copy the always-apply `.mdc` rule into your project:
```bash
npx skills add LazyAutomatar/spec-reuse -a cursor
```
Copy [`templates/cursor-reuse.mdc`](templates/cursor-reuse.mdc) to `.cursor/rules/spec-reuse.mdc`.

</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

```bash
gemini extensions install https://github.com/LazyAutomatar/spec-reuse
```
Gemini CLI automatically discovers `skills/` and loads `rules/AGENTS.md` via [`gemini-extension.json`](gemini-extension.json).

</details>

<details>
<summary><strong>Per-Repo Team Sharing &amp; Custom Catalog Path</strong></summary>

#### Per-Repository Team Sharing
Commit the plugin inside `.agents/plugins/spec-reuse` (Antigravity) or install skills into `.agents/skills/` (`npx skills add LazyAutomatar/spec-reuse`) so every teammate shares the same reuse workflow.

#### Custom Shared Catalog Path (Optional)
If your `Features/` catalog lives outside the current repo or parent directory, set `FEATURE_CATALOG_PATH`:
```powershell
# Windows (PowerShell)
[Environment]::SetEnvironmentVariable("FEATURE_CATALOG_PATH", "D:\Code\Features", "User")
```
```bash
# macOS / Linux
export FEATURE_CATALOG_PATH="$HOME/Code/Features"
```

</details>

## How It Works

When building multiple applications, teams and solo developers hit two recurring problems:
1. **Reinventing & Token Waste:** Agents spend dozens of turns re-designing or searching old repos for UI shells, updaters, themes, auth vaults, env validators, and release scripts you already solved.
2. **Buried Reusable Code:** Production-tested components stay trapped inside one repository instead of becoming reusable blueprints.

`spec-reuse` closes both loops automatically with **progressive disclosure** (`CATALOG.md` → matched `SPEC.md` → `references/`):

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg" />
    <img alt="spec-reuse 2-Way Reuse Loop" src="assets/architecture-light.svg" width="100%" />
  </picture>
</p>

### Repository Components

| Component | Path | Role |
| :--- | :--- | :--- |
| **Antigravity Manifest** | [`plugin.json`](plugin.json) | Native Google Antigravity plugin manifest |
| **Claude Code Manifests** | [`.claude-plugin/`](.claude-plugin/plugin.json) | Native Claude Code plugin &amp; marketplace manifests |
| **Gemini CLI Manifest** | [`gemini-extension.json`](gemini-extension.json) | Native Gemini CLI extension pointing to `rules/AGENTS.md` |
| **Auto-Routing & Advisor Rule** | [`rules/AGENTS.md`](rules/AGENTS.md) | Compact (`~150`-token) rule: checks catalog first and suggests `save-feature` |
| **Cross-Agent Rule Templates** | [`templates/`](templates/AGENTS.snippet.md) | Drop-in snippets for `AGENTS.md`, `CLAUDE.md`, and Cursor `.cursor/rules/` |
| **Implement Skill (`feature`)** | [`skills/feature/SKILL.md`](skills/feature/SKILL.md) | Matches requests to `CATALOG.md`, reads only target `SPEC.md` + `references/`, adapts namespaces, and verifies tests |
| **Extractor Skill (`save-feature`)** | [`skills/save-feature/SKILL.md`](skills/save-feature/SKILL.md) | Extracts working code into `Features/<id>-<name>/`, strips secrets/branding, writes `SPEC.md`, and updates `CATALOG.md` |
| **Starter Templates &amp; Examples** | [`examples/Features/`](examples/Features/CATALOG.md) | Ready-to-test sample blueprints (`01-env-config-validator`, `02-release-preflight-check`) and blank templates |

## The 2 Skills

| Skill / Command | When It Runs | What It Does |
| :--- | :--- | :--- |
| **`feature`** (`/feature`, `$feature`, or automatic) | When a prompt matches a capability in your `CATALOG.md` | Reads only the matched `SPEC.md` + `references/`, infers target namespaces/DI/framework in one parallel batch, adapts code, and runs build + tests |
| **`save-feature`** (`/save-feature`, `$save-feature`, or suggested) | After you build a new reusable component, service, or script | Assigns the next sequential ID, strips app-specific names/secrets into placeholders, authors `SPEC.md`, and registers the row in `CATALOG.md` |

## Catalog Discovery

The `feature` skill resolves your catalog automatically in priority order—no manual path arguments needed:

| Priority | Location Checked | Best For |
| :---: | :--- | :--- |
| **1** | `$FEATURE_CATALOG_PATH` | Centralized catalog anywhere on disk |
| **2** | `./Features/CATALOG.md` or `./.agents/features/CATALOG.md` | Monorepos or per-project catalogs |
| **3** | `../Features/CATALOG.md` | Multi-repo workspace with a sibling `Features/` repo |

> [!TIP]
> **Test in 30 Seconds:** Point `FEATURE_CATALOG_PATH` to `./examples/Features` (or copy [`examples/Features/`](examples/Features/CATALOG.md) to `./Features/` in a scratch repo) and ask your agent: *"Add startup env config validation using `/feature`."*

## Starter Templates

<details>
<summary>Preview: <code>CATALOG.md</code> routing table &amp; <code>SPEC.md</code> blueprint structure</summary>

**`Features/CATALOG.md`**
```markdown
| ID | Folder | Trigger Aliases / User Intent | Target Stack | Required Target Parameters | Recommended Pairings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `01-env-config-validator` | `01-env-config-validator/` | "env validation", "config loader" | Any | `AppName`, `TargetNamespace`, `RequiredEnvVars` | — |
```

**`Features/<id>/SPEC.md`**
- **Trigger Aliases & Target Stack** — keywords that auto-route future requests to this blueprint
- **Required Target Parameters** — placeholders (`<AppName>`, `<TargetNamespace>`, etc.) to swap on integration
- **Reference Files (`references/`)** — sanitized, copy-ready source files and wiring snippets
- **Invariants & Verification Checklist** — build, test, and security checks required before reporting done

</details>

## Contributing, Security & License

- **Contributing:** See [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md).
- **Security:** See [SECURITY.md](SECURITY.md) for secret-sanitization guarantees and vulnerability reporting.
- **Changelog:** See [CHANGELOG.md](CHANGELOG.md) for release history.
- **Support / Sponsor:** If this saves you time and tokens across your projects, you can support maintenance on [Buy Me a Coffee](https://buymeacoffee.com/yashn0303).
- **License:** [MIT](LICENSE) © [Yash Nalawde](https://github.com/LazyAutomatar)
