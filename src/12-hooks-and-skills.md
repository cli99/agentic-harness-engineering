# Hooks, Skills, and Extensibility

### Hooks: Event-driven automation

Hooks are user-defined automation that executes at specific harness events.

### Hook event categories

| Category | Examples | Can block? |
|----------|----------|-----------|
| **Tool lifecycle** | Before/after tool execution, on failure | Yes (pre) |
| **Permission** | Before permission dialog, on denial | Yes |
| **Session** | Session start/end, setup | No |
| **Compaction** | Before/after context compaction | No |
| **Agent lifecycle** | Subagent start/stop | No |
| **File system** | Working directory change, file modified, worktree create | No |
| **Configuration** | Settings change, instructions loaded | No |
| **User input** | When user submits a message | Yes |

### Hook types

**1. Command hooks** — Shell scripts:
```json
{
  "type": "command",
  "command": "eslint --fix $FILE",
  "timeout": 30,
  "async": false
}
```

**2. Prompt hooks** — LLM evaluation:
```json
{
  "type": "prompt",
  "prompt": "Check if this change follows our coding standards",
  "model": "haiku"
}
```

**3. Agent hooks** — Full agentic verification:
```json
{
  "type": "agent",
  "prompt": "Verify this code change doesn't break any tests"
}
```

**4. HTTP hooks** — External webhooks:
```json
{
  "type": "http",
  "url": "https://ci.internal/webhook",
  "headers": { "Authorization": "Bearer $CI_TOKEN" }
}
```

### Hook configuration

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "validate-bash-command.sh"
          }
        ]
      }
    ]
  }
}
```

### Matcher syntax

The `matcher` field filters which tools trigger the hook:

- `"Bash"` — only the Bash tool
- `"Edit|Write"` — Edit or Write tools (pipe-separated)
- `""` or omitted — all tools

### Hook execution details

**Pre-tool hooks** can:
- **Block** execution (non-zero exit code)
- **Modify** tool input (return updated input as JSON on stdout)
- **Override permission** (set a permission decision directly, bypassing the
  normal check)

**Post-tool hooks** are fire-and-forget — they can observe results and trigger
side effects, but can't block or modify.

**Async hooks** run in background without blocking the conversation:
```json
{
  "type": "command",
  "command": "run-slow-lint.sh",
  "async": true,
  "timeout": 60
}
```
Async hooks can optionally "rewake" the model when they complete (exit code 2),
injecting their output back into the conversation.

**Other details:**
- Hooks require workspace trust to execute
- Hook input is JSON with tool name, tool input, and event context
- Hook output uses JSON schemas (not just exit codes)
- `once: true` removes the hook after its first execution

### Skills: Slash commands

Skills are reusable prompt templates invoked via `/command` syntax (e.g., `/commit`,
`/review-pr`, `/simplify`).

**Sources of skills:**
1. **Bundled** — shipped with the harness (some are feature-gated)
2. **User-created** — markdown files with YAML frontmatter in a skills directory
3. **Plugin-provided** — from installed plugins
4. **MCP-generated** — auto-created from MCP tool definitions

**Skill frontmatter example:**
```markdown
---
name: deploy
description: Deploy the current branch to staging
allowedTools: [Bash, Read]
model: sonnet
context: fork
---

Deploy the current branch to staging:
1. Run the test suite first
2. Build and push the Docker image
3. Verify the deployment health check
```

Key frontmatter fields:
- `allowedTools` — restrict which tools the skill can use (independent from
  agent tool restrictions)
- `model` — override the model for this skill
- `context: fork` — run the skill in a subagent with isolated context (useful
  for skills that do heavy research without polluting the main conversation)

Skills are not hard-coded logic — the model still drives execution based on the
skill's prompt template. The skill system is a **prompt expansion** mechanism:
`/deploy staging` becomes a full prompt injected into the conversation.
