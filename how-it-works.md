# How claw-code Works: LLMs, Prompts & the Agentic Loop

A technical breakdown of the internals for anyone reading the source at
[instructkr/claw-code](https://github.com/instructkr/claw-code).

---

## 1. Provider Abstraction

**File:** `rust/crates/api/src/providers/mod.rs`

claw-code supports three LLM providers through a unified `ProviderClient` enum:

```rust
pub enum ProviderClient {
    ClawApi(ClawApiClient),        // Anthropic Claude
    Xai(OpenAiCompatClient),       // xAI Grok
    OpenAi(OpenAiCompatClient),    // OpenAI or any compatible endpoint
}
```

Provider is auto-detected in this order:
1. Model name matches a known alias (e.g. `opus` → Anthropic, `grok` → xAI)
2. `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` present → ClawApi
3. `OPENAI_API_KEY` present → OpenAI
4. `XAI_API_KEY` present → xAI

### Model aliases

| Short name | Resolves to | Provider |
|------------|-------------|----------|
| `opus` | `claude-opus-4-6` | Anthropic |
| `sonnet` | `claude-sonnet-4-6` | Anthropic |
| `haiku` | `claude-haiku-4-5-20251213` | Anthropic |
| `grok`, `grok-mini` | `grok-3`, `grok-3-mini` | xAI |

---

## 2. Message Request Structure

**File:** `rust/crates/api/src/types.rs`

Every call to an LLM is expressed as a `MessageRequest`:

```rust
pub struct MessageRequest {
    pub model: String,
    pub max_tokens: u32,
    pub messages: Vec<InputMessage>,   // full conversation history
    pub system: Option<String>,        // system prompt
    pub tools: Option<Vec<ToolDefinition>>,
    pub tool_choice: Option<ToolChoice>,
    pub stream: bool,
}
```

### Content block types

Messages are composed of typed blocks, not plain strings:

| Block type | Direction | Purpose |
|-----------|-----------|---------|
| `Text { text }` | User or Assistant | Regular text |
| `ToolUse { id, name, input }` | Assistant → system | Model requests a tool call |
| `ToolResult { tool_use_id, content, is_error }` | System → model | Result fed back to model |
| `Thinking { thinking }` | Assistant | Extended thinking (Claude) |

This is how tool-use conversations work: the model emits a `ToolUse` block,
the harness runs the tool, then appends a `ToolResult` block as a new message,
and the loop continues.

---

## 3. Streaming via Server-Sent Events

**File:** `rust/crates/api/src/sse.rs`

All LLM calls use streaming by default. The SSE stream emits typed events:

```
MessageStart         → initial metadata (model, role)
ContentBlockStart    → start of text, tool_use, or thinking block
ContentBlockDelta    → incremental chunk:
  TextDelta          →   partial token text
  InputJsonDelta     →   partial JSON for tool input
  ThinkingDelta      →   partial thinking text
ContentBlockStop     → block complete
MessageDelta         → stop_reason + final token usage
MessageStop          → conversation complete
```

The runtime buffers deltas per block index, assembles complete content blocks,
then hands them to the tool executor or renderer.

---

## 4. System Prompt Construction

**File:** `rust/crates/runtime/src/prompt.rs`

The system prompt is assembled dynamically every turn by `SystemPromptBuilder`.
Sections in order:

1. **Intro** — Role description + optional output style override
2. **System** — Tool usage rules, compression context reminder
3. **Doing tasks** — Code reading policy, security guidance, scope constraints
4. **Actions** — Reversibility, blast-radius, confirmation requirements
5. `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` — Marker; everything above is static/cacheable
6. **Environment** — Working directory, platform, date, model name
7. **Project context** — `git status --porcelain --branch` + `git diff HEAD`
8. **Instruction files** — Content of `CLAW.md`, `.claw/CLAW.md`, `CLAW.local.md`
   found by walking ancestor directories (max 12 KB total)
9. **Config** — Runtime feature flags

### Why the boundary matters for cost

The `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` marker separates the static upper half
(same across turns) from the dynamic lower half (changes every turn).
The Anthropic API can cache the static portion:
- Cache write: 1.25× input price (one-time cost)
- Cache read: 0.10× input price (every subsequent turn)

If your system prompt is 4 000 tokens and you have 20 turns, without caching
you pay 20 × 4 000 = 80 000 input tokens. With caching you pay
4 000 (write) + 19 × 400 (reads) = 11 600 tokens equivalent. ~85% saving.

---

## 5. The Agentic Turn Loop

**File:** `rust/crates/runtime/src/conversation.rs`

```
User message
     │
     ▼
API call (stream)
     │
     ├─ Text deltas ──────────────────── render to terminal
     │
     └─ ToolUse blocks
           │
           ▼
     Permission check (ReadOnly / WorkspaceWrite / DangerFullAccess)
           │
           ├─ Denied → append error ToolResult, continue
           │
           └─ Allowed
                 │
                 ▼
           Pre-hook (can deny or transform input)
                 │
                 ▼
           Execute tool
                 │
                 ▼
           Post-hook (can deny or transform output)
                 │
                 ▼
           Append ToolResult to session
                 │
                 ▼
           More tool uses? ──── yes ──▶ API call again
                 │
                no
                 │
                 ▼
           Turn complete, return TurnSummary
```

The loop runs up to `max_iterations` times (default: configurable).
Stop reasons that exit the loop: `end_turn`, `max_tokens`, `stop_sequence`, no tools in response.

---

## 6. Tool System

**File:** `rust/crates/tools/src/lib.rs`

Tools are defined as `ToolSpec` structs with a JSON Schema for inputs:

```rust
pub struct ToolSpec {
    pub name: &'static str,
    pub description: &'static str,
    pub input_schema: Value,
    pub required_permission: PermissionMode,
}
```

Built-in tools and their permission level:

| Tool | Aliases | Permission needed |
|------|---------|------------------|
| `read_file` | `read` | ReadOnly |
| `glob_search` | `glob` | ReadOnly |
| `grep_search` | `grep` | ReadOnly |
| `write_file` | `write` | WorkspaceWrite |
| `edit_file` | `edit` | WorkspaceWrite |
| `execute_bash` | `bash` | WorkspaceWrite or Danger |

Tools from MCP servers are registered dynamically under `mcp__<server>__<tool>`.

---

## 7. Session Compaction

**File:** `rust/crates/runtime/src/compact.rs`

When the session grows large, older messages are summarised to save context and cost.

**Trigger:** compactable message tokens ≥ 10 000 (default)

**Process:**
1. Keep the last 4 messages verbatim
2. Summarise everything older: count user/assistant turns, extract key decisions
3. Replace removed messages with a `<summary>` block
4. Prepend a continuation instruction so the model resumes seamlessly:
   > "Continue the conversation from where it left off without asking the user
   > any further questions. Resume directly — do not acknowledge the summary…"

---

## 8. Cost Tracking

**File:** `rust/crates/runtime/src/usage.rs`

Token usage is tracked per-turn and cumulatively:

```rust
pub struct TokenUsage {
    pub input_tokens: u32,
    pub output_tokens: u32,
    pub cache_creation_input_tokens: u32,
    pub cache_read_input_tokens: u32,
}
```

Per-model pricing (USD per million tokens):

| Model | Input | Output | Cache write | Cache read |
|-------|-------|--------|------------|-----------|
| Haiku | $1 | $5 | $1.25 | $0.10 |
| Sonnet | $15 | $75 | $18.75 | $1.50 |
| Opus | $15 | $75 | $18.75 | $1.50 |

---

## 9. Config System

**File:** `rust/crates/runtime/src/config.rs`

Config is loaded and merged from multiple layers (later overrides earlier):

1. `~/.claw.json` (legacy)
2. `~/.claude/settings.json`
3. `.claw.json` / `.claw/claw.json` (project root)
4. `.claw.local.json` (local overrides, gitignored)

Key config fields:

```json
{
  "model": "claude-sonnet-4-6",
  "permission_mode": "workspace_write",
  "hooks": { "pre_tool_use": [...], "post_tool_use": [...] },
  "mcpServers": {
    "my-server": { "type": "stdio", "command": "npx", "args": ["my-mcp"] }
  }
}
```
