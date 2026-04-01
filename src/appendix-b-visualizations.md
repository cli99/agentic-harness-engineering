# Appendix B: Architecture Visualizations

### B1. Complete data flow: keystroke to tool execution

```
User types: "fix the bug in auth.rs"
  │
  ▼
┌──────────────────────────────────────────────────────────────┐
│ INPUT PROCESSING                                              │
│ 1. Check for slash commands (/commit, /review, etc.)          │
│ 2. Process attachments (images, files)                        │
│ 3. Run user-input hooks                                       │
│ 4. Append to messages as {role: "user", content: "..."}      │
└──────────────────────────┬───────────────────────────────────┘
                           ▼
┌──────────────────────────────────────────────────────────────┐
│ SYSTEM PROMPT ASSEMBLY (parallel)                             │
│ ┌─────────────────┐ ┌────────────────┐ ┌──────────────────┐  │
│ │ Base prompt      │ │ User context   │ │ System context   │  │
│ │ (instructions,   │ │ (memory index, │ │ (git status,     │  │
│ │  tool guidance)  │ │  skills list)  │ │  OS, shell)      │  │
│ └────────┬────────┘ └───────┬────────┘ └────────┬─────────┘  │
│          └──────────────────┼───────────────────┘             │
│                    + instruction files                         │
│                    + memory entries                            │
└──────────────────────────┬───────────────────────────────────┘
                           ▼
┌──────────────────────────────────────────────────────────────┐
│ PRE-API COMPACTION CHECK                                      │
│ Snip → Clear old results → Incremental summary → Full summary │
└──────────────────────────┬───────────────────────────────────┘
                           ▼
┌──────────────────────────────────────────────────────────────┐
│ API CALL (streaming SSE)                                      │
│ ┌── SSE stream ────────────────────────────────────────────┐  │
│ │ text_delta       → RENDER to terminal immediately         │  │
│ │ text_delta       → RENDER to terminal immediately         │  │
│ │ tool_use_start   → SHOW spinner "Reading auth.rs..."      │  │
│ │ input_json_delta → accumulate JSON chunk                   │  │
│ │ block_stop       → PARSE JSON, START EXECUTING ───────────┼─┤
│ │ tool_use_start   → SHOW spinner "Editing auth.rs..."      │  │
│ │ block_stop       → PARSE JSON, QUEUE (waits for read)     │  │
│ │ message_stop     → stop_reason: "tool_use"                │  │
│ └──────────────────────────────────────────────────────────┘  │
└──────────────────────────┬───────────────────────────────────┘
                           ▼
┌──────────────────────────────────────────────────────────────┐
│ TOOL EXECUTION                                                │
│                                                               │
│ Tool 1: Read("auth.rs")                                       │
│   ├─ Concurrent-safe: YES → started during streaming          │
│   ├─ Permission: auto-allow (reads always allowed)            │
│   └─ Result: file contents with line numbers                  │
│                                                               │
│ Tool 2: Edit("auth.rs", old="...", new="...")                 │
│   ├─ Concurrent-safe: NO → waited for Tool 1                 │
│   ├─ Pre-tool hooks: [lint hook fires → ALLOW]                │
│   ├─ Permission: prompt user → [Allow]                        │
│   └─ Result: "Replaced 1 occurrence"                          │
│                                                               │
│ Results assembled in SUBMISSION ORDER: [result_1, result_2]   │
└──────────────────────────┬───────────────────────────────────┘
                           ▼
  Append results → back to COMPACTION CHECK → next API call...
  Eventually: stop_reason = "end_turn" → display final text
```

### B2. Token budget across a session

```
Context window: 200,000 tokens
═══════════════════════════════════════════════════════════════

Turn 1:  ▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
         ^^^^^ system prompt + tools (~15K)
         Total: ~17K

Turn 5:  ▓▓▓▓▓██████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
         ^^^^^ system prompt (cached)
              ^^^^^^^^^^^^^^^^ conversation history (~45K)
         Total: ~60K

Turn 15: ▓▓▓▓▓████████████████████████████████████░░░░░░░░░░░░
         AUTO-COMPACT THRESHOLD HIT
         ┌──────────────────────────────────┐
         │ Summarize turns 1-12              │
         │ Keep turns 13-15 in full          │
         └──────────────────────────────────┘

After:   ▓▓▓▓▓████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
         ^^^^^ system prompt (15K)
              ^^ summary (3K)  ^^^^^^ recent turns (20K)
         Total: ~38K — back to normal!

Legend:  ▓ = system prompt (stable, cached)
        █ = conversation (grows each turn)
        ░ = available space
```

### B3. Message lifecycle: what the JSON actually looks like

```
TURN 1: User asks a question
─────────────────────────────
→ Sent to API:
{
  "system": "You are a coding assistant...",
  "tools": [... tool schemas ...],
  "messages": [
    { "role": "user", "content": "What does the auth middleware do?" }
  ]
}

← API responds:
{
  "role": "assistant",
  "content": [
    { "type": "text", "text": "Let me check." },
    { "type": "tool_use", "id": "toolu_01", "name": "Grep",
      "input": {"pattern": "auth.*middleware", "path": "src/"} }
  ],
  "stop_reason": "tool_use"
}

HARNESS EXECUTES: Grep → "src/middleware/auth.rs:15: pub fn auth_middleware..."

→ Sent to API (next iteration):
{
  "messages": [
    {"role": "user", "content": "What does the auth middleware do?"},
    {"role": "assistant", "content": [
      {"type": "text", "text": "Let me check."},
      {"type": "tool_use", "id": "toolu_01", "name": "Grep", "input": {...}}
    ]},
    {"role": "user", "content": [          ←── tool results use "user" role!
      {"type": "tool_result", "tool_use_id": "toolu_01",
       "content": "src/middleware/auth.rs:15: pub fn auth_middleware..."}
    ]}
  ]
}

... loop continues until stop_reason = "end_turn" ...
```

### B4. Deferred tool loading — what the model sees

```
TURN 1 (before fetching deferred tools):
┌─────────────────────────────────────────────────────────┐
│ TOOLS SENT TO API (full schemas):                        │
│   Read, Write, Edit, Bash, Glob, Grep, Agent, Skill,    │
│   ToolSearch, TaskList, AskUserQuestion                  │
│                                                          │
│ SYSTEM REMINDER (names only):                            │
│   "Deferred tools available via ToolSearch:              │
│    WebSearch, WebFetch, TaskCreate, NotebookEdit, ..."   │
│                                                          │
│ Token cost: ~8K (vs ~20K if all were loaded)             │
│ Savings: ~12K tokens per turn                            │
└─────────────────────────────────────────────────────────┘

Model needs to search the web → calls ToolSearch("select:WebSearch")
Harness returns full WebSearch schema
Model can now call WebSearch with proper parameters
```

---

*This guide covers the architectural patterns behind production agentic coding
assistants. The concepts are general and apply across implementations.
Build something, break it, and build it better.*
