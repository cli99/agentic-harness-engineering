# Key Takeaways

1. **The model drives, the harness executes.** Never build routing logic. Give the
   model tools and let it decide. The "intelligence" is in the model, not the harness.

2. **Tool descriptions are your best instruction channel.** Detailed, specific tool
   descriptions shape model behavior more than anything else.

3. **The agentic loop is simple; everything else is engineering.** The core is a
   while loop. Streaming, permissions, compaction, subagents, hooks, MCP, plugins,
   sandboxing — these are all engineering around that loop.

4. **Context management is the hard problem.** Getting the right information into
   the context window at the right time — via compaction, deferred loading, system
   reminders, and memory — is where most complexity lives.

5. **Security is defense in depth.** Seven layers: prompt instructions, permissions,
   classifiers, hooks, sandboxing, token limits, audit logging.

6. **Streaming tool execution is a major optimization.** Don't wait for the full
   response — start executing tools as their blocks complete. Run concurrent-safe
   tools in parallel.

7. **Start minimal, iterate.** A working 60-line agent with 2 tools beats a
   complex framework with no API client. Build the loop first, then add layers.
