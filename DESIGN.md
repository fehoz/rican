# rican design notes

These design notes explain why rican keeps its url fix report sorted, small and free of runtime dependencies.

Goals: url fix for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Variable expansion like ${VAR} is loader-specific, so the parser treats that case explicitly.
