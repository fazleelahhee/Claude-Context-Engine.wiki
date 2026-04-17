# Using CCE

For anyone who wants to use Claude Context Engine in their project. No cloning, no `uv`, no dev setup needed.

## Requirements

- Python 3.11 or higher
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed

## Step 1 — Install

Pick one:

```bash
# macOS (Homebrew)
brew tap fazleelahhee/tap && brew install claude-context-engine

# Any platform (pip)
pip install claude-context-engine
```

Verify it worked:

```bash
cce --version
```

## Step 2 — Index your project

```bash
cd /path/to/your/project
cce init
```

This does everything in one shot:

- Indexes your codebase (AST-aware chunking)
- Installs git hooks so the index stays up to date on commits
- Writes `.mcp.json` so Claude Code picks up the MCP server automatically

## Step 3 — Restart Claude Code

That's it. Claude now has semantic search over your codebase via the `context_search` tool.

## Useful commands

| Command | What it does |
|---------|-------------|
| `cce init` | One-time setup for a project |
| `cce index` | Re-index changed files manually |
| `cce index --full` | Force a full re-index |
| `cce status` | Show index stats and token savings |
| `cce serve` | Start the MCP server (Claude Code does this automatically) |

## Optional: Ollama for better compression

Without Ollama, CCE uses smart truncation (signatures and docstrings). With Ollama running locally, it auto-detects and uses LLM-quality summaries.

```bash
brew install ollama
ollama pull phi3:mini
```

No config needed — CCE detects Ollama automatically.

## Optional: per-project config

Create `.context-engine.yaml` in your project root:

```yaml
compression:
  level: full        # minimal | standard | full
  output: standard   # off | lite | standard | max
indexer:
  ignore: [dist, coverage, .next]
```
