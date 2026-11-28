# Linting and formatting

## JS / TS

- **Linter**: ESLint. Run the `lint` target before committing. Fix all errors; do not leave warnings.
- Do not add `// eslint-disable` without a comment explaining the exception.
- **Formatter**: Prettier (or the project's configured formatter). Run `format` / `format:check`.
- In Nx monorepos: `pnpm nx run <project>:lint` and `pnpm nx run <project>:format:check`.

## .NET

- Treat Roslyn analyzer warnings as errors. Do not use `#pragma warning disable` without a comment.
- Formatter: `dotnet format`.

## Python

- **Linter + formatter**: `ruff` (covers both). Run via uv:

```bash
uv run ruff check .
uv run ruff format .
```

- Type hints required for all function signatures.
