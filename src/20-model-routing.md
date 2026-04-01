# Model Selection and Routing

A production harness doesn't use one model for everything. Different tasks have
different cost/quality/speed tradeoffs.

### Model tiers

| Tier | Models | Best for | Cost |
|------|--------|----------|------|
| **Fast** | Haiku, small models | Simple searches, quick lookups | Lowest |
| **Balanced** | Sonnet, mid-tier | Most coding tasks, edits, debugging | Medium |
| **Premium** | Opus, large models | Complex architecture, multi-file refactors | Highest |

### Model alias system

Users shouldn't need to know versioned model IDs. Provide aliases:

```
"opus"   → claude-opus-4-6-20250514
"sonnet" → claude-sonnet-4-6-20250514
"haiku"  → claude-haiku-4-5-20251001
```

When models are deprecated, **migration functions** update persisted settings
automatically (e.g., "claude-3-opus" → "claude-opus-4-6"). This prevents user
configs from breaking when models are retired.

### Where model selection happens

```
Main conversation loop     → user's chosen model (default: balanced)
Subagent: Explore          → fast tier (cheap, read-only)
Subagent: Plan             → balanced or premium (reasoning-heavy)
Subagent: General          → inherits parent model
Compaction/summarization   → balanced (good enough, cheaper than premium)
Safety classifier          → fast tier (latency-sensitive)
Hooks (prompt/agent type)  → fast tier (cheap evaluation)
```

### Fast mode

Users can toggle "fast mode" for quicker responses. This doesn't change the
model — it adjusts output parameters for speed:

- Faster token generation (prioritized execution)
- Potentially different pricing tier
- Same model capabilities, just optimized for throughput

### Subscription-gated features

Some model capabilities are gated by subscription tier:

- **Extended context** (1M tokens) — may require specific subscription
- **Premium models** (Opus) — may require higher tier
- **Fast mode** — may have separate rate limits

The harness checks subscription level and gracefully falls back if a requested
model isn't available.

### Advisor model pattern

Some API features invoke a **secondary model** behind the scenes — for tool-use
planning, safety evaluation, or quality checking. This "advisor" model:

- Runs transparently (user doesn't see it directly)
- Has its own cost tracked separately
- May use a different tier than the main model
- Costs roll up to the session total

### Fallback chain

When the primary model fails:

```
Preferred model
  ↓ (streaming error, rate limit, outage)
Fallback model
  ↓ (also fails)
Error to user with explanation
```

The fallback switch requires:
1. Strip model-specific content (thinking blocks, signatures)
2. Reset tool execution state
3. Notify the user that a switch occurred
4. Continue with the fallback model for the rest of the turn

### Model cost display

Show users real-time cost information:

```
[turn 5] claude-opus-4-6: 12,847 input / 1,234 output ($0.42)
         + cache read: 8,200 tokens (saved $0.15)
         + subagent (haiku): 3,100 tokens ($0.01)
         Session total: $1.87
```

This transparency helps users make informed decisions about which model to use
and when to switch to a cheaper one.

### Model selection in skills and agents

Skills and custom agents can override the model:

```markdown
---
name: quick-search
model: haiku
---
Search the codebase for references to the given function.
```

This lets skill authors optimize for their use case — a search skill doesn't need
Opus, but a complex refactoring skill might require it.
