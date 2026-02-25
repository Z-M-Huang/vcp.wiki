# Three-Layer Enforcement Model

VCP enforces standards through three complementary layers, from proactive to reactive. Each layer catches different classes of problems at different points in the development cycle.

## Overview

```
Session Start                    During Coding                    Before Commit
     │                                │                                │
     ▼                                ▼                                ▼
┌─────────────┐              ┌─────────────────┐              ┌────────────────┐
│   Layer 1   │              │    Layer 3      │              │    Layer 2     │
│  Proactive  │              │   Real-Time     │              │   On-Demand    │
│   Context   │              │   Blocking      │              │   Scanning     │
│             │              │                 │              │                │
│ Inject VCP  │              │ Block dangerous │              │ Deep analysis  │
│ rules into  │              │ patterns before │              │ against all    │
│ AI context  │              │ code is written │              │ applicable     │
│             │              │                 │              │ standards      │
└─────────────┘              └─────────────────┘              └────────────────┘
```

## Layer 1: Proactive Context

**Goal:** Prevent violations before they happen by making the AI aware of rules while it writes code.

### How It Works

At session start, the `security-context.ts` hook:

1. Loads global config (`~/.vcp/config.json`) and project config (`.vcp/config.json`)
2. Resolves the standards URL (project override → global config → not available)
3. Fetches the standards manifest from the resolved URL
4. Applies global defaults (severity, ignore merge) to the project config
5. Resolves which standards apply based on configured scopes and compliance
6. Extracts rule summaries (the bold imperative titles from each standard)
7. Formats them as a compact, scope-grouped context block
8. Appends a **Standard References** section with URLs to full standard documents, enabling the AI to fetch detailed guidance, code examples, and anti-patterns on demand
9. Outputs to stdout for injection into the AI's context

### Token Budget

Context injection is designed to be compact — it provides rule awareness without consuming excessive context:

| Configuration | Budget | Approximate Characters |
|--------------|--------|----------------------|
| Core rules only | ~1,200 tokens | ~4,800 chars |
| Core + all scopes | ~2,500 tokens | ~10,000 chars |

If the output exceeds the budget, rules are truncated by severity priority: critical standards are kept first, then high, then medium.

### Manual Refresh

Run `/vcp-context` at any time to re-inject rules. This is useful after context compaction in long sessions, when the rules injected at session start may have been summarized away.

### Known Limitations

The `SessionStart` hook may be affected by upstream Claude Code bugs ([#10373](https://github.com/anthropics/claude-code/issues/10373), [#11509](https://github.com/anthropics/claude-code/issues/11509), [#12151](https://github.com/anthropics/claude-code/issues/12151)). The `/vcp-context` skill serves as a reliable manual fallback.

## Layer 2: On-Demand Scanning

**Goal:** Deep, AI-driven analysis of code against all applicable standards.

### Skills

| Skill | Scope | Description |
|-------|-------|-------------|
| `/vcp-audit [path]` | ALL applicable standards | Full audit against security, architecture, quality, and compliance. Supports `compliance` and `quick` modes |
| `/vcp-dependency-check` | Dependency management standard | Checks lockfiles, version ranges, package existence, typosquatting |
| `/vcp-pre-commit-review` | ALL applicable standards | Reviews all changed files, produces PASS/BLOCK verdict |
| `/vcp-root-cause-check` | Root cause analysis standard | Analyzes bug fixes for root cause vs symptom patching |
| `/vcp-review-tests [path]` | Testing standard | Checks for 8 test anti-patterns, rates files GOOD/NEEDS WORK/REWRITE |
| `/vcp-coverage-gaps [path]` | Testing + error handling standards | Maps source to test files, finds untested functions and edge case gaps |
| `/vcp-test-plan <path>` | Testing + error handling standards | Generates test plans with unit/integration tests, edge cases, and mock guidance |

### How Scanning Works

1. Skills call `resolve-config.ts` to get the resolved configuration (applicable standards, ignore rules, severity threshold, exclude patterns)
2. Each skill filters to its relevant standards
3. Standards are fetched from GitHub and rules are extracted
4. The AI reads target code files and checks each rule against the code
5. Findings are reported grouped by severity, with file paths and line numbers
6. Ignore rules are applied before output

### AI-Driven vs Regex

Scanning skills use AI-driven analysis, not regex. This means they can:
- Trace data flow across variables (e.g., SQL built in a variable then passed to `.query()`)
- Understand semantic intent (e.g., "this is a service layer violation" vs "this is just a helper")
- Identify architectural patterns and violations
- Catch issues that regex fundamentally cannot detect

## Layer 3: Real-Time Blocking

**Goal:** Catch the most dangerous patterns instantly, before code is written to disk.

### How It Works

The `security-gate.ts` hook runs on every `Write`, `Edit`, and `Bash` tool call via the `PreToolUse` event. It:

1. Reads tool input JSON from stdin
2. Extracts the content being written or the command being executed
3. Checks against 21 regex patterns across 9 CWEs
4. If any pattern matches: exits with code 2 (block) and prints the finding to stderr (fed to Claude as error message)
5. If patterns are suppressed via CWE ignore: exits 0 and outputs a JSON warning to stdout (shown to user via `systemMessage`)
6. If no match: exits with code 0 (allow)

### What It Blocks

| CWE | Category | Patterns |
|-----|----------|----------|
| CWE-798 | Hardcoded secrets | Passwords, API keys, AWS keys, private keys, JWT tokens, DB connection strings, Bearer tokens, Google/GitHub API key prefixes |
| CWE-89 | SQL injection | String concatenation, template literal injection |
| CWE-95 | Code injection | `eval()` with user input, shell `eval` with variables |
| CWE-79 | XSS | `innerHTML` with variable assignment |
| CWE-502 | Insecure deserialization | pickle, unsafe YAML, node-serialize |
| CWE-643 | XPath injection | String concatenation in `.xpath()` calls |
| CWE-1321 | Prototype pollution | `__proto__` assignment, `constructor.prototype` assignment |
| CWE-1336 | Server-side template injection | Jinja2 `Template()` with variable, `env.from_string()` with variable, Handlebars `.compile()` with variable |
| CWE-116 | Shell obfuscation | Encoded data piped to shell execution |

See [[Security Gate Patterns]] for the full pattern reference.

### CWE Ignore

The security gate reads both `~/.vcp/config.json` (global) and `.vcp/config.json` (project), merging their ignore arrays. CWE-level entries from either config suppress the corresponding pattern. For example, if `"CWE-798"` is in the global `defaults.ignore` or the project `ignore` list, hardcoded secret patterns are not blocked.

## How the Layers Complement Each Other

| Scenario | Layer 1 | Layer 2 | Layer 3 |
|----------|---------|---------|---------|
| Developer about to write SQL concatenation | AI knows the rule and uses parameterized queries instead | — | Would block it if written |
| Hidden XSS in complex component | AI writes safer code from awareness | `/vcp-audit` finds it | `innerHTML` pattern blocked |
| Architecture violation (service layer bypass) | AI knows to use service layer | `/vcp-audit` catches it | Not detectable by regex |
| Hardcoded API key | AI knows not to hardcode secrets | `/vcp-audit` flags it | Blocked before written to disk |
| Hallucinated npm package in code | — | `/vcp-dependency-check` verifies it doesn't exist | — |
| Pre-commit review | — | `/vcp-pre-commit-review` checks all changed files | — |

**No single layer catches everything.** Layer 3 is fast but shallow (regex only). Layer 2 is deep but manual. Layer 1 is preventive but depends on the AI following rules. Together they provide defense in depth.
