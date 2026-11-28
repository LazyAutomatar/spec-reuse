# `<id>` — `<Feature Title>`

> **Trigger Aliases**: `"<keyword 1>"`, `"<keyword 2>"`, `"<keyword 3>"`  
> **Target Stack**: `<e.g., .NET 8 / Avalonia, TypeScript / React, Python>`  
> **Composes With**: `<other feature IDs or "None">`

## 1. Overview

Concise description of what this building block does and what problem it solves.

## 2. Required Target Parameters

| Parameter | Description | Example / Default |
| :--- | :--- | :--- |
| `AppName` | Display name of the target application | `MyApp` |
| `TargetNamespace` | Root namespace / package name | `MyApp.Core` |

## 3. Reference Files (`references/`)

- `references/<File1>` — `<role>`
- `references/<File2>` — `<role>`

## 4. Integration Steps

1. Copy/adapt the core service/model files into the target app.
2. Wire into DI / app startup / UI shell.
3. Add or update configuration/packaging hooks if needed.

## 5. Invariants & Verification Checklist

- [ ] No hardcoded source-app names, paths, or secrets remain.
- [ ] Build succeeds with 0 errors.
- [ ] Unit/integration tests covering this feature pass.
