# VCP — Vibe Coding Protocol

**Proactive standards enforcement for AI-generated code — security, architecture, and quality.**

VCP is a protocol and Claude Code plugin that makes AI coding assistants produce maintainable, secure, and architecturally sound code. It addresses the documented [2.74x higher security vulnerability rate](https://www.coderabbit.ai/whitepapers/state-of-AI-vs-human-code-generation-report) and systematic quality problems in AI-generated code.

## Quick Start

```bash
# 1. Add the VCP marketplace
/plugin marketplace add Z-M-Huang/vcp

# 2. Install the plugin
/plugin install vcp@vcp

# 3. Initialize your project
/vcp-init

# 4. Run checks
/vcp-audit src/
/vcp-dependency-check
/vcp-pre-commit-review
```

See [[Getting Started]] for the full setup guide.

## What VCP Does

VCP enforces standards through three complementary layers:

| Layer | Mechanism | When |
|-------|-----------|------|
| **Proactive Context** | `SessionStart` hook + `/vcp-context` skill | At session start and on demand |
| **On-Demand Scanning** | 7 scanning skills | When you run them |
| **Real-Time Blocking** | `security-gate.ts` hook | Every Write/Edit/Bash call |

See [[Three‐Layer Enforcement Model]] for details.

## At a Glance

- **32 standards** across 9 scopes — security, architecture, quality, data access, mobile, desktop, CLI, DevOps, and compliance
- **10 skills** — `/vcp-init`, `/vcp-context`, `/vcp-config`, `/vcp-audit`, `/vcp-dependency-check`, `/vcp-pre-commit-review`, `/vcp-root-cause-check`, `/vcp-review-tests`, `/vcp-coverage-gaps`, `/vcp-test-plan`
- **1 agent** — `migration-planner` (phased remediation planning)
- **4 hooks** — `security-context.ts` (SessionStart), `security-gate.ts` (PreToolUse), `test-quality-warning.ts` (PostToolUse), `stop-reminder.ts` (Stop)
- **19 regex patterns** blocking 9 CWE categories in real time
- **Configurable** — scopes, compliance frameworks, severity thresholds, and ignore rules via `.vcp.json`

## Wiki Contents

### User Guide
- **[[Getting Started]]** — Installation, initialization, first scan
- **[[Configuration]]** — `.vcp.json` schema, scopes, compliance, ignore rules
- **[[Skills Reference]]** — All 10 skills with usage, options, and output formats
- **[[FAQ]]** — Common questions and troubleshooting

### Architecture
- **[[Three‐Layer Enforcement Model]]** — How proactive context, scanning, and blocking work together
- **[[Hooks Reference]]** — All 4 hooks with triggers, behavior, and exit codes
- **[[Security Gate Patterns]]** — All 19 regex patterns across 9 CWEs
- **[[Shared Modules]]** — `vcp-context-core.ts`, `resolve-config.ts`, `generate-context.ts`

### Standards
- **[[Standards Overview]]** — All 32 standards organized by scope
- **[[Standards Format Specification]]** — How to write VCP-compliant standards

### Project
- **[[Roadmap]]** — Current status and planned features
- **[[Contributing]]** — How to report problems, propose standards, and submit PRs
- **[[Known Limitations]]** — What VCP can and cannot do today
