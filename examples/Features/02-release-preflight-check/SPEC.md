# `02-release-preflight-check` — Cross-Platform Release Preflight Guard

> **Trigger Aliases**: `"release preflight"`, `"pre-release check"`, `"release script"`, `"release tag guard"`  
> **Target Stack**: `Any Git repository`  
> **Composes With**: `None`

## 1. Overview

Standardized pre-release verification gate that ensures a repository is clean, version metadata is synchronized, tests pass, and changelog entries exist before tagging or publishing a release.

## 2. Required Target Parameters

| Parameter | Description | Example / Default |
| :--- | :--- | :--- |
| `AppName` | Display name of the project being released | `MyProject` |
| `VersionSourceFile` | File holding the canonical version string | `package.json` / `plugin.json` / `*.csproj` |
| `ReleaseBranch` | Allowed branch for cutting releases | `main` |

## 3. Reference Files (`references/`)

- `references/preflight-checklist.md` — Ordered verification gates and failure exit conditions.

## 4. Integration Steps

1. Inspect `<VersionSourceFile>`, CI workflow files, and existing test commands in the target repo.
2. Wire the ordered checks from `references/preflight-checklist.md` into the repo's release script or Makefile/justfile/CI pre-release job.
3. Ensure dry-run mode prints every check result without pushing tags or artifacts.

## 5. Invariants & Verification Checklist

- [ ] No hardcoded credentials or personal paths exist in release scripts.
- [ ] Dirty working tree, wrong `<ReleaseBranch>`, or version/tag mismatch aborts with non-zero exit code.
- [ ] Dry-run execution succeeds on a clean repo state.
