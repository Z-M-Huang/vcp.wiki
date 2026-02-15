# VCP — Vibe Coding Protocol

**Proactive standards enforcement for AI-generated code — security, architecture, and quality.**

VCP is a protocol and Claude Code plugin that makes AI coding assistants produce maintainable, secure, and architecturally sound code. It addresses the documented [2.74x higher security vulnerability rate](https://www.coderabbit.ai/whitepapers/state-of-AI-vs-human-code-generation-report) and systematic quality problems in AI-generated code.

## Quick Start

```
# 1. Install the plugin
claude plugin add vcp

# 2. Initialize your project
/vcp-init

# 3. Run checks
/vcp-security-check src/
/vcp-quality-check src/
/vcp-dependency-check
/vcp-pre-commit-review
```

See [[Getting Started]] for the full setup guide.

## What VCP Does

VCP enforces standards through three complementary layers:

| Layer | Mechanism | When |
|-------|-----------|------|
| **Proactive Context** | `SessionStart` hook + `/vcp-context` skill | At session start and on demand |
| **On-Demand Scanning** | 4 scanning skills | When you run them |
| **Real-Time Blocking** | `security-gate.ts` hook | Every Write/Edit/Bash call |

See [[Three‐Layer Enforcement Model]] for details.

## At a Glance

- **18 standards** across security, architecture, quality, data access, and compliance
- **6 skills** — `/vcp-init`, `/vcp-context`, `/vcp-security-check`, `/vcp-quality-check`, `/vcp-dependency-check`, `/vcp-pre-commit-review`
- **3 hooks** — `security-context.ts` (SessionStart), `security-gate.ts` (PreToolUse), `stop-reminder.ts` (Stop)
- **14 regex patterns** blocking 6 CWE categories in real time
- **Configurable** — scopes, compliance frameworks, severity thresholds, and ignore rules via `.vcp.json`

## Wiki Contents

### User Guide
- **[[Getting Started]]** — Installation, initialization, first scan
- **[[Configuration]]** — `.vcp.json` schema, scopes, compliance, ignore rules
- **[[Skills Reference]]** — All 6 skills with usage, options, and output formats
- **[[FAQ]]** — Common questions and troubleshooting

### Architecture
- **[[Three‐Layer Enforcement Model]]** — How proactive context, scanning, and blocking work together
- **[[Hooks Reference]]** — All 3 hooks with triggers, behavior, and exit codes
- **[[Security Gate Patterns]]** — All 14 regex patterns across 6 CWEs
- **[[Shared Modules]]** — `vcp-context-core.ts`, `resolve-config.ts`, `generate-context.ts`

### Standards
- **[[Standards Overview]]** — All 18 standards organized by scope
- **[[Standards Format Specification]]** — How to write VCP-compliant standards

### Project
- **[[Roadmap]]** — Current status and planned features
- **[[Contributing]]** — How to report problems, propose standards, and submit PRs
- **[[Known Limitations]]** — What VCP can and cannot do today
