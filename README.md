# claw-code Analysis

A deep-dive into how [claw-code](https://github.com/instructkr/claw-code) works under the hood — specifically how it handles LLM calls, prompt construction, tool use, and session management.

> **claw-code** is a Rust rewrite of a Claude Code-style AI harness. It reached 100K GitHub stars faster than any repo in history.

## Contents

| File | What it covers |
|------|---------------|
| [how-it-works.md](./how-it-works.md) | Deep technical breakdown: LLM calls, prompt building, agentic loop, streaming |
| [cheaper-own-model.md](./cheaper-own-model.md) | Guide to using your own model, cutting costs, running as a CLI |

## Quick orientation

```
claw-code/
├── rust/crates/api/        # LLM provider abstraction (Anthropic, OpenAI, xAI)
├── rust/crates/runtime/    # Prompt builder, conversation loop, compaction, config
├── rust/crates/tools/      # Tool registry (read/write/bash/grep/glob)
├── rust/crates/claw-cli/   # CLI binary (REPL + single-shot prompt mode)
└── src/                    # Python snapshot analysis workspace
```

## Key findings at a glance

- **Multi-provider**: Anthropic Claude, OpenAI-compatible, xAI Grok — auto-detected from model name + env vars
- **Streaming-first**: All LLM calls go through Server-Sent Events with incremental delta parsing
- **Prompt caching**: Reads cached tokens at ~10% cost vs fresh input — huge savings
- **Agentic loop**: Tool use → permission check → execute → feed result back → repeat until no tools
- **Config layering**: `~/.claude/settings.json` → `.claw.json` → `.claw.local.json`
- **Session compaction**: Auto-summarizes old turns to stay within context limits and reduce cost
