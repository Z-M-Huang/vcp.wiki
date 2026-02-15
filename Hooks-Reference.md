# Hooks Reference

VCP registers 3 hooks via `plugins/vcp/hooks/hooks.json`. All hooks are TypeScript files executed by Bun.

## security-context.ts

**Layer 1: Proactive context injection at session start.**

| Property | Value |
|----------|-------|
| Event | `SessionStart` |
| Trigger | Every session start (new, resume, clear, compact) |
| Timeout | 15 seconds |
| Exit code | Always 0 (never blocks) |
| Command | `bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-context.ts` |

### Behavior

1. Reads `CLAUDE_PROJECT_DIR` environment variable (falls back to `cwd()`)
2. Calls `generateContext(projectRoot)` from `vcp-context-core.ts`
3. Outputs formatted VCP rule summaries to stdout
4. On any error (network failure, missing config), outputs a fallback message

### Fallback Message

If the manifest cannot be fetched or any error occurs:

```
VCP active. Run /vcp-security-check, /vcp-quality-check before committing.
```

### Known Issues

Upstream Claude Code bugs may prevent the hook's output from being injected into the model context. See [#10373](https://github.com/anthropics/claude-code/issues/10373), [#11509](https://github.com/anthropics/claude-code/issues/11509), [#12151](https://github.com/anthropics/claude-code/issues/12151). Use `/vcp-context` as a manual fallback.

---

## security-gate.ts

**Layer 3: Real-time blocking of dangerous code patterns.**

| Property | Value |
|----------|-------|
| Event | `PreToolUse` |
| Trigger | `Write\|Edit` and `Bash` (two separate matchers) |
| Timeout | 10 seconds |
| Exit code | 0 = allow, 2 = block |
| Command | `bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-gate.ts` |

### Input

Reads JSON from stdin with the structure:

```json
{
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/file.ts",
    "content": "..."
  }
}
```

For `Edit`: checks `old_string` and `new_string` fields.
For `Bash`: checks the `command` field. Bash-specific patterns (CWE-95 shell eval, CWE-116 obfuscation) only apply to Bash tool calls.

### Output (when blocking)

Writes to stderr:

```
🚫 VCP Security Gate: BLOCKED
   CWE-798 (Hardcoded Secrets): Possible hardcoded password or API key
   Matched in: file content
   Action: Use environment variables or a secrets manager instead.
```

### CWE Ignore

Reads `.vcp.json` from `CLAUDE_PROJECT_DIR` (or the `cwd` field from stdin). Filters patterns by CWE entries in the `ignore` array. For example, `"CWE-798"` in the ignore list disables all hardcoded secret patterns.

### Patterns

See [[Security Gate Patterns]] for the complete reference of all 14 patterns.

---

## stop-reminder.ts

**Reminder to run VCP checks before committing.**

| Property | Value |
|----------|-------|
| Event | `Stop` |
| Trigger | When the AI finishes a task |
| Timeout | None (fast, no I/O) |
| Exit code | Always 0 |
| Command | `bun ${CLAUDE_PLUGIN_ROOT}/hooks/stop-reminder.ts` |

### Output

Writes to stderr:

```
Reminder: Run /vcp-security-check, /vcp-quality-check, or /vcp-pre-commit-review before committing.
```

---

## hooks.json Structure

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-gate.ts", "timeout": 10 }]
      },
      {
        "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-gate.ts", "timeout": 10 }]
      }
    ],
    "SessionStart": [
      {
        "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-context.ts", "timeout": 15 }]
      }
    ],
    "Stop": [
      {
        "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/stop-reminder.ts" }]
      }
    ]
  }
}
```

### Environment Variables

| Variable | Available To | Description |
|----------|-------------|-------------|
| `CLAUDE_PLUGIN_ROOT` | hooks.json command templates | Resolves to the plugin directory at registration time |
| `CLAUDE_PROJECT_DIR` | Hook scripts at runtime | The user's project root directory |

Note: `CLAUDE_PLUGIN_ROOT` is a template variable expanded in hooks.json, not an environment variable available to scripts at runtime. Skills use `pluginRoot` from `.vcp.json` instead.
