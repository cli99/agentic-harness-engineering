# Subagent Architecture

### What subagents are

Subagents are child agent processes that get:
1. A **fresh conversation** (clean context window)
2. A **focused system prompt** for their specific task
3. A **restricted tool set** (no recursive agents, no user interaction)
4. Optionally a **different model** (cheaper/faster for simple tasks)
5. Optionally an **isolated git worktree**

The parent receives only the final result — all intermediate tool calls stay in
the child's context, protecting the parent from context pollution.

### Agent input (user-observable from Claude Code)

```
{
  description: "3-5 word task description",
  prompt: "Full task description for the agent",
  subagent_type: "Explore" | "Plan" | "general-purpose" | ...,
  model: "sonnet" | "opus" | "haiku",
  run_in_background: true/false,
  isolation: "worktree",
}
```

### Agent type tool restrictions

Different agent types get different tool sets. The restriction model uses a
**denylist** (block specific tools), not a positive allowlist — agents inherit
all tools except the ones explicitly blocked:

- **Explore agents** — Primarily read-only (search, grep, read). Some bash
  commands allowed (ls, git log, find) but file modification blocked. Project
  instruction files are omitted from the system prompt to save context.
- **Plan agents** — Similar to Explore but focused on architecture analysis.
- **General agents** — Almost everything: read, write, edit, search, bash, web.
- **Custom agents** — User-defined via markdown frontmatter with explicit tool
  restrictions and custom system prompts.
- **All agents are blocked from:** spawning their own sub-agents, asking the user
  questions, or controlling planning mode.

### Model tier strategy

Agents support model overrides for cost/speed tradeoffs:

- **Haiku** for fast, cheap searches (Explore agents often default to this)
- **Sonnet** for planning and verification (inherit from parent)
- **Opus** only when necessary (not the default for subagents)
- **`model: "inherit"`** uses whatever the parent agent is using

This lets you run 5 parallel Explore agents on Haiku for the cost of one Opus call.

### Worktree isolation

For agents that modify files, the harness creates an isolated git worktree:

```bash
git worktree add /tmp/agent-worktree-{hash} -b agent/task-{hash}
```

The agent works in the isolated copy. If it produces useful changes, they live on
that branch. If not, the worktree is cleaned up.

### Background execution

Agents can run in background so the user isn't blocked. There's typically an
auto-background timer — if an agent has been running for a while, it automatically
moves to background.

### Multi-agent teams

Agents can communicate with each other via messaging tools:

```
Parent Agent (coordinator)
  ├── Create team
  ├── Spawn Agent A with task 1
  ├── Spawn Agent B with task 2
  └── Send message to Agent A asking for findings
```

### Agent-specific MCP servers

Agents can define their own MCP servers (inline in frontmatter or by name reference).
Inline servers are connected at agent startup and cleaned up when the agent finishes.
Named references share the parent's MCP clients and persist beyond the agent.

### Context isolation (nuances)

Agents get a "fresh conversation" but not complete isolation:
- They inherit prompt cache prefixes from the parent (for performance)
- They can share MCP server connections with the parent
- Their costs roll up to the parent session
- They do NOT see the parent's conversation history
