# The Core Loop

The most important thing to understand is the **agentic loop**. Every agentic coding
assistant is, at its core, a while loop — but production implementations are more
sophisticated than the textbook version.

### The simplified algorithm

```
function agenticLoop(userMessage):
    messages = [...history, {role: "user", content: userMessage}]

    while true:
        response = callAPI(systemPrompt, tools, messages)

        if response.stopReason == "end_turn":
            renderOutput(response.text)
            break

        if response.stopReason == "tool_use":
            for each toolCall in response.toolUseCalls:
                if not permitted(toolCall):
                    result = {error: "permission denied"}
                else:
                    result = executeTool(toolCall.name, toolCall.input)
                messages.append({role: "tool", id: toolCall.id, content: result})
            continue
```

### Production architecture: Async Generator Pattern

In production harnesses, the loop is implemented as a **stateful async generator**
that yields streaming events as they arrive:

```
submit_message(prompt)
  │
  ├─ process_user_input()      // Handle slash commands, attachments, model overrides
  ├─ append to messages        // Add user message to conversation state
  ├─ save to transcript        // Persist for session resume
  │
  └─ query_loop() async generator (while true):
       │
       ├─ PRE-API COMPACTION (multi-layer):
       │   1. Snip long outputs     — trim middle of huge tool results
       │   2. Clear old tool uses   — API-side cached replacement
       │   3. Incremental summary   — progressively summarize older turns
       │   4. Full summary          — summarize entire conversation
       │
       ├─ CALL MODEL (streaming):
       │   for each event in stream_api_call(...):
       │     ├─ Text deltas → yield immediately to UI
       │     ├─ Tool use blocks → feed to streaming tool executor
       │     └─ Completed tool results → yield as they finish
       │
       ├─ ERROR RECOVERY:
       │   ├─ prompt-too-long → try compaction → retry → fail
       │   ├─ max-output-tokens → escalate output cap → multi-turn retry
       │   ├─ model-error → fallback model switch
       │   └─ media-error → surface to user
       │
       └─ TERMINAL CONDITIONS:
           ├─ completed          — natural end_turn
           ├─ max_turns          — user-configured limit
           ├─ aborted            — user interrupt (Ctrl+C)
           ├─ prompt_too_long    — context exceeded after all recovery
           ├─ model_error        — API exception
           └─ hook_prevented     — a stop hook blocked progression
```

### Key insight: Streaming tool execution

The real harness doesn't wait for the full API response before executing tools. It
begins tool execution as soon as each tool_use block finishes streaming in:

```
API stream in progress...
  ├─ Text: "Let me check both files." ──→ render immediately
  ├─ ToolUse block 1 complete ──→ start executing Read("/a.rs") immediately
  ├─ ToolUse block 2 complete ──→ start executing Read("/b.rs") in parallel
  └─ Message complete ──→ collect results, continue loop

Concurrency rules:
  - Read-only/search tools → run in parallel
  - Write/mutation tools → exclusive execution
  - Results emitted in order received (buffered)
```

Importantly, concurrency safety is **per-tool declared**, not categorical. Each tool
declares `is_concurrent_safe(input)` — it's a function of the input because the same
tool can be safe for some inputs and unsafe for others (e.g., `Bash("git status")`
is read-only, `Bash("rm -rf /")` is not).

### Tool result budgeting

Before any compaction strategy runs, the harness applies **per-result size limits**.
Individual tool results that exceed a per-tool threshold are truncated or persisted
to a temp file (the model receives a file reference instead). This happens silently
before the model sees the results, preventing any single tool output from dominating
the context window.

### Thinking block constraints

When using models that support extended thinking (chain-of-thought):
- Thinking blocks cannot be the last block in a message
- Thinking blocks are tied to an assistant trajectory (must be followed by tool_use
  or end_turn)
- Thinking block formats are model-specific (signatures vary between models)

When switching models (fallback), thinking blocks from the original model must be
stripped before retrying — the fallback model can't interpret another model's
thinking format.

### Fallback model pattern

When the primary model fails (streaming error on first attempt), the harness
switches to a fallback model transparently:

1. Switch to fallback model
2. Clean up orphaned assistant content
3. Clear tool execution state
4. Strip thinking blocks (model-bound signatures don't transfer)
5. Yield a system message explaining the switch
6. Retry the same turn with clean history
