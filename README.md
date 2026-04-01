# Agentic Harness Engineering

**From zero to expert-level understanding of how agentic coding assistants work.**

<p align="center">
  <a href="https://cli99.github.io/agentic-harness-engineering/"><strong>Read the Book Online</strong></a>
</p>

---

This book teaches the architecture, patterns, and engineering behind systems like Claude Code, Codex CLI, Cursor, and similar agentic AI tools. It covers:

- **The agentic loop** and how it really works in production
- **Tool system design** including the exact-match edit pattern and deferred loading
- **Streaming tool execution** with concurrency control
- **Multi-layer context compaction** (5 strategies, cheapest to most expensive)
- **Permission and safety models** with defense in depth
- **Subagent architecture** with isolation and model routing
- **Memory systems** for cross-conversation persistence
- **Model Context Protocol (MCP)** for dynamic tool registration
- **Hooks and skills** for user-defined extensibility
- **Security and sandboxing** at the OS level
- **A practical build roadmap** from 60-line MVP to production system

## Reading

**Online:** [cli99.github.io/agentic-harness-engineering](https://cli99.github.io/agentic-harness-engineering/)

**On GitHub:** Browse the [`src/`](src/) directory directly. Each chapter is a standalone markdown file.

**Locally:**

```bash
# Install mdBook (requires Rust)
cargo install mdbook

# Serve with live reload
mdbook serve

# Or just build
mdbook build
```

## Structure

```
src/
├── introduction.md                  # Start here
│
│  Part I: Foundations
├── 01-what-is-a-harness.md
├── 02-the-core-loop.md
├── 03-system-prompt-engineering.md
│
│  Part II: Tools & Execution
├── 04-tool-system-design.md
├── 05-conversation-state-machine.md
├── 06-permissions.md
├── 07-streaming.md
│
│  Part III: Scale & Intelligence
├── 08-context-window-management.md
├── 09-subagent-architecture.md
├── 10-memory.md
├── 11-mcp.md
├── 12-hooks-and-skills.md
│
│  Part IV: Production
├── 13-security.md
├── 14-cost-tracking.md
├── 15-plugins.md
├── 16-remote-execution.md
├── 20-model-routing.md              # Multi-model selection and fallback
├── 19-observability.md              # Tracing, metrics, debugging
├── 21-input-handling.md             # Vim mode, keybindings, slash commands
│
│  Part V: Build
├── 17-building-your-own.md          # Roadmap + working code
├── 18-key-takeaways.md
│
│  Appendices
├── appendix-a-pseudocode.md
└── appendix-b-visualizations.md
```

## What this book is

An educational guide about **general agentic design patterns** based on publicly documented APIs, user-observable behavior, and standard software engineering practices. All API examples use the [public Anthropic Messages API](https://docs.anthropic.com/en/api/messages).

## Contributing

Found an error? Want to add a chapter? PRs welcome. Please keep contributions focused on general patterns rather than implementation details of specific proprietary systems.

## License

[CC BY-NC-SA 4.0](LICENSE) — Share and adapt with attribution, non-commercial use only.
