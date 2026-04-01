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

### Streaming error recovery

If streaming encounters errors mid-response:
- **Malformed JSON** — accumulated tool input fails to parse → return error result
- **Stream cutoff** — connection drops mid-response → retry the API call
- **Fallback** — if streaming fails on first attempt, switch to fallback model

### Terminal rendering

Production harnesses use rich terminal rendering:

- **Markdown rendering** — Bold, italic, code blocks, tables
- **Syntax highlighting** — Code blocks colored by language
- **Spinners** — Animated indicators during API calls and tool execution
- **Diff rendering** — File edits shown as colored diffs
- **Progress callbacks** — Tools report progress during execution
