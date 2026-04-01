# Remote Execution

### Bridge architecture

A bridge enables remote execution — running the agent on a server while the user
interacts locally:

```
Local CLI ◄──── SSE/WebSocket ────► Remote Session
(bridge)                            (cloud worker)
    │                                    │
    ├─ Send user messages                ├─ Run agentic loop
    ├─ Receive streaming output          ├─ Execute tools
    ├─ Handle permission prompts         ├─ Return results
    └─ Display results locally           └─ Stream back to client
```

### Session lifecycle

1. **Create session** — POST to session API with OAuth credentials; receive a
   session ID and initial context
2. **Establish bridge** — Exchange OAuth token for a worker JWT; open SSE
   transport for persistent streaming
3. **Execute** — Remote worker runs the agentic loop; streams results back
4. **Teardown** — Session cleaned up on disconnect or timeout

The session ID is separate from the execution context — this enables flexible
redirection, resource allocation, and session recovery after disconnects.

### Connection resilience

Production bridges need robust reconnection:

**Token refresh:** Worker JWTs have expiration times. The bridge schedules proactive
refresh before expiry (typically ~5 minutes ahead) to prevent transient disconnects.

**Reconnection strategy:**
- Permanent errors (401 unauthorized, epoch mismatch) → stop immediately
- Transient errors (network timeout, server restart) → exponential backoff
  (starting ~2s, capping at ~2 minutes)
- "Session not found" errors get limited retries (can occur during server-side
  compaction)

**Liveness monitoring:** Periodic pings (~30s interval) detect dead connections
without waiting for message timeouts. If pong doesn't arrive, force-reconnect.

### Epoch management

Each JWT refresh increments an epoch counter on the server. This prevents
split-brain scenarios: if a client obtains a new token but the server hasn't
registered the update, the epoch mismatch causes rejection. This guarantees
alignment between token and session state at all times.

### Remote permission handling

When the remote agent needs permission, it sends a control message through the
bridge to the local client:

```
Remote agent → control_request(tool_name, tool_input, request_id) → Bridge
Bridge → prompt user locally → control_response(allow/deny, request_id) → Remote
```

Each request has a unique ID, allowing concurrent permission prompts without
collision. When a session is cancelled, all pending permission requests are
automatically denied.

### Spawn modes

Bridges support different isolation levels:

| Mode | Persistence | Isolation | Use case |
|------|-------------|-----------|----------|
| Single-session | One-shot | Full | CI/CD, one-off tasks |
| Worktree | Persistent | Git worktree per session | Parallel development |
| Same-directory | Persistent | Shared working dir | Quick iteration (risky) |

The worktree mode gives each session an isolated git branch, preventing concurrent
sessions from conflicting. Same-directory mode is faster but risks file conflicts
between sessions.

### Initial prompt execution

Bridges support creating a session with an initial prompt. The transport is
established before the user interacts, allowing the prompt to execute immediately
upon connection. This enables "fire-and-forget" remote tasks — schedule a task,
disconnect, reconnect later to see results.
