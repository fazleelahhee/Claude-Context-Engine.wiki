# Contributing to CCE

For developers working on CCE itself. This is different from just using CCE in your project — see [Using CCE](Using-CCE) for that.

## Requirements

- Python 3.11 or higher
- [uv](https://docs.astral.sh/uv/) — used for dependency management and running commands

Install uv if you don't have it:

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# or via Homebrew
brew install uv
```

## Step 1 — Fork and clone

Fork the repo on GitHub, then clone your fork:

```bash
git clone git@github.com:YOUR_USERNAME/Claude-Context-Engine.git
cd Claude-Context-Engine
```

## Step 2 — Install dependencies

```bash
uv sync --extra dev
```

This creates a `.venv` and installs CCE plus all dev dependencies (pytest, pytest-asyncio, coverage).

You do not need to activate the virtualenv — prefix commands with `uv run` instead.

## Step 3 — Run tests

```bash
# All tests
uv run python -m pytest

# Specific module
uv run python -m pytest tests/integration/

# With coverage
uv run python -m pytest --cov=context_engine
```

All tests should pass before opening a PR.

## Step 4 — Make your local build available system-wide

`uv sync` puts `cce` inside `.venv`, so it only works via `uv run cce` inside the project folder. To use your local changes from any directory (including other projects on your machine), install it in editable mode:

```bash
pip install -e /path/to/Claude-Context-Engine
```

Now `cce` anywhere on your machine points to your local source. Changes to the code take effect immediately — no reinstall needed.

Verify:

```bash
cce --version   # works from any directory
```

## Step 5 — Run CCE during development

```bash
cce --help      # uses your local source (after editable install above)
cce status
```

## Step 6 — Create a branch and make your change

```bash
git checkout -b your-feature-name
```

Follow existing code patterns. Run tests before pushing.

## Step 7 — Open a PR

Push your branch and open a pull request against `main`. Describe what your PR does and why.

## What uv is (and isn't)

`uv` is a fast Python package manager used to run this project's dev toolchain. It is only needed if you are working on CCE itself.

End users install CCE with `pip install claude-context-engine` and never touch `uv`. The two workflows are completely separate.

## Project structure

```
src/context_engine/
  cli.py              — CLI entry point (cce commands)
  config.py           — Config loading
  models.py           — Shared data models
  indexer/            — Chunking, embedding, file watching
  storage/            — LanceDB vectors, graph store
  retrieval/          — Hybrid search, confidence scoring
  compression/        — LLM and fallback compression, output rules
  integration/        — MCP server, session capture
tests/
  integration/        — MCP server, bootstrap tests
  indexer/            — Chunker, embedder, hooks
  storage/            — Vector store, graph store
  compression/        — Compressor, quality checks
```

## Good first issues

- Tree-sitter support for Go, Rust, Java, C/C++
- Improve fallback compression for non-code files
- Add chunk count and index age to `cce status`

See [open issues](https://github.com/fazleelahhee/Claude-Context-Engine/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) for the full list.
