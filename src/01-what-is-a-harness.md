# What is a Harness?

A **harness** is the runtime scaffolding that wraps a large language model (LLM) and
gives it the ability to *act* in the real world. Without a harness, an LLM can only
generate text. With a harness, it can:

- Read and write files on your machine
- Execute shell commands
- Search codebases
- Browse the web
- Manage git repositories
- Spawn sub-processes
- Interact with external APIs (Slack, GitHub, databases, etc.)

The harness is **not** the model. The model is the brain; the harness is the body.
Claude Code, Codex CLI, Cursor, Windsurf, Aider — these are all harnesses built
around different LLMs.

### Key insight

The model decides *what* to do. The harness decides *how* to do it, *whether* to
allow it, and *what context* to provide. This separation is fundamental.

```
┌───────────────────────────────────────────────────────┐
│                       HARNESS                          │
│                                                        │
│  ┌──────────┐  ┌──────────┐  ┌─────────┐  ┌────────┐  │
│  │  System   │  │  Tool    │  │Permission│  │  Cost  │  │
│  │  Prompt   │  │Execution │  │  Gate    │  │Tracker │  │
│  └────┬─────┘  └────┬─────┘  └────┬────┘  └───┬────┘  │
│       │             │             │            │       │
│  ┌────▼─────────────▼─────────────▼────────────▼───┐   │
│  │              Conversation Loop                   │   │
│  │   user msg → compaction → API call → stream →    │   │
│  │   tool execution → permission check → loop       │   │
│  └──────────────────┬──────────────────────────────┘   │
│                     │                                  │
│  ┌──────────────────▼──────────────────────────────┐   │
│  │  ┌─────────┐  ┌──────┐  ┌───────┐  ┌────────┐  │   │
│  │  │  Hooks  │  │Memory│  │ MCP   │  │Plugins │  │   │
│  │  └─────────┘  └──────┘  └───────┘  └────────┘  │   │
│  └─────────────────────────────────────────────────┘   │
│                     │                                  │
│  ┌──────────────────▼──────────────────────────────┐   │
│  │         Anthropic Messages API (HTTP/SSE)        │   │
│  └─────────────────────────────────────────────────┘   │
└───────────────────────────────────────────────────────┘
```
