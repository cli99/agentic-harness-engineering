# Model Context Protocol (MCP)

MCP is an [open standard](https://modelcontextprotocol.io/) for connecting LLM
applications to external tools and data sources.

### What MCP enables

External **MCP servers** expose tools that the harness discovers and uses at
runtime. Developers can extend the agent by writing MCP servers, without modifying
the harness itself. MCP servers can provide tools, resources (data the model can
read), and prompts.

### Transport types

| Transport | Use case |
|-----------|----------|
| `stdio` | Local server, launched as child process |
| `sse` | Server-Sent Events over HTTP |
| `http` | Standard HTTP POST |

### MCP tool registration

```
Settings specify MCP servers:
  settings.json → mcpServers: [
    { name: "slack", command: "npx @anthropic/mcp-slack", transport: "stdio" },
    { name: "github", url: "https://...", transport: "http" }
  ]

At startup:
  1. Load MCP configs from all scopes (enterprise, user, project, plugin)
  2. Deduplicate servers by signature (command/URL) — prevents duplicates
  3. Connect to each server → handshake → fetch tool list
  4. Register tools as: mcp__{server_name}__{tool_name}
  5. Merge into tool pool (built-in tools win on name collision)
```

### Environment variable expansion

MCP configs support `${ENV_VAR}` substitution in commands, URLs, and headers:

```json
{
  "command": "npx mcp-server --token ${API_TOKEN}",
  "url": "https://${MCP_HOST}/mcp",
  "headers": { "Authorization": "Bearer ${MCP_TOKEN}" }
}
```

This lets users configure secrets without hardcoding them in settings files.

### Configuration scopes

MCP servers are loaded from all scopes and merged (additive, with dedup):

- **Enterprise** — centrally managed, lowest precedence
- **User** — ~/.claude/settings.json
- **Project** — .claude/settings.json
- **Plugin** — from installed plugins, deduplicated by signature

Enterprise settings can allowlist/denylist MCP servers by name, command, or URL
pattern.

### Graceful degradation

If an MCP server fails to connect (timeout, crash, auth error), its tools simply
aren't available — the session continues without them. Errors are logged but don't
block startup. This is important for robustness: a flaky MCP server shouldn't
prevent the agent from working.

### MCP tools and deferral

MCP tools are typically deferred (not loaded on turn 1) to save tokens. When the
model needs an MCP tool, it calls ToolSearch to fetch the schema. Some MCP tools
can opt into always-loading via metadata if they're critical to the workflow.
