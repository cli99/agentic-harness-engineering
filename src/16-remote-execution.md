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

### Remote permission handling

When the remote agent needs permission, it sends a control message back to the
local bridge, which prompts the user and returns the decision:

```
Remote agent → "I need permission for Bash(git push)" → Bridge
Bridge → prompts user locally → "allowed" → Remote agent continues
```
