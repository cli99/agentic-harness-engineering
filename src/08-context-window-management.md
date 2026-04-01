# Context Window Management

LLMs have finite context windows (e.g., 200K tokens for Claude). An agentic session
can easily exceed this. Production harnesses use a **multi-layer compaction
strategy** — not just simple truncation.

### Pre-request optimizations (free)

Before any compaction strategy runs, the harness applies **free** optimizations that
don't require an API call:

- **Snip long outputs** — Remove the middle of huge tool results (keep head + tail).
  A 10,000-line bash output becomes head + "...snipped..." + tail.
- **Strip images/attachments** — Remove re-injected images and attachments from
  older turns that are no longer relevant.
- **Per-result size limits** — Truncate or persist individual tool results that
  exceed per-tool thresholds (the model receives a file reference instead).

These fire on every turn and are essentially free — no API call, no summarization.

### The compaction pipeline

When pre-request optimizations aren't enough, the harness applies compaction
strategies from cheapest to most expensive:

```
┌─────────────────────────────────────────────┐
│  Layer 1: CLEAR OLD TOOL RESULTS             │
│  Replace old file reads, bash outputs, and   │
│  search results with placeholder markers.    │
│  They can be re-read if needed later.        │
│  Cheap: uses API-side cache editing support  │
│  Also clears old thinking blocks.            │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│  Layer 2: INCREMENTAL SUMMARIZATION          │
│  Keep recent messages granular while         │
│  progressively summarizing older ones.       │
│  Works by projection — archived messages     │
│  live in a separate store, not the history.  │
│  Medium cost: small API call per batch       │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│  Layer 3: FULL CONVERSATION SUMMARY          │
│  Ask the model to summarize the entire       │
│  conversation, replacing old messages.       │
│  Post-summary hooks execute.                 │
│  Expensive: large API call                   │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│  Layer 4: REACTIVE COMPACT (error recovery)  │
│  Triggered by prompt-too-long API error.     │
│  Compacts WHILE handling the error, then     │
│  retries the API call with shorter context.  │
│  Circuit-breaker: only attempted once per    │
│  turn to prevent infinite retry loops.       │
└─────────────────────────────────────────────┘
```

These layers **compose** — each targets a different bottleneck:
- Clearing results: individual tool outputs too large or stale
- Incremental summary: too many messages (message count)
- Full summary: total token count growing
- Reactive: API rejected the request despite pre-flight checks

### Token budget thresholds

The **effective window** is the context window minus reserved space for output:

```
effective_window = context_window - max_output_tokens_for_summary

0%                ~2/3              ~80%             ~95%        100%
│──────────────────│────────────────│────────────────│────────────│
   Normal           Auto-compact     Warning to       Hard limit
                     triggers         user shown       (must compact)
```

- **Auto-compact threshold** — Triggers proactive compaction before it's urgent
- **Warning threshold** — Notifies the user that context is filling up
- **Hard limit** — Must compact or fail; cannot send to API

### Circuit breaker

If compaction itself fails (e.g., the summary is too long, or the API returns an
error during summarization), the harness tracks consecutive failures. After a
threshold (typically 3), it **stops retrying compaction** to avoid hammering the
API in a pathological loop. The session continues in a degraded state rather than
crashing.

### What gets cleared first

Tools whose **results** are clearable (old output replaced with placeholder):
- Shell output, search results, file reads, web fetches

Tools whose **invocations** are clearable (old calls removed entirely):
- File edits, file writes

The principle: old reads/outputs are cleared first because they can be re-read.
Recent results are always preserved.

### Token estimation

Production harnesses use layered token counting:
1. **Fast estimate** (~4 chars per token) — for pre-flight checks on every turn
2. **Padded estimate** (fast estimate + safety margin) — for threshold decisions
3. **Actual API count** (from usage in response) — for precise tracking after turns

The fast estimate is good enough for "should I compact?" decisions. The actual count
(returned by the API in every response) is used for cost tracking and budget
enforcement.
