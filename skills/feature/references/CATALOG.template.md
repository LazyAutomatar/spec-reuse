# Feature Catalog & Agent Routing Table

Use this catalog whenever implementing a requested building block in a target application. Each entry specifies the canonical feature folder, trigger aliases, target stack, required parameters, and recommended pairings.

## Feature Routing Index

| ID | Folder | Trigger Aliases / User Intent | Target Stack | Required Target Parameters | Recommended Pairings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `01-example-feature` | `01-example-feature/` | "example", "starter feature" | Any | `AppName`, `TargetNamespace` | — |

## Standard Integration Rules

1. **Zero Copy-Paste Leftovers**: Replace all `<AppName>`, `<TargetNamespace>`, and placeholder URLs with the target app's real values.
2. **Preserve Target Architecture**: Inspect the target project's DI, entry point, and UI framework before editing.
3. **Verify Before Reporting**: Run the target project's build and tests after integration.
