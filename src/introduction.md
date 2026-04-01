# Agentic Harness Engineering

**From zero to expert-level understanding of how agentic coding assistants work.**

This book teaches the architecture, patterns, and engineering behind systems like
Claude Code, Codex CLI, and similar agentic AI tools. It is based on publicly
documented APIs, general software engineering patterns, and user-observable behavior.

## Who is this for?

- Engineers who want to **build** their own agentic coding assistant
- Power users who want to **understand** how their tools work under the hood
- Researchers studying **agentic AI** systems and harness engineering
- Anyone curious about the design patterns behind the next generation of developer tools

## How to read this book

The book is organized in five parts:

**Part I: Foundations** (Chapters 1-3) introduces what a harness is, the core
agentic loop, and system prompt engineering. Start here if you're new to the field.

**Part II: Tools & Execution** (Chapters 4-7) covers tool design, the conversation
state machine, permissions, and streaming. This is the engineering heart of the
harness.

**Part III: Scale & Intelligence** (Chapters 8-12) addresses context window
management, subagents, memory, MCP, and extensibility. These are what separate a
toy agent from a production system.

**Part IV: Production** (Chapters 13-21) covers security, cost tracking, plugins,
remote execution, model routing, observability, and input handling. These are the
concerns that matter when real users depend on your agent.

**Part V: Build** (Chapters 17-18) provides a practical build roadmap from 60-line
MVP to production system, with working code and key takeaways.

**Appendices** provide pseudocode implementations and architecture visualizations
you can reference while building.

## The key insight

> The model decides *what* to do. The harness decides *how* to do it, *whether*
> to allow it, and *what context* to provide.

Everything in this book flows from this separation. The model is the brain; the
harness is the body.

## About the author

**Cheng Li** — [github.com/cli99](https://github.com/cli99)
