# Hooks Reference

VCP registers 4 hooks. Dev Buddy registers 0 hooks in v0.6.0; its former sequencing hooks are replaced by state-machine and script gates.

## Hook Summary

| Hook | Event | Matcher | Blocks? | Purpose |
|------|-------|---------|---------|---------|
| `security-context.ts` | `SessionStart` | all | No | Inject VCP standards context |
| `security-gate.ts` | `PreToolUse` | `Write|Edit`, `Bash` | Yes, exit 2 | Block dangerous patterns |
| `test-quality-warning.ts` | `PostToolUse` | `Write|Edit` | No | Warn on mock-abuse test patterns |
| `stop-reminder.ts` | `Stop` | all | No | Remind user to run VCP checks |

## security-context.ts

Reads the host project root through `@vcp-lib/runtime-adapter`, loads global/project config, fetches applicable standards, and prints a compact rule summary. Use `/vcp-context` or `$vcp-context` if the host does not inject SessionStart output reliably.

## security-gate.ts

Runs before Write/Edit/Bash. It checks 21 regex patterns across 9 CWEs:

- CWE-798 hardcoded secrets
- CWE-89 SQL injection
- CWE-95 eval/code injection
- CWE-79 `innerHTML` XSS
- CWE-502 insecure deserialization
- CWE-643 XPath injection
- CWE-1321 prototype pollution
- CWE-1336 server-side template injection
- CWE-116 shell obfuscation

Exit codes:

| Code | Meaning |
|------|---------|
| 0 | allow |
| 2 | block and print the finding to stderr |

Global and project ignore arrays are merged. Adding `"CWE-798"` suppresses all CWE-798 gate patterns and emits a warning where the host supports `systemMessage`.

## test-quality-warning.ts

Warns when generated test files contain:

- excessive mock setup
- mock-only assertions
- tautological mock assertions

It is advisory; run `/vcp-review-tests` for deeper review.

## stop-reminder.ts

Prints a reminder to run `/vcp-audit`, `/vcp-review-tests`, or `/vcp-pre-commit-review` before committing.

## hooks.json

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Write|Edit", "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-gate.ts", "timeout": 10 }] },
      { "matcher": "Bash", "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-gate.ts", "timeout": 10 }] }
    ],
    "PostToolUse": [
      { "matcher": "Write|Edit", "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/test-quality-warning.ts", "timeout": 10 }] }
    ],
    "SessionStart": [
      { "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-context.ts", "timeout": 15 }] }
    ],
    "Stop": [
      { "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/stop-reminder.ts" }] }
    ]
  }
}
```

## Diagnostic Log

When `debug` is true in `~/.vcp/config.json`, hooks write `.vcp/vcp.log`. Add `.vcp/*.log` to `.gitignore`.
