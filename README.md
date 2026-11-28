<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-light.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/logo-dark.svg" />
  <img src="assets/logo.svg" alt="feature-catalog-plugin logo" width="80" />
</picture>

# feature-catalog-plugin

**Reusable Feature Catalog, Auto-Router & Blueprint Extractor Plugin for Google Antigravity**

[![Version](https://img.shields.io/github/v/tag/LazyAutomatar/feature-catalog-plugin?label=version&sort=semver&style=flat-square&color=38BDF8&labelColor=0F172A)](CHANGELOG.md)
[![GitHub Stars](https://img.shields.io/github/stars/LazyAutomatar/feature-catalog-plugin?style=flat-square&color=FACC15&labelColor=0F172A)](https://github.com/LazyAutomatar/feature-catalog-plugin/stargazers)
[![Runtime Dependencies: 0](https://img.shields.io/badge/runtime%20deps-0-38BDF8?style=flat-square&labelColor=0F172A)](#how-it-works)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-64748B?style=flat-square&labelColor=0F172A)](#quick-start)
[![MIT License](https://img.shields.io/badge/license-MIT-22C55E?style=flat-square&labelColor=0F172A)](LICENSE)
[![Sponsor](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=flat-square&logo=buy-me-a-coffee&logoColor=black&labelColor=0F172A)](https://buymeacoffee.com/yashn0303)

[Quick Start](#quick-start) · [How It Works](#how-it-works) · [The 2 Skills](#the-2-skills) · [Catalog Discovery](#catalog-discovery) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md)

</div>

<br />

**`feature-catalog-plugin`** is a zero-dependency, stack-agnostic plugin for **Google Antigravity** (CLI `agy`, Desktop 2.0, and IDE). It stops AI agents from reinventing features you already built across your repositories—and automatically suggests saving newly built reusable components into a clean, parameterized `Features/` catalog (`SPEC.md` + sanitized `references/` + `CATALOG.md`).

| Always-On Rule Cost | Runtime Dependencies | Catalog Discovery | Supported Stacks |
| :---: | :---: | :---: | :---: |
| **~150 tokens**<br><sub>Scoped progressive reads</sub> | **0**<br><sub>Pure Markdown skills + rule</sub> | **Auto-Detected**<br><sub>Repo, sibling, or env var</sub> | **Any Stack**<br><sub>.NET, React, Python, Go, Rust</sub> |

## Quick Start

**Requirements:** **Google Antigravity** (IDE, Desktop 2.0, or `agy` CLI). No Node.js, Python, or external binaries required.

### Direct Clone Install (Recommended)

Antigravity automatically discovers plugins placed in `~/.gemini/config/plugins/`:

**Windows (PowerShell):**
```powershell
git clone https://github.com/LazyAutomatar/feature-catalog-plugin.git "$env:USERPROFILE\.gemini\config\plugins\feature-catalog"
```

**macOS / Linux:**
```bash
git clone https://github.com/LazyAutomatar/feature-catalog-plugin.git ~/.gemini/config/plugins/feature-catalog
```

> [!TIP]
> **Activating in Desktop 2.0 / IDE:** Open **Customizations → Installed** in Antigravity, confirm `feature-catalog` is enabled, and start a **new session** so `rules/AGENTS.md` and both `/feature` and `/save-feature` skills load.

<details>
<summary>More installation options (per-repo team sharing, custom catalog path, or ask Antigravity)</summary>

#### Per-Repository Installation (Team Sharing)
Commit the plugin directly inside any repository's `.agents/plugins/` folder so every teammate shares the same workflow:
```bash
git clone https://github.com/LazyAutomatar/feature-catalog-plugin.git .agents/plugins/feature-catalog
```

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

#### Ask Antigravity Directly
Paste this prompt into Antigravity:
```text
Clone https://github.com/LazyAutomatar/feature-catalog-plugin.git to ~/.gemini/config/plugins/feature-catalog and confirm the feature-catalog plugin is enabled.
```

</details>

## How It Works

When building multiple applications, teams and solo developers hit two recurring problems:
1. **Reinventing & Token Waste:** Agents spend dozens of turns re-designing or searching old repos for UI shells, updaters, themes, auth vaults, and release scripts you already solved.
2. **Buried Reusable Code:** Production-tested components stay trapped inside one repository instead of becoming reusable blueprints.

`feature-catalog-plugin` closes both loops automatically:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg" />
    <img alt="feature-catalog-plugin 2-Way Reuse Loop" src="assets/architecture-light.svg" width="100%" />
  </picture>
</p>

### Plugin Components

| Component | Path | Role |
| :--- | :--- | :--- |
| **Plugin Manifest** | [`plugin.json`](plugin.json) | Standard Antigravity plugin manifest |
| **Auto-Routing & Advisor Rule** | [`rules/AGENTS.md`](rules/AGENTS.md) | Compact (`~150`-token) always-on rule: checks catalog first and suggests `/save-feature` after reusable work |
| **Implement Skill (`/feature`)** | [`skills/feature/SKILL.md`](skills/feature/SKILL.md) | Matches requests to `CATALOG.md`, reads only the target `SPEC.md` + `references/`, adapts namespaces, and verifies tests |
| **Extractor Skill (`/save-feature`)** | [`skills/save-feature/SKILL.md`](skills/save-feature/SKILL.md) | Extracts working code into `Features/<id>-<name>/`, strips secrets/branding, writes `SPEC.md`, and updates `CATALOG.md` |
| **Starter Templates** | [`skills/feature/references/`](skills/feature/references/) | Ready-to-use [`CATALOG.template.md`](skills/feature/references/CATALOG.template.md) and [`SPEC.template.md`](skills/feature/references/SPEC.template.md) |

## The 2 Skills

| Command / Trigger | When It Runs | What It Does |
| :--- | :--- | :--- |
| **`/feature`** *(or automatic)* | When a prompt matches a capability in your `CATALOG.md` | Reads only the matched `SPEC.md` + `references/`, infers target namespaces/DI/framework in one parallel batch, adapts code, and runs build + tests |
| **`/save-feature`** *(or suggested)* | After you build a new reusable component, service, or script | Assigns the next sequential ID, strips app-specific names/secrets into placeholders, authors `SPEC.md`, and registers the row in `CATALOG.md` |

## Catalog Discovery

The plugin resolves your feature catalog automatically in priority order—no manual path arguments needed:

| Priority | Location Checked | Best For |
| :---: | :--- | :--- |
| **1** | `$FEATURE_CATALOG_PATH` | Centralized catalog anywhere on disk |
| **2** | `./Features/CATALOG.md` or `./.agents/features/CATALOG.md` | Monorepos or per-project catalogs |
| **3** | `../Features/CATALOG.md` | Multi-repo workspace with a sibling `Features/` repo |

If no catalog exists yet, `/save-feature` automatically initializes `Features/CATALOG.md` from [`CATALOG.template.md`](skills/feature/references/CATALOG.template.md) on your first saved feature.

## Starter Templates

<details>
<summary>Preview: <code>CATALOG.md</code> routing table &amp; <code>SPEC.md</code> blueprint structure</summary>

**`Features/CATALOG.md`**
```markdown
| ID | Folder | Trigger Aliases / User Intent | Target Stack | Required Target Parameters | Recommended Pairings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `01-cred-vault` | `01-cred-vault/` | "cred vault", "encrypted store" | .NET / Avalonia | `AppName`, `TargetNamespace` | — |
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
- **Support / Sponsor:** If this plugin saves you time and tokens, you can support its maintenance on [Buy Me a Coffee](https://buymeacoffee.com/yashn0303).
- **License:** [MIT](LICENSE) © [Yash Nalawde](https://github.com/LazyAutomatar)
