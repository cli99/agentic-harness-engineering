# Streaming and Real-Time Output

### Server-Sent Events (SSE)

The [Anthropic Messages API](https://docs.anthropic.com/en/api/messages-streaming)
uses SSE for streaming:

```
event: message_start
data: {"type":"message_start","message":{"id":"msg_01...","model":"claude-sonnet-4-6"}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"Let me "}}

event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"tool_use","id":"toolu_01"}}

event: input_json_delta
data: {"type":"input_json_delta","partial_json":"{\"file_path\":\"...\"}"}

event: content_block_stop
data: {"type":"content_block_stop","index":1}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"tool_use"},"usage":{"output_tokens":42}}

event: message_stop
data: {"type":"message_stop"}
```

### What the harness does with these events

1. **Text deltas** → Render immediately to terminal (character by character)
2. **Tool use start** → Show spinner with tool name
3. **Tool use input deltas** → Accumulate JSON per-index (don't parse until complete)
4. **Content block stop (tool)** → Parse accumulated JSON, begin executing the tool
5. **Message stop** → Collect all results, check stop_reason, decide loop/exit

### Interleaved content blocks

Content blocks can **interleave** — text and multiple tool_use blocks arrive mixed
together in a single response:

```
content_block_start  (text at index 0)
content_block_delta  (text: "Let me check...")
content_block_start  (tool_use at index 1: Read)
content_block_start  (tool_use at index 2: Read)
input_json_delta     (tool 1 partial input)
input_json_delta     (tool 2 partial input)
content_block_stop   (index 2 — tool 2 complete, start executing)
content_block_delta  (text at index 0 continues)
content_block_stop   (index 1 — tool 1 complete, start executing)
```

The harness must track JSON accumulation **per content block index** (using a
dictionary), since multiple tool inputs can stream simultaneously.

### Streaming tool execution

Tools don't wait for the full API response. The streaming tool executor begins
execution as soon as each tool_use block finishes streaming:

```
Tool states: QUEUED → EXECUTING → COMPLETED → YIELDED

Concurrency rules:
  - Concurrent-safe tools (Read, Glob, Grep) → execute in parallel
  - Mutation tools (Edit, Write, Bash) → exclusive access, wait for all
    prior tools to finish
  - Results emitted in SUBMISSION ORDER (not completion order)
```

This means: if the model calls Read(a.rs), Read(b.rs), Edit(a.rs) in one response,
the two reads start immediately in parallel. The edit waits for both reads to finish,
then executes alone. Results are always returned in the order [a.rs read, b.rs read,
a.rs edit] regardless of which completed first.

### Progress streaming

Tools emit progress updates during execution (search results arriving, file upload
percentage, test output streaming). These progress messages **bypass normal
buffering** — they're yielded immediately to the UI even while the tool is still
running. This lets users see partial results in real-time.

### Error recovery during streaming

If streaming encounters errors:

- **Malformed JSON** — accumulated tool input fails to parse → return error result
  to the model, let it try a different approach
- **Stream cutoff** — connection drops mid-response → retry the API call
- **Fallback** — if streaming fails on the first attempt, switch to a fallback
  model and retry with clean context (strip model-specific thinking blocks)

### Terminal rendering architecture

Production harnesses use rich terminal rendering with multiple layers:

**Text rendering:**
- Markdown parsed and rendered inline (bold, italic, code blocks, tables)
- Syntax highlighting for code blocks (async, with unstyled fallback)
- Code block language detection for appropriate colorization

**Tool rendering:**
- Each tool type has a dedicated renderer (diffs for edits, line numbers for
  reads, structured output for searches)
- Spinners with blinking indicators during execution (synchronized animation
  clock — all spinners blink together)
- Multiple concurrent tools show parallel status indicators

**Diff rendering:**
- Structured patches with line-level changes (additions in green, deletions in red)
- Word-level diffing within changed lines (shows exactly which words changed)
- Context lines around changes for readability

**Performance optimizations:**
- Screen buffer with interned character/style pools (reduces memory for repeated
  chars like spaces)
- Incremental rendering — only redraw cells that changed between frames
- Scroll optimization — when only a scroll happened (no layout changes), emit
  hardware scroll commands instead of rewriting pixels
- Animation clock pauses when terminal loses focus (no CPU waste on hidden windows)
