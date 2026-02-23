# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
uv sync

# Lint
uv run ruff check .

# Auto-fix lint issues
uv run ruff check --fix .

# Format code
uv run ruff format .

# Run tests
uv run pytest tests/
```

## Project Structure

```
src/<package>/       # All application code lives here
tests/               # Mirrors src structure
pyproject.toml       # Project metadata and dependencies
```

- `src/` layout — the Python packaging standard, prevents accidental imports from the working directory
- Rename `src/myapp/` to match your project name — not generic names like `app` or `main`
- `src/` layout requires a `[build-system]` in `pyproject.toml` (we use `uv_build`) so the package gets installed in editable mode during `uv sync` — without it, imports from `src/` will fail

## Principles

- **Always follow conventional best practices** — for Python, FastAPI, and every library we use. Research the current recommended approach before proposing anything. Never suggest a non-standard pattern without explicitly calling it out and justifying why.
- **No shortcuts or "good enough" defaults** — if there's an established convention, use it. Don't invent project structure, naming, or patterns when a well-known standard exists.
- **Fix problems properly, don't suppress them** — when a linter, type checker, or test flags an issue, fix the underlying code. Don't silence warnings with ignores, suppressions, or config overrides unless the rule is genuinely inapplicable (e.g., `assert` in test files). If a rule catches a real problem, write better code.
- **Dependencies** — use `uv add <package>` to add dependencies. uv resolves the latest version and pins it automatically. Never manually edit `pyproject.toml` for dependencies.
- **Testing** — use `pytest` with FastAPI's `TestClient` (from `starlette.testclient`) and `httpx` for async tests. Test the API through HTTP, not by calling functions directly.

## Code Style

- Ruff with `select = ["ALL"]` — nearly every rule enabled
- Ignored rule categories: `D` (docstrings), `FIX`/`TD` (TODOs), `CPY` (copyright)
- Type annotations are required
- No commented-out code — use git history instead
- Python 3.13, line length 88, double quotes

## Workflow

- **Small, structured changes only** — never do multiple steps at once. One logical change per step, verifiable and testable before moving on.
- Lint and format after every change: `uv run ruff check --fix . && uv run ruff format .`
- Run tests after every change to confirm nothing broke.
- If a task requires multiple changes, break it into the smallest increments that can each be verified independently.
