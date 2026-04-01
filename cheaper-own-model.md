# Using Your Own Model — Cost Reduction & CLI Guide

How to configure claw-code to use cheaper models, your own endpoints,
or run it entirely from the terminal.

---

## Option 1: Switch to a cheaper Claude model

The fastest change. Edit (or create) `.claw/claw.json` in your project root:

```json
{
  "model": "claude-haiku-4-5-20251213"
}
```

Or use the short alias:

```json
{
  "model": "haiku"
}
```

**Cost comparison** (per million tokens):

| Model | Input | Output | Typical session cost |
|-------|-------|--------|---------------------|
| Opus | $15 | $75 | ~$0.30–1.00 |
| Sonnet | $15 | $75 | ~$0.15–0.50 |
| **Haiku** | **$1** | **$5** | **~$0.01–0.05** |

Haiku is 15× cheaper for input and 15× cheaper for output.
For most coding tasks (file reads, small edits, grep) it performs very well.

---

## Option 2: Use OpenAI or any OpenAI-compatible endpoint

claw-code auto-detects providers from environment variables.

### OpenAI GPT-4o-mini (much cheaper than GPT-4o)

```bash
export OPENAI_API_KEY=sk-...
export OPENAI_BASE_URL=https://api.openai.com/v1   # default, can omit
```

Then set model:

```json
{ "model": "gpt-4o-mini" }
```

### Local model via Ollama (free, runs on your machine)

[Ollama](https://ollama.com) exposes an OpenAI-compatible API:

```bash
# Install Ollama and pull a model
brew install ollama
ollama pull qwen2.5-coder:7b    # good coding model, ~4 GB

# Start the server (runs on port 11434 by default)
ollama serve
```

Configure claw-code:

```bash
export OPENAI_API_KEY=ollama    # any non-empty string, Ollama ignores it
export OPENAI_BASE_URL=http://localhost:11434/v1
```

```json
{ "model": "qwen2.5-coder:7b" }
```

**Cost: $0.** Runs entirely locally.

### LM Studio (GUI + local server)

1. Download [LM Studio](https://lmstudio.ai), load any GGUF model
2. Start the local server (default: `http://localhost:1234/v1`)

```bash
export OPENAI_API_KEY=lm-studio
export OPENAI_BASE_URL=http://localhost:1234/v1
```

```json
{ "model": "your-loaded-model-name" }
```

### OpenRouter (access 100+ models, pay-per-token)

```bash
export OPENAI_API_KEY=sk-or-...
export OPENAI_BASE_URL=https://openrouter.ai/api/v1
```

```json
{ "model": "google/gemini-flash-1.5" }   # very cheap, capable
```

Cheap options on OpenRouter: `google/gemini-flash-1.5`, `meta-llama/llama-3.1-8b-instruct:free`

---

## Option 3: Enable prompt caching (big savings on Anthropic)

If you're using Anthropic Claude, prompt caching gives ~85% savings on repeated
system prompt tokens. It's enabled by default in the API but you need to be on
a paid plan.

The static part of claw-code's system prompt (~3 000–5 000 tokens) is separated
from the dynamic part by a `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` marker. After the
first turn, subsequent turns read the static portion from cache at $0.10/M
instead of $15/M (Sonnet) — a **150× reduction** on those tokens.

No config needed; it's automatic. You'll see `cache_read_input_tokens` in the
usage output when it kicks in.

---

## Option 4: Tune compaction to reduce context size

Session compaction summarises old messages to keep the context window small.
The defaults are conservative; tighten them to save tokens:

```json
{
  "compaction": {
    "max_compactable_tokens": 5000,
    "recent_messages_to_keep": 2
  }
}
```

This triggers compaction sooner (5 K tokens instead of 10 K) and keeps only
the last 2 messages verbatim instead of 4. Useful for long sessions.

---

## Option 5: Use permission_mode to restrict tool access

Restricting to `read_only` prevents bash execution and file writes.
This keeps the model from doing expensive multi-step file operations
and reduces output tokens:

```json
{
  "permission_mode": "read_only"
}
```

---

## Running as a CLI (non-interactive / scripted)

### Single-shot prompt mode

```bash
# Ask a question and print the answer to stdout
claw -p "Summarise the top-level structure of this repo" --output-format text

# Output JSON for scripting
claw -p "List all exported functions in src/lib.rs" --output-format json

# Restrict to specific tools
claw -p "Find all TODO comments" --allowed-tools grep_search,read_file
```

### Pipe input

```bash
cat error.log | claw -p "What is causing this error?"
```

### Print the resolved system prompt (debugging)

```bash
claw --print-system-prompt --cwd /path/to/project
```

### Resume a previous session

Sessions are saved as JSON in `~/.claw/sessions/`.

```bash
claw --resume ~/.claw/sessions/<session-id>.json
```

### Minimal read-only audit

```bash
claw \
  --model haiku \
  --permission-mode read_only \
  --allowed-tools read_file,grep_search,glob_search \
  -p "Review this codebase for security issues"
```

This uses the cheapest model, disables all writes, and restricts tools to
read-only operations — ideal for automated CI code review.

---

## Environment variable reference

| Variable | Purpose | Example |
|----------|---------|---------|
| `ANTHROPIC_API_KEY` | Anthropic auth | `sk-ant-...` |
| `ANTHROPIC_BASE_URL` | Override Anthropic endpoint | `https://proxy.myco.com` |
| `OPENAI_API_KEY` | OpenAI / compatible auth | `sk-...` |
| `OPENAI_BASE_URL` | Override OpenAI endpoint | `http://localhost:11434/v1` |
| `XAI_API_KEY` | xAI Grok auth | `xai-...` |
| `XAI_BASE_URL` | Override xAI endpoint | |

---

## Cost cheat sheet

| Setup | Cost per ~1000 token turn | Notes |
|-------|--------------------------|-------|
| Claude Opus | ~$0.09 | Most capable |
| Claude Sonnet (cached) | ~$0.006 | After first turn |
| Claude Haiku | ~$0.006 | Best value on Anthropic |
| GPT-4o-mini | ~$0.001 | Good for simple tasks |
| Ollama (local) | $0.00 | Hardware cost only |
| Gemini Flash (OpenRouter) | ~$0.0005 | Very cheap, capable |

For most day-to-day coding work: **Haiku + prompt caching** is the sweet spot
if you want reliability, or **Ollama + qwen2.5-coder** if you want free.
