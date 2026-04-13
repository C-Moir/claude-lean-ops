# lean-ops

A Claude Code plugin that minimises token and tool usage across any task.

Applies by default. No need to invoke it manually.

## What it does

- **Plan before executing** — identifies the minimum operations needed before making any tool calls
- **Aggregators over crawling** — uses single-source tools (staticice, npmjs, pypi, gh CLI) instead of hitting multiple sites
- **Parallel by default** — batches independent tool calls in one message instead of running them sequentially
- **Subagents for research** — delegates deep research to subagents to keep main context clean
- **Read minimally** — checks file size first, greps before reading, uses offset/limit for large files
- **Output economy** — matches response length to task complexity, no padding

## Install

```
claude plugin install github:C-Moir/claude-lean-ops
```

Or add to your `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "lean-ops": {
      "source": {
        "source": "github",
        "repo": "C-Moir/claude-lean-ops"
      }
    }
  },
  "enabledPlugins": {
    "lean-ops@lean-ops": true
  }
}
```

## License

MIT
