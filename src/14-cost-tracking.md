# Cost Tracking and Token Accounting

### What to track

```
Per-model, per-session:
  - input_tokens
  - output_tokens
  - cache_read_input_tokens      (from prompt caching)
  - cache_creation_input_tokens  (from prompt caching)
  - total cost in USD
```

### Cost awareness

- **Per-model tracking** — Different models have different pricing. Roll up usage
  by canonical model name (e.g., all variants of "claude-sonnet" aggregate together)
  so users see a clean per-model breakdown.
- **Session persistence** — Persist cost data so session resume shows cumulative
  cost. Match by session ID to ensure costs aren't double-counted.
- **Compaction overhead** — Compaction itself costs tokens (the summarization API
  call). Track compaction costs separately from conversational costs so users can
  see the overhead.
- **Subagent rollup** — Subagent costs roll up to the parent session recursively.
  If an agent spawns a sub-agent that spawns another, all costs accumulate at the
  top level.
- **Advisor model costs** — Some API features invoke a secondary model behind the
  scenes (e.g., for tool-use planning or safety classification). These costs are
  returned in the API response and must be tracked separately — they're easy to miss
  but can be significant.
- **Web search costs** — API features like web search are tracked separately from
  token costs (they may have per-request pricing).

### Cost restoration on resume

When resuming a session, the harness restores cost state only if the session ID
matches the persisted data. This prevents a new session from inheriting a previous
session's costs. If the IDs don't match, costs start from zero.
