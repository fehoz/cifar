# cifar design notes

These design notes explain why cifar keeps its key lint report sorted, small and free of runtime dependencies.

Scope: key lint for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles, so the parser treats that case explicitly.
