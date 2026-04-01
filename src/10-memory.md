# Memory and Persistence

### Memory type system

| Type | What it stores | Scope |
|------|---------------|-------|
| **user** | Preferences, role, knowledge | Always private |
| **feedback** | Behavioral corrections and confirmations | Private or team |
| **project** | Ongoing work, goals, incidents | Biased toward team |
| **reference** | Where to find things | Usually team |

### Storage

```
Private memory:  {project-root}/.claude/memory/
Team memory:     {project-root}/.claude/team-memory/  (if team feature enabled)
```

### Memory file format

Each memory is a markdown file with YAML frontmatter:

```markdown
---
name: testing-approach
description: User prefers integration tests over mocks
type: feedback
---

Integration tests must hit a real database, not mocks.
**Why:** Prior incident where mock/prod divergence masked a broken migration.
**How to apply:** When writing tests for database code, always use test DB.
```

The `description` field is critical — it's used to decide relevance in future
conversations, so it should be specific enough to match on.

For `feedback` and `project` types, structure the body as: rule/fact first, then
a **Why:** line (the reason), then a **How to apply:** line. Knowing *why* lets
the agent judge edge cases instead of blindly following the rule.

### Memory index

An index file (e.g., `MEMORY.md`) is always loaded into the system prompt. Each
entry is one concise line (~150 characters). This gives the model awareness of what
memories exist without loading them all.

**File limits:** The index is truncated at 200 lines or 25KB (whichever comes first).
A warning is appended when truncated. Keep the index concise — move detailed content
into individual memory files, not the index.

### What NOT to save

- Code patterns, architecture, file paths (derivable from code)
- Git history (git log is authoritative)
- Debugging solutions (the fix is in the code)
- Anything already in instruction files
- Ephemeral task details

These exclusions apply even when the user explicitly asks. If they ask to save a PR
list or activity summary, the right response is to ask what was *surprising* or
*non-obvious* about it — that's the part worth keeping.

### Memory drift caveat — verify before using

Memories are snapshots in time. **The model must verify before acting:**

- If a memory names a **file path**: check the file exists
- If a memory names a **function or flag**: grep for it
- If the user is about to **act on your recommendation**: verify first

"The memory says X exists" is not the same as "X exists now." Trust current code
over stale memories. Update or remove stale memories rather than acting on them.

### Team memory scoping

In team mode, memory types have different default scopes:
- `user` memories are always private (personal preferences)
- `feedback` can be private or team (team conventions vs personal style)
- `project` biases toward team (shared context about ongoing work)
- `reference` is usually team (shared resource pointers)
