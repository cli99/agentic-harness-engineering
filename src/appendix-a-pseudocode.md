# Appendix A: Patterns in Pseudocode

The following pseudocode illustrates the key patterns described in this guide.
These are language-agnostic design recipes. All API interactions follow the publicly
documented [Anthropic Messages API](https://docs.anthropic.com/en/api/messages).

---

### A1. SSE Stream Parser

```
// SSE protocol: each event is two lines + a blank separator
//   event: <event_type>
//   data: <json_payload>
//   (blank line)

function parse_sse_stream(http_response) -> yields events:
    current_event_type = null
    tool_json_buffers = {}              // index → accumulated string

    for each line in http_response:
        if line starts with "event: ":
            current_event_type = line[7:]
            continue
        if line starts with "data: ":
            payload = JSON.parse(line[6:])

            switch current_event_type:
                "content_block_start":
                    if payload.content_block.type == "tool_use":
                        tool_json_buffers[payload.index] = ""
                        yield ToolUseStart(payload.index, block.id, block.name)

                "content_block_delta":
                    if delta.type == "text_delta":
                        yield TextDelta(delta.text)      // render NOW
                    if delta.type == "input_json_delta":
                        tool_json_buffers[payload.index] += delta.partial_json

                "content_block_stop":
                    yield ToolUseComplete(payload.index)

                "message_delta":
                    yield TokenUsage(payload.usage)
                    if payload.delta.stop_reason:
                        yield MessageDone(payload.delta.stop_reason)

            current_event_type = null
```

---

### A2. Streaming Tool Executor with Concurrency

```
READ_ONLY_TOOLS = { "Read", "Glob", "Grep", "WebSearch", "WebFetch" }

class StreamingToolExecutor:
    pending_tools = []       // ordered: {id, name, input, status, result}

    function add_tool(id, name, input_json):
        tool = { id, name, input_json, status: QUEUED }
        pending_tools.append(tool)
        async_start(try_execute(tool))

    function try_execute(tool):
        wait_until(can_execute(tool))
        tool.status = EXECUTING
        try:    tool.result = execute(tool.name, tool.input_json)
        catch:  tool.result = error; tool.is_error = true
        tool.status = COMPLETED

    function can_execute(tool):
        executing = [t for t in pending_tools if t.status == EXECUTING]
        if executing is empty: return true
        if tool.name in READ_ONLY_TOOLS:
            return all(t.name in READ_ONLY_TOOLS for t in executing)
        return false         // mutation tool waits for all to finish

    function collect_results_in_order():
        wait_for_all(pending_tools)
        return pending_tools in SUBMISSION order (not completion order)
```

---

### A3. Edit Tool — Exact String Replacement

```
function edit_file(file_path, old_string, new_string, replace_all=false):
    if file_path NOT in previously_read_files:
        return ERROR("You must Read the file before editing it")

    content = read_file(file_path)
    count = count_occurrences(content, old_string)

    if count == 0:
        return ERROR("old_string not found")
    if count > 1 AND NOT replace_all:
        return ERROR("old_string appears {count} times. Provide more context.")
    if old_string == new_string:
        return ERROR("strings are identical")

    new_content = replace(content, old_string, new_string, replace_all)
    write_file(file_path, new_content)
    return SUCCESS
```

---

### A4. Permission Rule Engine

```
function check_permission(tool_name, tool_input):
    input_string = extract_matchable_input(tool_name, tool_input)
    //  Bash → command string, Read → file_path, Grep → pattern

    for rule in deny_rules:
        if glob_match(rule, tool_name, input_string): return DENY
    for rule in allow_rules:
        if glob_match(rule, tool_name, input_string): return ALLOW
    return ASK   // default: prompt the user
```

---

### A5. Auto-Compaction

```
function check_and_compact(messages, context_window):
    estimated = estimate_tokens(messages)    // ~4 chars per token
    threshold = context_window * 0.67        // trigger before it's urgent

    if estimated < threshold: return messages  // no action needed

    old_messages = messages[0 .. -4]           // everything except recent
    recent = messages[-4 ..]                   // keep recent in full

    summary = call_api("Summarize this conversation concisely", old_messages)

    return [
        { role: "user",      content: "[Summary: {summary}]" },
        { role: "assistant",  content: "Understood, continuing." },
        ...recent
    ]
```

---

### A6. Subagent Spawning

```
function spawn_subagent(prompt, agent_type, model):
    allowed_tools = get_tools_for_type(agent_type)  // restricted set
    system = "You are a focused agent. Work autonomously."
    messages = [{ role: "user", content: prompt }]

    // Run a fresh agentic loop to completion
    for iteration in 1..MAX:
        response = call_api(model, system, allowed_tools, messages)
        if response.stop_reason == "end_turn": break
        results = execute_tools(response.tool_uses)
        messages.append(assistant_message)
        messages.append(tool_results)

    return response.final_text  // only this goes back to parent
```

---

### A7. Hook Execution Pipeline

```
// Exit code convention:
//   0 = allow,  2 = modify (new input on stdout),  other = block

function run_pre_tool_hooks(tool_name, tool_input):
    current_input = copy(tool_input)

    for hook in settings.hooks.PreToolUse:
        if hook.matcher AND tool_name != hook.matcher: continue
        result = run_shell(hook.command, env={TOOL_NAME, TOOL_INPUT})

        switch result.exit_code:
            0:    continue                                  // allow
            2:    current_input = json_parse(result.stdout)  // modify
            else: return BLOCKED(result.stderr)              // block

    return ALLOWED(current_input)
```

---

### A8. Full Agent Loop — Putting It All Together

```
function main():
    system_prompt = build_system_prompt(
        base_instructions,
        tool_descriptions,
        load_instruction_files(),
        git_status_snapshot(),
        current_date, os, shell,
    )
    tools = assemble_tool_pool(built_in_tools, mcp_tools)
    permissions = load_permission_rules(settings)
    hooks = load_hooks(settings)
    messages = []

    // REPL
    loop:
        user_input = read_from_terminal()
        messages.append({ role: "user", content: user_input })

        // AGENTIC TURN
        loop:
            // 1. Compaction check
            if estimate_tokens(messages) > compact_threshold:
                messages = auto_compact(messages)

            // 2. Stream API call
            for event in call_api_streaming(system_prompt, tools, messages):
                if TextDelta:      print(event.text)
                if ToolUseComplete: queue_tool_execution(event)

            // 3. Permission check + hooks + execute
            for each queued tool:
                if permissions.check(tool) == DENY: add_error_result()
                else if hooks.run_pre(tool) == BLOCKED: add_error_result()
                else: execute and add_result()

            messages.append(assistant_message)
            if stop_reason == "end_turn": break
            messages.append(tool_results)
            // loop back to compaction check
```
