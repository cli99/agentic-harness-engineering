# Input Handling and Keybindings

A production CLI agent needs sophisticated input handling beyond simple line
reading. Users expect editor-like keybindings, modal editing, and customizable
shortcuts.

### Input architecture

```
Raw terminal input (keypress events)
  │
  ├─ Keybinding resolver     → matches key to action
  │   ├─ Built-in bindings   → Ctrl+C (interrupt), Enter (submit), etc.
  │   ├─ User overrides      → from keybindings config file
  │   └─ Chord sequences     → multi-key combos like Ctrl+K, Ctrl+S
  │
  ├─ Vim mode (optional)     → modal editing state machine
  │   ├─ Insert mode          → direct text input
  │   └─ Normal mode          → commands, motions, operators
  │
  └─ Text buffer              → current input with cursor position
```

### Keybinding system

**Binding format:** Human-readable key descriptions like `"ctrl+shift+k"`,
`"cmd+enter"`, `"alt+backspace"`.

**Alias resolution:** Different platforms use different names for the same keys.
The system normalizes:
- `cmd` / `command` / `super` / `win` → same modifier
- `ctrl` / `control` → same modifier
- `alt` / `opt` / `option` / `meta` → same modifier

**Chord support:** Multi-key sequences where the first key starts a chord and the
second completes it:
```json
{
  "key": "ctrl+k ctrl+s",
  "action": "save_and_submit"
}
```

The harness waits briefly after the first key of a chord to see if a second key
follows. If not, the first key is processed as a standalone binding.

**User customization:** Users configure bindings in a JSON file:
```json
[
  { "key": "ctrl+enter", "action": "submit", "when": "inputFocused" },
  { "key": "escape", "action": "cancel", "when": "dialogOpen" }
]
```

**Conflict detection:** The system validates user bindings against reserved system
shortcuts to prevent conflicts (e.g., users can't rebind Ctrl+C away from interrupt).

### Vim mode state machine

For users who want modal editing, a vim-like state machine provides:

```
Modes:
  INSERT    → Direct text input (normal typing)
  NORMAL    → Command mode (motions, operators, counts)

Normal mode command states:
  idle → count → operator → operatorCount → find → textObject

  Examples:
    "3dw"  = count(3) → operator(delete) → motion(word)
    "ci("  = operator(change) → textObject(inside-paren)
    "dd"   = operator(delete) → operator(delete) = delete line
```

**Key design decisions:**

1. **Type-driven state machine** — Each state transition is validated at the type
   level. Invalid transitions (e.g., operator after textObject) are impossible to
   represent, preventing bugs.

2. **Persistent state** — Vim tracks "last change" (for dot-repeat), "last find"
   (for `;` / `,`), and "registers" (clipboard). This state persists across
   commands within a session.

3. **Line-wise vs. character-wise** — Operations track whether they're line-wise
   (delete entire lines) or character-wise (delete specific characters), affecting
   how paste works.

4. **Motion composition** — Operators (d, c, y) compose with motions (w, b, $, 0)
   and text objects (iw, i(, a"). This gives users ~100 commands from ~20 primitives.

### Slash command parsing

When the user types `/`, the input switches to command mode:

```
/commit -m "fix bug"
  ↓
Parse: skill_name="commit", args='-m "fix bug"'
  ↓
Look up skill → expand to full prompt → inject into conversation
```

The harness autocompletes available skills as the user types, showing descriptions
and argument hints.

### Multi-line input

Users need to enter multi-line content (code blocks, detailed prompts). Strategies:

- **Shift+Enter** for newlines, **Enter** for submit
- **Paste detection** — large pastes are treated as multi-line even without
  Shift+Enter
- **Bracket matching** — auto-detect unclosed brackets and wait for closing

### Input history

Like shell history:
- **Up/Down arrows** cycle through previous messages
- **Ctrl+R** searches history by content
- History persists across sessions (stored on disk)
- Sensitive inputs (containing secrets) are excluded from history
