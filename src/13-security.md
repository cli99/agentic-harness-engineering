# Security and Sandboxing

An agent that can run `bash` can run `rm -rf /`. Security is not optional.

### Defense in depth

Production harnesses use **seven layers** of security, each independent:

```
Layer 1: System prompt      → Tell model what not to do
Layer 2: Permission rules   → Block/prompt for risky tools
Layer 3: Safety classifier  → ML classifier for command safety
Layer 4: Hooks              → User-defined validation scripts
Layer 5: Sandbox            → OS-level execution restriction
Layer 6: Token/cost limits  → Prevent runaway loops
Layer 7: Audit trail        → Log all decisions with reasoning
```

No single layer is trusted alone. A model might ignore prompt instructions (layer 1),
but the permission system (layer 2) still blocks dangerous commands. If a clever
prompt bypass gets past permissions, the sandbox (layer 5) restricts what the command
can actually do on the OS.

### OS-level sandboxing

The sandbox restricts what commands can do at three levels:

**Filesystem:**
- Allow/deny lists for read and write paths
- Project directory is writable; system directories are not
- Enterprise can enforce "managed paths only" mode

**Network:**
- Allowed domains list (only specific hosts reachable from sandboxed commands)
- Proxy support for monitoring/routing traffic
- Block outbound network by default — only the harness itself should call APIs

**Process:**
- Restrict process creation and dangerous device paths
- On macOS: `sandbox-exec` with custom seatbelt policy
- On Linux: namespaces or seccomp filters

### Dangerous pattern detection

Before permission checks even run, commands are validated against known dangerous
patterns:

- **Code execution entry points**: interpreters (`python`, `node`, `ruby`),
  package runners (`npm`, `yarn`), remote execution (`ssh`)
- **Dangerous shell builtins**: `eval`, `exec`, `sudo`, `xargs`
- **Compound command splitting**: `cmd1 && cmd2 || cmd3` — each subcommand is
  validated independently, preventing hidden dangerous commands after safe ones

### Read-only command validation

For auto-approving safe commands, the harness maintains a **read-only allowlist**
with per-tool flag whitelisting:

- `git log`, `git status`, `git diff` — safe flags only
- `find`, `fd`, `ripgrep` — search flags allowed, `-exec` blocked
- `docker ps`, `kubectl get` — read operations only

Flags that spawn subprocesses (`--exec`, `-e`, `-c`) are explicitly excluded.

### Path validation

All file paths are validated before tool execution:

- **Directory traversal** — blocks `../` escape attempts
- **Sensitive files** — blocks edits to `.gitconfig`, `.bashrc`, `.zshrc`
  (these can execute arbitrary code on shell startup)
- **Case-insensitive** on macOS/Windows (prevents casing bypasses)
- **Canonicalization** — resolves `~`, symlinks, relative paths before matching

### SSRF protection

HTTP hooks and web tools validate URLs before connecting:

- Block private IP ranges (10.x, 172.16-31.x, 192.168.x)
- Block cloud metadata endpoints (169.254.169.254)
- DNS resolution before connection — prevents TOCTOU attacks where DNS resolves
  to a private IP after validation passes
- Loopback (127.0.0.1) is allowed for local dev servers

### Environment variable sanitization

Variables are applied in stages with trust boundaries:

1. **Pre-trust** (before user confirms): safe-only — CA certs, proxy config,
   predefined auth tokens
2. **Post-trust** (after user confirms): full user config — cloud credentials,
   API keys, custom variables

This staging prevents a malicious project config from injecting dangerous
environment variables before the user has a chance to review.

### Trust dialog

On first use in a new project, the harness shows what's configured and asks for
confirmation: MCP servers, hooks, dangerous permission rules, cloud credentials.
This prevents untrusted project configs from executing code silently.

### Safety classifier

An optional ML-powered classifier evaluates command safety:

- Analyzes the command in context of the conversation
- Returns allow / deny / defer-to-user with confidence level
- Runs **asynchronously** while the permission prompt is shown (no added latency)
- Falls back to interactive prompting if unavailable or timed out
- Tracks repeated denials — stops re-asking after threshold

### Decision audit trail

Every permission decision includes metadata explaining *why*:

- Which rule matched (or didn't)
- Which mode was active
- Whether a classifier or hook was involved
- Confidence level and reasoning

This enables compliance auditing and debugging ("why was this blocked?").

### Enterprise enforcement

Organizations can enforce policies remotely:

- **Managed domains only** — network allowlist from enterprise, user rules ignored
- **Managed paths only** — filesystem access from enterprise only
- **Managed permissions only** — user rules stripped; only enterprise rules apply
- **Disable all hooks** — prevent custom code execution
- **Require sandbox** — fail startup if sandbox unavailable (no fallback)
