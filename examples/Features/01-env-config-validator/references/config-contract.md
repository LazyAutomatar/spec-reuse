# Config Contract (`<AppName>`)

Implement a single `loadConfig()` / `ConfigValidator` module under `<TargetNamespace>` adhering to these invariants:

1. **Single Validation Boundary**: Parse and coerce env vars once at boot; export a frozen/read-only typed config object to the rest of `<AppName>`.
2. **Aggregated Diagnostics**: Collect *all* missing or invalid variable names into one error instead of failing on only the first missing key.
3. **Strict Secret Redaction**: Error messages may include the variable *name* (e.g., `<RequiredEnvVars>`) and expected format (e.g., `valid URL`, `port 1..65535`), but must **never** echo the raw secret value.
4. **Testability**: Accept an optional `envMap` parameter in `loadConfig(envMap)` so unit tests run without mutating process-global state.
