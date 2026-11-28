# Feature Catalog Plugin for Antigravity

Stop letting AI agents reinvent the same features across your repositories—and stop losing reusable code inside one-off projects.

This plugin gives Antigravity two capabilities across all your workspaces:
1. **Reuse First (`/feature` + auto-routing rule)**: Automatically checks your local `Features/` catalog before building common cross-app features (auth/vaults, updaters, themes, release scripts, UI components, etc.), saving tokens and keeping implementations consistent.
2. **Capture Reusable Work (`/save-feature` + proactive advisor rule)**: Prompts you when a newly built component looks reusable and packages it into a sanitized `SPEC.md` + `references/` blueprint in your catalog.

## What's Included

```text
feature-catalog-plugin/
├── plugin.json
├── README.md
├── rules/
│   └── AGENTS.md                         # Auto-routing + reuse suggestion rule
└── skills/
    ├── feature/
    │   ├── SKILL.md                      # /feature — implement from catalog
    │   └── references/
    │       ├── CATALOG.template.md       # Starter catalog index
    │       └── SPEC.template.md          # Starter feature spec
    └── save-feature/
        └── SKILL.md                      # /save-feature — extract & sanitize into catalog
```

## Installation

### Option 1: Install Globally (All Projects)
Copy this folder to `~/.gemini/config/plugins/feature-catalog/`:

**Windows (PowerShell):**
```powershell
$dst = Join-Path $env:USERPROFILE ".gemini\config\plugins\feature-catalog"
Copy-Item -Recurse -Force ".\feature-catalog-plugin" $dst
```

**macOS / Linux:**
```bash
cp -r ./feature-catalog-plugin ~/.gemini/config/plugins/feature-catalog
```

### Option 2: Install Per-Project (Team-Shared)
Copy this folder into your repository's `.agents/plugins/feature-catalog/` directory and commit it to Git.

## Catalog Discovery

The plugin automatically looks for your feature catalog in this order:
1. `$FEATURE_CATALOG_PATH` environment variable (if set)
2. `./Features/CATALOG.md` or `./.agents/features/CATALOG.md` in the current repo
3. `../Features/CATALOG.md` (sibling `Features/` repo in a multi-repo folder)

If you don't have a catalog yet, run `/save-feature` after building any reusable component and the agent will initialize `Features/CATALOG.md` for you.
