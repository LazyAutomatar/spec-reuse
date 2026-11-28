# Example Feature Catalog & Agent Routing Table

Sample starter catalog demonstrating how `spec-reuse` organizes reusable, secret-sanitized blueprints. Test this catalog directly by pointing `FEATURE_CATALOG_PATH` to this directory, or copy it into `./Features/` in your project.

## Feature Routing Index

| ID | Folder | Trigger Aliases / User Intent | Target Stack | Required Target Parameters | Recommended Pairings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `01-env-config-validator` | `01-env-config-validator/` | "env validation", "config loader", "startup env check" | Any (TypeScript, Python, Go, .NET, Rust) | `AppName`, `TargetNamespace`, `RequiredEnvVars` | — |
| `02-release-preflight-check` | `02-release-preflight-check/` | "release preflight", "pre-release check", "release tag guard" | Any Git repo | `AppName`, `VersionSourceFile`, `ReleaseBranch` | — |

## Standard Integration Rules

1. **Zero Copy-Paste Leftovers**: Replace all `<AppName>`, `<TargetNamespace>`, and placeholder variables with the target app's real values.
2. **Preserve Target Architecture**: Inspect the target project's DI, entry point, and runtime stack before editing.
3. **Verify Before Reporting**: Run the target project's build and tests after integration.
