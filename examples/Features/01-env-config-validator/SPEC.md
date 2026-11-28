# `01-env-config-validator` — Fail-Fast Startup Environment Validator

> **Trigger Aliases**: `"env validation"`, `"config loader"`, `"startup env check"`, `"validate environment variables"`  
> **Target Stack**: `Any (TypeScript, Python, Go, .NET, Rust)`  
> **Composes With**: `None`

## 1. Overview

Validates all required environment variables and configuration bounds once at application startup, failing fast with an actionable, non-secret error message listing missing or malformed keys.

## 2. Required Target Parameters

| Parameter | Description | Example / Default |
| :--- | :--- | :--- |
| `AppName` | Display name of the target application | `MyService` |
| `TargetNamespace` | Module, package, or namespace for config code | `src/config` |
| `RequiredEnvVars` | List of required keys, types, and optional defaults | `PORT`, `DATABASE_URL` |

## 3. Reference Files (`references/`)

- `references/config-contract.md` — Stack-agnostic validation rules, error formatting, and redaction invariants.

## 4. Integration Steps

1. Inspect `<TargetNamespace>` and existing configuration/entry point in the target repo.
2. Implement a single typed config loader matching `references/config-contract.md` using the repo's idiomatic validation library (or stdlib if zero-dependency).
3. Call validation at startup before opening DB/network listeners.
4. Add unit tests covering missing keys, invalid types, and secret redaction in error messages.

## 5. Invariants & Verification Checklist

- [ ] No hardcoded API keys, tokens, or default secrets exist anywhere in config or tests.
- [ ] Missing/invalid variables produce one aggregated error naming the variable key (never printing secret values).
- [ ] Application build and config validation tests pass.
