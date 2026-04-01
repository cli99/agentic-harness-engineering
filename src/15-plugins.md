# Plugin Architecture

### Plugin structure

Plugins use a nested directory convention:

```
.claude-plugin/
├── plugin.json            // Plugin manifest (name, version, capabilities)
├── marketplace.json       // Marketplace metadata (category, tags, source)
├── commands/              // CLI commands / skills the plugin adds
├── agents/                // Agent definitions
├── hooks/                 // Hook registrations
└── lsp-servers/           // Language server definitions (for IDE support)
```

The manifest and marketplace metadata are separate files — the manifest describes
what the plugin *does*, while marketplace metadata describes how it's *distributed*.

### Plugin sources

| Source | Description |
|--------|-------------|
| Marketplace | Published plugins (name@marketplace), version-pinned |
| Local | Directory passed via CLI flag (session-only) |
| Builtin | Shipped with the harness |

### Plugin deduplication

When plugins are loaded from multiple sources, duplicates are detected by
**signature** (command array or URL, normalized). The first-loaded version wins.
This prevents accidentally running the same MCP server or tool twice from different
plugin sources.

### Plugin trust model

- Marketplace plugins require source organization verification
- Official marketplace names are **guarded** — unauthorized plugins can't
  impersonate official marketplaces (homograph attack protection)
- Local plugins require explicit trust confirmation
- Plugins run with the same permissions as the user
- Plugin hooks are subject to the same trust checks as user hooks
- Plugin-provided MCP servers follow the same permission rules as user-configured ones

### Plugin capabilities

Plugins can provide:
- **Commands/Skills** — Slash commands available via `/command` syntax
- **Agents** — Custom agent types with specific tools and system prompts
- **Hooks** — Event handlers for any hook event category
- **MCP servers** — External tool servers, deduplicated against user-configured ones
- **LSP servers** — Language server protocol support for IDE integration
- **User configuration** — Declared config schemas (some sensitive, stored securely)
