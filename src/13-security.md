# Security and Sandboxing

### Sandbox design

A production sandbox restricts what commands can do at the OS level:

```
Sandbox concerns:
  Filesystem:
    - Which paths can be read?
    - Which paths can be written?
    - Block access outside project directory

  Network:
    - Which domains can be reached?
    - Block outbound network from sandboxed commands
    - Only the harness itself should call external APIs

  Process:
    - Restrict process creation
    - Block dangerous device paths
```

### macOS sandbox (seatbelt)

On macOS, commands can be sandboxed via `sandbox-exec` with a custom policy:

```bash
sandbox-exec -f policy.sb bash -c "user_command"
```

### Defense in depth

```
Layer 1: System prompt    → Tell model what not to do
Layer 2: Permissions      → Block/prompt for risky tools
Layer 3: Auto-classifier  → ML classifier for command safety
Layer 4: Hooks            → User-defined validation scripts
Layer 5: Sandbox          → OS-level execution restriction
Layer 6: Token limits     → Prevent runaway loops
Layer 7: Audit logging    → Record all tool executions
```
