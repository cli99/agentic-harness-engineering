# Building Your Own

### Phase 1: Minimal viable agent (1-2 days)

```
Goal: A CLI that takes a prompt, calls the API with tools, and executes them.

Components:
1. API client (use the official Anthropic SDK — handles streaming, auth, retries)
2. System prompt (hardcoded string with basic instructions)
3. Three tools: read_file, write_file, bash
4. The agentic loop (while tool_use, execute and loop)
5. Permission: prompt for everything

Skip: streaming UI, memory, subagents, MCP, sandboxing, compaction
```

### Phase 2: Usable tool (1 week)

```
Add:
1. Streaming output (parse SSE → render text as it arrives)
2. Full tool set (edit with exact-match, glob, grep)
3. Instruction file loading (find and inject project instructions)
4. Git context (capture git status/branch at session start)
5. Session persistence (save/resume conversations)
6. Basic permissions (auto-allow reads, prompt for writes/bash)
7. Token tracking (count input/output per turn)
```

### Phase 3: Production quality (2-4 weeks)

```
Add:
1. Multi-layer compaction (at minimum: auto-compact + reactive-compact)
2. Streaming tool execution (execute tools as they stream in)
3. Subagent spawning (fresh context, parallel execution, model routing)
4. Sandboxing (OS-level command restriction)
5. Memory system (persistent cross-conversation typed memories)
6. Deferred tool loading (reduce prompt token usage)
7. Rich terminal UI (markdown rendering, diffs, spinners)
8. Hook system (user-defined event handlers)
9. Error recovery (fallback models, prompt-too-long handling)
```

### Phase 4: Ecosystem (ongoing)

```
Add:
1. MCP support (connect to external tool servers)
2. IDE integration (VS Code / JetBrains extensions via MCP)
3. Skill/slash command system (bundled + user-defined + plugins)
4. Multi-agent teams (agent communication and coordination)
5. Remote execution (run agent in cloud, interact locally)
6. Plugin architecture (marketplace, manifest validation)
7. Observability (cost tracking, performance profiling)
8. Feature gating (conditional compilation for different builds)
```

### Example: Minimal agent in Python (~60 lines)

This uses only the [public Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python):

```python
import anthropic

client = anthropic.Anthropic()

tools = [
    {
        "name": "read_file",
        "description": "Read a file. Parameter: file_path (string, required)",
        "input_schema": {
            "type": "object",
            "properties": {"file_path": {"type": "string"}},
            "required": ["file_path"],
        },
    },
    {
        "name": "bash",
        "description": "Run a shell command. Parameter: command (string, required)",
        "input_schema": {
            "type": "object",
            "properties": {"command": {"type": "string"}},
            "required": ["command"],
        },
    },
]


def execute_tool(name: str, tool_input: dict) -> str:
    if name == "read_file":
        with open(tool_input["file_path"]) as f:
            return f.read()
    elif name == "bash":
        import subprocess
        result = subprocess.run(
            tool_input["command"], shell=True,
            capture_output=True, text=True, timeout=120
        )
        return result.stdout + result.stderr
    return f"Unknown tool: {name}"


def agent_loop(user_message: str) -> None:
    messages = [{"role": "user", "content": user_message}]

    while True:
        response = client.messages.create(
            model="claude-sonnet-4-6-20250514",
            max_tokens=16384,
            system="You are a coding assistant. Use tools to help the user.",
            tools=tools,
            messages=messages,
        )

        for block in response.content:
            if block.type == "text":
                print(block.text)

        if response.stop_reason == "end_turn":
            break

        messages.append({"role": "assistant", "content": response.content})
        tool_results = []
        for block in response.content:
            if block.type == "tool_use":
                print(f"  [Executing {block.name}...]")
                result = execute_tool(block.name, block.input)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": result,
                })
        messages.append({"role": "user", "content": tool_results})


agent_loop("Read main.py and explain what it does")
```

That's ~60 lines and it's a working agentic loop. Everything in this document is
refinement on top of this core pattern.
