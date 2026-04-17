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

## CLI commands

| Command | What it does |
|---------|-------------|
| `cce init` | One-time setup for a project |
| `cce index` | Re-index changed files manually |
| `cce index --full` | Force a full re-index |
| `cce status` | Show index config and token savings summary |
| `cce savings` | Full token savings report with per-model cost breakdown |
| `cce savings --all` | Savings across all indexed projects |
| `cce savings --json` | Machine-readable savings output |
| `cce serve` | Start the MCP server (Claude Code does this automatically) |

## MCP tools (available inside Claude Code)

| Tool | Description |
|------|-------------|
| `context_search` | Semantic search across your indexed codebase |
| `expand_chunk` | Get the full source for a compressed chunk |
| `session_recall` | Recall past decisions and code-area notes |
| `record_decision` | Record a decision for future recall |
| `record_code_area` | Record a file and description of work done |
| `index_status` | Check index status and real token-savings stats |
| `reindex` | Trigger re-indexing of a file or full project |
| `set_output_compression` | Change response verbosity (off/lite/standard/max) |

## Optional: Ollama for better compression

Without Ollama, CCE uses smart truncation (signatures and docstrings). With Ollama running locally, it auto-detects and uses LLM-quality summaries.

```bash
brew install ollama
ollama pull phi3:mini
ollama serve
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

## Supported languages

AST-aware chunking: Python, JavaScript, TypeScript, JSX, TSX, PHP

Fallback (full-file): Markdown and other text files
