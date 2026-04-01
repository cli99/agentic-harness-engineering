# Tool System Design

Tools are the harness's interface to the real world.

### The tool factory pattern

In well-designed harnesses, every tool is created through a factory that applies
safe defaults. The key insight is **fail-closed defaults** — if a tool doesn't
explicitly declare itself safe, it's treated as unsafe:

```
function build_tool(definition) -> Tool:
    return merge(SAFE_DEFAULTS, definition)

SAFE_DEFAULTS:
    is_enabled:          true
    is_concurrent_safe:  false      // fail-closed: assume NOT safe for parallel
    is_read_only:        false
    is_destructive:      false
    check_permissions:   always_allow
```

### The tool interface — key capabilities

A well-designed tool system gives each tool a rich interface beyond just "name +
execute":

```
Tool interface (conceptual):

  METADATA
    name                        // "Read", "Bash", "Agent", etc.
    aliases                     // alternative names
    search_hint                 // keywords for deferred tool discovery
    should_defer                // not loaded until explicitly requested
    description(input)          // dynamic description for the model

  EXECUTION
    call(args, context)         // the actual tool logic
    input_schema                // JSON Schema for input validation

  BEHAVIORAL FLAGS
    is_concurrent_safe(input)   // can run in parallel with other tools?
    is_read_only(input)         // pure read operation?
    is_destructive(input)       // could cause data loss?
    is_enabled()                // available in current environment?

  PERMISSIONS
    check_permissions(input)    // returns allow / deny / ask
    validate_input(input)       // schema + semantic validation
    get_path(input)             // file path for rule matching

  RENDERING (for terminal UI)
    render_tool_use(input)      // how to display "calling this tool"
    render_tool_result(output)  // how to display the result
    render_progress(progress)   // live progress updates

  RESULT HANDLING
    max_result_size             // persist to disk if result is too large
    is_result_truncated(output) // did we cut the output short?
```

Key design principles:
- **Fail-closed defaults:** `is_concurrent_safe` defaults to false. A new tool
  that forgets to declare itself safe will run sequentially (slow but correct).
- **Input-dependent flags:** `is_read_only(input)` takes the input because some
  tools are read-only for certain inputs (e.g., `Bash("git status")` vs `Bash("rm -rf /")`)
- **Large result handling:** When output exceeds `max_result_size`, the harness
  persists it to a temp file and gives the model a file reference instead. Exception:
  the Read tool sets this to infinity to avoid circular read-from-disk issues.
- **Semantic validation:** Beyond JSON Schema validation, tools implement
  `validate_input()` for semantic checks (e.g., Edit verifies the old_string
  actually exists in the file before attempting replacement).

### What context do tools have access to?

Tools don't execute in a vacuum. The harness passes a rich execution context:

- **Abort signal** — lets the user cancel a running tool (Ctrl+C)
- **Permission context** — current permission mode and rules
- **File state cache** — avoids redundant reads of recently-accessed files
- **Progress callback** — tools emit intermediate updates (e.g., search results
  streaming in, file upload progress) that render live in the terminal
- **Terminal dimensions** — tools can format output responsively

### Tool categories

A production agentic harness typically has tools in these categories. The names
below are representative — observable by any user of Claude Code or similar tools:

| Category | Example Tools | Always Loaded? |
|----------|--------------|----------------|
| **File I/O** | Read, Write, Edit | Yes |
| **Search** | Glob (find files), Grep (search content) | Yes |
| **Execution** | Bash (shell commands) | Yes |
| **Orchestration** | Agent (spawn subagents) | Yes |
| **Interaction** | AskUserQuestion | Yes |
| **Task tracking** | TaskCreate, TaskUpdate, TaskList | Some deferred |
| **Web access** | WebSearch, WebFetch | Deferred |
| **Notebook** | NotebookEdit | Deferred |
| **Planning** | EnterPlanMode, ExitPlanMode | Deferred |
| **Isolation** | Worktree tools (git worktree) | Varies |
| **Scheduling** | Cron/trigger tools | Deferred |
| **MCP** | Dynamically registered from MCP servers | Varies |
| **Meta** | ToolSearch (fetch deferred schemas), Skill | Yes |

### Tool assembly pipeline

```
get_all_tools()                          // All tools for current environment
  │  ├─ Feature-gated tools (conditional on build/environment)
  │  └─ Lazy-loaded tools (to break circular dependencies)
  │
  ▼
filter_by_permissions(tools, context)    // Remove denied tools
  │  └─ Remove blanket-denied tools
  │
  ▼
merge_with_mcp_tools(built_in, mcp)     // Combine with MCP tools
  │  ├─ Deduplicate by name (built-in wins on collision)
  │  └─ Sort for prompt cache stability
  │
  ▼
Final tool array sent to API
  ├─ Non-deferred: Full schema included
  └─ Deferred: Name only in system-reminder tag
```

### Deferred tool loading

To save tokens, tools marked as deferred are NOT sent to the API on turn 1.
Instead, only their names appear in a system-reminder block. When the model needs
one, it calls a meta-tool (like ToolSearch) that returns the full schema:

```
Model sees in system-reminder:
  "The following deferred tools are available via ToolSearch:
   WebSearch, WebFetch, TaskCreate, NotebookEdit, ..."

Model calls: ToolSearch({ query: "select:WebSearch,WebFetch" })

Harness returns: Full JSON schemas for those tools

Model can now call WebSearch and WebFetch with proper parameters.
```

This can save thousands of tokens per turn while keeping many tools available.

### The Edit tool: exact string replacement

A critical design choice — use **exact string replacement** not line numbers:

```json
{
  "name": "Edit",
  "input": {
    "file_path": "/src/app.rs",
    "old_string": "fn process(input: String)",
    "new_string": "fn process(input: &str)"
  }
}
```

Why exact string match?
- Models frequently miscalculate line numbers
- String matching is unambiguous — either it matches or it doesn't
- If the match isn't unique, the tool **errors** and forces more context
- `replace_all: true` for intentional bulk replacements

### Tool descriptions as instruction channels

Tool descriptions are not just documentation — they're system-prompt-level
instructions that heavily shape model behavior:

```
"Read a file from the filesystem.
- The file_path must be absolute, not relative
- When you already know which part you need, only read that part
- This tool can read images (PNG, JPG) — contents are presented visually
- This tool can read PDFs — for large PDFs, provide the pages parameter
- You MUST read a file before editing it
- NEVER use cat/head/tail from Bash when you can use Read"
```
