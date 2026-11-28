---
name: feature
description: Implement or port standardized, reusable building-block features from a local Features catalog (Features/CATALOG.md, ../Features/CATALOG.md, .agents/features/CATALOG.md, or FEATURE_CATALOG_PATH) into any target application. Trigger AUTOMATICALLY when a task matches an entry in the user's feature catalog, or when the user invokes the feature skill (/feature or $feature).
---

# `feature` — Implement a Reusable Feature

Use this workflow when the `feature` skill is invoked (e.g., `/feature` or `$feature`) or when a user request matches a reusable building block in their feature catalog.

## Step 1: Locate the Feature Catalog (Token-Efficient)

Resolve the catalog root in this order (stop at the first match):
1. Environment variable `FEATURE_CATALOG_PATH` (if set).
2. `./Features/CATALOG.md` or `./.agents/features/CATALOG.md` (inside the current workspace).
3. `../Features/CATALOG.md` (sibling `Features/` repository in a multi-repo workspace).

- If **no catalog exists yet**, tell the user and offer to initialize one using [CATALOG.template.md](./references/CATALOG.template.md) (or proceed with a standard implementation and extract it afterward with `save-feature`).
- Read `CATALOG.md` first to map the request to one or more Feature IDs and check recommended pairings.
- Read **only** the matched `<id>/SPEC.md` and its `references/` files (use outline or ranged file reads for large files). Never scan unrelated feature folders.

## Step 2: Inspect the Target Application (Minimal Parallel Reads)

Inspect only what is needed in the target repository in a single parallel batch (targeted code search + ranged file reads) to infer:
- Project/package namespaces, language, and UI framework
- App display name, repo URL (`git remote -v`), and current version
- Exact integration points (DI/entry point, main shell/window, target views/services, CI/release files, test project)

> Ask the user concisely only if critical parameters cannot be inferred.

## Step 3: Implement & Adapt

1. **Adapt Namespaces & Identifiers**: Replace all template/placeholder names (`<TargetNamespace>`, `<AppName>`, etc.) with the target app's real values. Never leave source-app branding or hardcoded secrets behind.
2. **Wire All Layers**: Domain/core services, UI/views/styles, lifecycle cleanup hooks, and packaging/CI hooks if applicable.
3. **Add Tests**: Cover the verification checklist defined in `<id>/SPEC.md`.

## Step 4: Verify Before Reporting

1. Run the project's build and test suite after the final edit.
2. Report exact file paths changed, parameterized values used, and observed build/test results.
