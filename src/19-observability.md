# Observability and Debugging

When an agentic session involves 50 tool calls, 3 compactions, and a subagent,
you need visibility into what happened and why.

### What to instrument

| Category | What to track | Why it matters |
|----------|--------------|----------------|
| **API calls** | Latency, tokens, model, cache hit rate | Cost optimization |
| **Tool execution** | Duration, success/failure, tool name | Performance bottlenecks |
| **Permission decisions** | Tool, decision, reason, source | Security auditing |
| **Compaction events** | Pre/post token counts, strategy used | Context efficiency |
| **User wait time** | Time user spent waiting vs. blocked on prompts | UX quality |
| **Error recovery** | Fallback triggers, retry counts, recovery paths | Reliability |

### Span-based tracing

Model each user interaction as a **root span** containing nested child spans:

```
User Turn (root span)
  ├─ LLM Request (span: model, tokens, latency, cache_hit)
  │   ├─ Tool: Read /src/main.rs (span: 45ms, success)
  │   └─ Tool: Grep "auth" (span: 120ms, success)
  ├─ LLM Request (span: model, tokens, latency)
  │   └─ Tool: Edit /src/main.rs (span: 8ms, success)
  │       ├─ Permission Check (span: rule_match, allow)
  │       └─ PreToolUse Hook (span: eslint, 200ms, allow)
  ├─ LLM Request (span: model, tokens, latency)
  │   └─ (end_turn — no tools)
  └─ Blocked on User (span: 12.4s — user was reading output)
```

This decomposition answers: "Where did time go?" "Why was this tool blocked?"
"How much did this turn cost?"

### OpenTelemetry integration

Production harnesses integrate with OpenTelemetry for structured telemetry:

**Metrics** (counters and gauges):
- Token counts by model and type (input, output, cache)
- Cost in USD by model
- Tool execution count by tool name and outcome
- Compaction events and token savings
- Lines of code changed, commits created, PRs opened

**Traces** (spans):
- Per-turn spans with nested tool/API/permission spans
- Context propagation across async boundaries
- Subagent spans linked to parent

**Logs** (structured events):
- API request/response metadata (without user content by default)
- Permission decisions with full reasoning
- Error events with recovery actions

### Async context propagation

The tricky part of tracing in an agentic harness is that work is deeply async —
API calls, tool execution, hooks, and subagents all run concurrently. Use
`AsyncLocalStorage` (Node.js) or equivalent to maintain span context across async
boundaries without explicit passing.

Key challenge: **memory management.** Spans reference parent spans, which reference
their parents. Use `WeakRef` for parent references and periodic cleanup to prevent
memory leaks in long-running sessions.

### AI gateway detection

If the harness runs behind a proxy or AI gateway (for caching, routing, or
compliance), detect it automatically from response headers. Different gateways
add characteristic headers — detecting the gateway lets you:

- Attribute cache hits to the gateway vs. the API
- Track routing decisions (which model was actually used)
- Account for gateway-added latency

### Content redaction

For privacy, allow users to opt out of prompt/response logging while still
tracking metrics:

```
Log structure:
  ✓ Always: model, token counts, latency, tool names, cache stats
  ✓ Default: tool inputs (file paths, command strings)
  ✗ Opt-in only: full prompt text, model responses
  ✗ Never: API keys, credentials, secrets
```

### Performance profiling

Beyond distributed tracing, production harnesses benefit from CPU profiling of the
harness itself:

- **Time-to-first-token (TTFT)** — how long until the user sees output
- **Tool execution overhead** — harness time vs. actual tool time
- **Rendering performance** — frames per second for the terminal UI
- **Compaction latency** — how long summarization takes

Track these as time-series metrics so you can detect regressions.

### Session replay

Persist enough information to **replay** a session for debugging:

- Transcript of all messages (user, assistant, tool results)
- Permission decisions and their reasoning
- Compaction events (what was summarized, what was kept)
- Timing data (when each event occurred)

This lets developers reproduce issues without the original user present.
