# Python

## Runtime and project setup

- All Python work uses `uv`. See `.claude/tooling.md` for `uv` commands.
- Project metadata and dependencies live in `pyproject.toml`. Do not create `requirements.txt` for new projects.
- Pin the Python version in `.python-version` at the project root.

## Style

- Follow PEP 8. `ruff` enforces this automatically — do not add manual style comments.
- Use f-strings for string interpolation. Avoid `%` formatting and `.format()`.
- Use `pathlib.Path` over `os.path` for file system operations.
- Prefer `dataclasses` or `attrs` for data-holding classes over plain dicts or namedtuples.

## Types

- Type hints are required on all function signatures (parameters and return type).
- Use `from __future__ import annotations` at the top of files to enable deferred evaluation.
- Use `X | None` over `Optional[X]` (Python 3.10+).
- Use `TypeAlias` for complex type definitions rather than inline comments.

## Async

- Use `asyncio` with `async`/`await`. Avoid mixing sync and async code in the same call path.
- For concurrent I/O, use `asyncio.gather` or `asyncio.TaskGroup` (3.11+). Do not `await` in a loop sequentially when parallel execution is possible.

## Error handling

- Raise specific exception types, not bare `Exception` or `BaseException`.
- Use `contextlib.suppress` only for truly ignorable errors, not to hide bugs.
- Always use context managers (`with`) for resources — files, network connections, locks.

## Imports

- Standard library first, then third-party, then local — separated by blank lines (ruff/isort enforces this).
- Use absolute imports. Relative imports only inside a package where the module hierarchy makes it clearer.

## Testing

- Test framework: `pytest`.
- Test files: `test_<name>.py` in a `tests/` directory at the project root.
- Use `pytest` fixtures over `setUp`/`tearDown`. Avoid `unittest.TestCase` for new tests.
- Test behaviour, not implementation. One `assert` per logical check; avoid multi-assertion tests that hide which case failed.
