# The Conversation State Machine

### Message roles and content block types

These are from the [public Anthropic Messages API docs](https://docs.anthropic.com/en/api/messages):

```
Messages API roles:
  - "user"      → Human input OR tool results (both use this role)
  - "assistant" → Model output (text and/or tool_use blocks)

Content block types:
  - text            → Plain text output
  - tool_use        → Model requesting tool execution {id, name, input}
  - tool_result     → Harness returning execution output {tool_use_id, content, is_error}
  - image           → Base64 or URL image content
  - thinking        → Extended thinking blocks (chain-of-thought)
```

### Multi-tool calls in a single response

The model can request multiple tools in one response:

```json
{
  "role": "assistant",
  "content": [
    {"type": "text", "text": "Let me check both files."},
    {"type": "tool_use", "id": "t1", "name": "Read", "input": {"file_path": "/a.rs"}},
    {"type": "tool_use", "id": "t2", "name": "Read", "input": {"file_path": "/b.rs"}}
  ]
}
```

The harness executes both (in parallel if concurrent-safe), returns both results:

```json
{
  "role": "user",
  "content": [
    {"type": "tool_result", "tool_use_id": "t1", "content": "..."},
    {"type": "tool_result", "tool_use_id": "t2", "content": "..."}
  ]
}
```

### The state machine

```
                    ┌──────────────┐
                    │   WAITING    │ ← User hasn't typed yet
                    │  FOR INPUT   │
                    └──────┬───────┘
                           │ user types message
                           ▼
                    ┌──────────────┐
                    │  PRE-FLIGHT  │ ← Process input, slash commands,
                    │  PROCESSING  │   attachments, model overrides
                    └──────┬───────┘
                           ▼
                    ┌──────────────┐
                    │  COMPACTION  │ ← Check token budget,
                    │    CHECK     │   compress if needed
                    └──────┬───────┘
                           ▼
                    ┌──────────────┐
                    │   API CALL   │ ← Streaming SSE
                    │  (streaming) │
                    └──────┬───────┘
                           │ response streams in
                           ▼
                    ┌──────────────┐
              ┌─────│  PROCESSING  │─────┐
              │     │   RESPONSE   │     │
              │     └──────────────┘     │
        stop_reason               stop_reason
        = end_turn                = tool_use
              │                          │
              ▼                          ▼
     ┌────────────┐            ┌─────────────────┐
     │  DISPLAY   │            │   PERMISSION    │
     │  TO USER   │            │     CHECK       │
     └─────┬──────┘            └────────┬────────┘
           │                    ┌───────┴────────┐
           │              allowed           denied
           │                │                  │
           │                ▼                  ▼
           │         ┌───────────┐      ┌──────────┐
           │         │  EXECUTE  │      │  RETURN   │
           │         │   TOOL    │      │  ERROR    │
           │         └─────┬─────┘      └────┬─────┘
           │               └────────┬────────┘
           │                        ▼
           │              ┌──────────────┐
           │              │  POST-TOOL   │ ← Hooks run
           │              │   HOOKS      │
           │              └──────┬───────┘
           │                     │
           │              ┌──────▼───────┐
           │              │  APPEND TOOL │──→ back to COMPACTION CHECK
           │              │   RESULTS    │
           │              └──────────────┘
           ▼
    ┌──────────────┐
    │  STOP HOOKS  │ ← Hooks can prevent completion
    └──────┬───────┘
           ▼
    ┌──────────────┐
    │   WAITING    │
    │  FOR INPUT   │
    └──────────────┘
```

Note: This diagram shows the happy path. The real implementation includes error
recovery paths (reactive compaction on prompt-too-long, fallback model on streaming
failure), tool denial handling (denied tool → error result → back to loop), and user
interruption.

### Tool interruption

When the user interrupts (Ctrl+C) during tool execution, different tools handle it
differently:

- **Cancel** — Stop immediately, return partial results (most tools)
- **Block** — Finish the current operation before stopping (used for tools where
  partial execution is worse than completion, like file writes)

Each tool declares its interruption behavior. The harness respects this to avoid
leaving the workspace in a corrupted state.

### Stop reasons

The API returns different stop reasons that the harness must handle:

| Stop reason | Meaning | Harness action |
|-------------|---------|----------------|
| `end_turn` | Model is done | Display text, wait for user |
| `tool_use` | Model wants tool execution | Execute tools, loop back |
| `max_tokens` | Output limit hit | May escalate limit and retry |

The harness adds its own terminal conditions on top:
- **max_turns** — user-configured iteration limit
- **token_budget** — cumulative token spending limit
- **aborted** — user interrupt (Ctrl+C)
- **prompt_too_long** — context exceeded after all recovery attempts
- **hook_prevented** — a stop hook blocked the conversation from ending
