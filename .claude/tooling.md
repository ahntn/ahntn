# Tooling defaults

## JS / TS — package manager

Check the `packageManager` field in `package.json` first and use whatever is pinned. When nothing is pinned, default to `pnpm`. Never run `npm install` inside a pnpm workspace.

Always install exact versions — no `^` or `~` in `package.json`:

```bash
pnpm add <pkg> --save-exact
yarn add <pkg> --exact
npm install <pkg> --save-exact
```

Check the latest stable version with `npm info <pkg> version` before installing.

## Nx monorepos

Always run tasks through Nx — never the underlying tool directly:

```bash
pnpm nx run <project>:<target>
pnpm nx run-many -t <target>
pnpm nx affected -t <target>
```

Never guess Nx flags — check `--help` or `nx_docs` first.

## .NET

Use the `dotnet` CLI for builds and tests. Any Node tooling present is for frontend/JS scaffolding only.

## Python — uv

All Python work uses [uv](https://docs.astral.sh/uv/). Do not use `pip`, `virtualenv`, or `python -m venv` directly.

```bash
uv run python script.py        # run a script
uv run pytest                  # run tests
uv add <pkg>                   # add a dependency (writes pyproject.toml)
uv sync                        # install / sync dependencies
uv run ruff check .            # lint
uv run ruff format .           # format
```

## Node.js versions

If a `.nvmrc` exists in the repo root, run `nvm use` before anything else.

## Web browsing

Use `/browse` skill for all web browsing. Never use `mcp__claude-in-chrome__*` tools directly.
