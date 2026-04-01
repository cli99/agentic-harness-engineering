# System Prompt Engineering

The system prompt is the harness's primary lever for controlling model behavior.
It's not a static string — it's dynamically assembled from multiple layers.

### How production harnesses assemble prompts

The prompt is built from three parts, typically computed in parallel:

1. **Base instructions** — Role definition, tool guidance, behavioral rules
2. **User context** — Env vars, memory index, skill listings
3. **System context** — Git status, shell info, platform, current date

Final assembly follows a layering pattern:
```
system_prompt = [
    custom_prompt OR default_prompt,    // custom overrides default entirely
    memory_instructions (if active),    // how the memory system works
    policy_append (if any),             // rate limits, enterprise rules
]

// Before each API call:
inject_system_context(system_prompt, system_context)   // runtime dict
inject_user_context(messages, user_context)             // prepend to messages
```

**Critical distinction:** System context and user context are injected differently:
- **System context** (git status, date, platform) → injected into the system prompt array
- **User context** (memory index, env vars, instruction files) → prepended as a
  synthetic user message with a `<system-reminder>` tag

This separation enables differential caching: system context can change per-turn
without invalidating user context, and vice versa.

### Custom prompt isolation

When a custom system prompt is provided (e.g., by an SDK caller or subagent), it
**completely replaces** the default prompt — it doesn't merge. This prevents
accidental context leaks from default instructions into custom workflows. The append
prompt (for enterprise policies) is the only part that still gets layered on top.

### Layers of a system prompt

```
┌─────────────────────────────────────────┐
│  Layer 1: Base Instructions              │
│  - Role definition ("You are a CLI...")  │
│  - Tool usage guidelines                 │
│  - Output format rules                  │
│  - Safety boundaries                    │
│  - Git commit/PR instructions           │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│  Layer 2: Tool Descriptions              │
│  - Detailed per-tool instructions        │
│  - When to use each tool                 │
│  - Parameter explanations               │
│  - Anti-patterns to avoid               │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│  Layer 3: Environment Context            │
│  - Current working directory             │
│  - Git status, branch, recent commits   │
│  - OS, shell, platform info             │
│  - Current date                         │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│  Layer 4: Project Instructions           │
│  - Instruction file hierarchy            │
│    (global → project → directory)        │
│  - User-defined conventions             │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│  Layer 5: Dynamic Reminders              │
│  - Injected mid-conversation as tagged   │
│    blocks inside messages                │
│  - Available skills/slash commands       │
│  - Deferred tool availability list      │
│  - Memory index                         │
│  - Task list state                      │
└─────────────────────────────────────────┘
```

### Git context injection

The system captures git context at conversation start and caches it for the session:

```
Parallel execution:
  git branch --show-current  → "feature/new-auth"
  git remote show origin     → default branch "main"
  git status --short         → "M src/app.rs\n?? new-file.ts"
  git log --oneline -5       → recent commit messages
```

### Cache-safe prompt design

The Anthropic API supports **prompt caching** — identical message prefixes are
served from cache (faster and cheaper). The harness structures prompts to maximize
cache hits:

```
[STABLE: system prompt + instruction files]  ← cached across all turns
[STABLE: conversation history so far]        ← cached from previous turn
[NEW: latest tool results + user message]    ← only new tokens
```

The system prompt is structured as an **array of sections**, not a monolithic string.
This enables granular caching — sections before a dynamic boundary marker can use
shared cache (across users/orgs), while sections after are per-user. Cache-breaking
sections (those that change per-turn) should be explicitly marked as such, since
breaking cache has real performance and cost implications.

### Optional prompt sections

Some sections are conditionally included based on configuration:
- **Language preference** — injected if user set a preferred language
- **Output style** — injected if user selected a specific output format
- **Memory instructions** — injected if memory system is enabled
- **MCP/coordinator context** — injected if MCP servers are connected

This pattern (configuration-driven prompt sections) allows user preferences to
shape model behavior without bloating the default prompt.

### Multiple injection points

Context doesn't only enter via the system prompt. Production harnesses inject
information at three points:

1. **System prompt array** — Base instructions, tool descriptions, environment
2. **Synthetic user message** — User context prepended as a `<system-reminder>` tag
   in the first user message
3. **Mid-conversation tags** — Dynamic reminders injected inside tool result messages
   (deferred tool lists, task state, memory updates)

This multi-point injection lets the harness deliver context at the right time
without rebuilding the entire prompt.
