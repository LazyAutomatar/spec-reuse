---
name: save-feature
description: Extract a newly built reusable feature, UI component, service, or automation script from the current workspace into a standardized Features/ catalog entry (SPEC.md + sanitized references/ + CATALOG.md). Use when the user invokes the save-feature skill (/save-feature or $save-feature) or agrees to save a reusable implementation.
---

# `save-feature` — Save a Reusable Feature to the Catalog

Use this workflow to package a working, tested implementation from the current repository into a reusable catalog building block.

## Step 1: Locate or Initialize the Catalog

Resolve the catalog root (`$FEATURE_CATALOG_PATH`, `./Features/`, `./.agents/features/`, or `../Features/`):
- If no `CATALOG.md` exists yet, create `Features/CATALOG.md` using [CATALOG.template.md](../feature/references/CATALOG.template.md).
- Check existing entries in `CATALOG.md` to determine the next sequential ID (e.g., `01-<slug>`, `02-<slug>`).

## Step 2: Extract & Sanitize Reference Blueprints

Copy the core implementation files into `Features/<id>/references/`:
1. **Strip App-Specific Coupling**: Replace project-specific namespaces, app names, repo URLs, and paths with clear placeholders (e.g., `<TargetNamespace>`, `<AppName>`, `<GitHubRepo>`).
2. **Remove Secrets & Personal Data**: Never copy API keys, tokens, passwords, internal hostnames, or user-specific local paths.
3. **Keep It Minimal**: Include only the reusable building-block files (or concise snippet `.md` files for wiring hooks), not unrelated business logic.

## Step 3: Author `SPEC.md`

Create `Features/<id>/SPEC.md` following [SPEC.template.md](../feature/references/SPEC.template.md), documenting:
- Purpose & trigger aliases (keywords that should auto-match this feature later)
- Required target parameters (`AppName`, namespaces, storage paths, etc.)
- Architecture & file-by-file wiring instructions
- Security/invariants & verification test checklist

## Step 4: Update `CATALOG.md`

Add a new row to the routing table in `CATALOG.md` with the ID, folder, trigger aliases, target stack, required parameters, and recommended pairings.

## Step 5: Report

Share clear links or paths to the new `SPEC.md`, `references/`, and updated `CATALOG.md`.
