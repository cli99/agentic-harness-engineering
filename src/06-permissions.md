# Permission and Safety Model

### Permission modes

| Mode | Behavior |
|------|----------|
| Default | Interactive prompts when needed |
| Bypass | Auto-approve everything (explicit opt-in required) |
| Ask | Always prompt, even for reads |
| Plan | Restricted mode — read-only tools only, for planning phases |
| Accept Edits | Auto-approve file edits (trust file modifications) |
| Auto | Classifier-based auto-approval (experimental) |

### Permission check flow

```
Tool call arrives
  │
  ├─ 1. Load rules from ALL sources:
  │     CLI args > enterprise > user settings > project settings > session
  │
  ├─ 2. Check DENY rules → auto-reject if matched
  │
  ├─ 3. Check ALLOW rules → auto-approve if matched
  │
  ├─ 4. Run pre-tool-use permission hooks
  │     (hooks can modify input, approve, or deny)
  │
  ├─ 5. Optionally run auto-classifier
  │     (ML classifier evaluates command safety, can approve/deny/defer)
  │
  └─ 6. Ask user interactively (if still unresolved)
        [Allow] [Allow Always] [Deny]
```

### Permission rule syntax

Rules follow the pattern `ToolName(args)` with glob matching:

```json
{
  "permissions": {
    "allow": [
      "Read",                    // All file reads
      "Glob",                    // All file searches
      "Grep",                    // All content searches
      "Bash(npm test*)",         // npm test and variants
      "Bash(git status)",        // Specific git commands
      "Edit(src/**/*.ts)"        // Edits only in src/ TypeScript files
    ],
    "deny": [
      "Bash(rm -rf*)",           // Destructive deletion
      "Bash(git push --force*)", // Force push
      "mcp__untrusted_server"    // Entire MCP server blocked
    ]
  }
}
```

Rule matching is **tool-specific**. Bash rules understand command structure
(distinguishing `npm test` from `npm run test`). File tool rules use glob patterns
on file paths. MCP server rules match by server name prefix (blocking all tools from
a server).

### Rule source priority

```
1. CLI arguments          (highest priority)
2. Managed/enterprise settings
3. User settings          (~/.claude/settings.json)
4. Project settings       (.claude/settings.json)
5. Session-level rules    (set during conversation)
6. Command-level rules    (from slash commands)
```

### Denial tracking

The harness tracks repeated user denials. If a user denies the same tool pattern
multiple times, the system avoids re-prompting for the same action — it auto-denies
instead. This prevents the agent from pestering the user with the same permission
request in a loop.

### Per-tool permission checking

Each tool implements its own permission logic for domain-specific checks:

- **Bash** — validates command safety, checks sandbox rules, analyzes git commands
- **File tools** — normalize and expand paths (resolving `~` and relative paths)
  before matching, so rules can't be bypassed with path tricks
- **Agent** — delegates to subagent context, restricts available tools
- **MCP tools** — checks MCP server trust level

Permission decisions include not just allow/deny but also **modified input** — hooks
can rewrite a tool call's parameters before it executes (e.g., adding `--dry-run` to
a dangerous command).
