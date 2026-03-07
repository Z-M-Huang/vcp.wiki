# Dev Buddy Quick Start

## What is Dev Buddy?

Dev Buddy is a Claude Code plugin for **multi-AI pipeline orchestration**. It coordinates multiple AI agents through structured pipelines — requirements gathering, planning, reviews, implementation, and code reviews — with task-based enforcement that prevents phase skipping.

Key capabilities:
- **Feature development pipeline** — 9-stage default: Requirements → Planning → Plan Reviews → Implementation → Code Reviews
- **Bug-fix pipeline** — 7-stage default: RCA → Consolidation → Plan Review → Implementation → Code Reviews
- **Configurable stages** — Add, remove, or reorder pipeline stages
- **Multi-provider support** — Use Claude (subscription), API providers, or CLI tools like Codex as reviewers
- **Task-based enforcement** — `blockedBy` dependencies prevent phase skipping (data-driven, not instruction-driven)
- **Multi-model chatroom** — Fan out topics to N AI models for critique and consensus

## Prerequisites

- **[Claude Code](https://code.claude.com/)** — Anthropic's CLI for Claude
- **[Bun](https://bun.sh/)** — Required for hook execution and pipeline scripts
- **Environment variable** — Set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` to enable team-based requirements gathering (5 specialist agents exploring your codebase in parallel). Without this, requirements gathering falls back to a single-agent mode.

## Installation

```bash
# 1. Add the VCP marketplace (if not already added)
/plugin marketplace add Z-M-Huang/vcp

# 2. Install the Dev Buddy plugin
/plugin install vcp@dev-buddy
```

## Your First Feature Pipeline

Start a feature development pipeline by describing what you want to build:

```
/dev-buddy-feature-implement Add a user authentication system with JWT tokens
```

The pipeline will:
1. **Gather requirements** — 5 specialist teammates (Technical, UX/Domain, Security, Performance, Architecture) explore your codebase in parallel, then a requirements-gatherer synthesizes findings into a user story
2. **Create a plan** — An architect agent produces a detailed implementation plan
3. **Review the plan** — Sequential reviewers (Sonnet → Opus → optional Codex) validate the plan
4. **Implement** — An implementer agent writes the code
5. **Review the code** — Sequential reviewers validate the implementation against acceptance criteria

## Your First Bug Fix

Start a bug-fix pipeline by describing the bug:

```
/dev-buddy-bug-fix Login fails with 500 error when email contains a plus sign
```

The pipeline will:
1. **Diagnose** — Multiple RCA (Root Cause Analysis) agents independently analyze the bug
2. **Consolidate** — The orchestrator merges diagnoses (asks you if they disagree)
3. **Validate** — Optional plan review validates the diagnosis and fix plan
4. **Fix** — An implementer applies the smallest possible fix
5. **Review** — Sequential code reviewers verify the fix

## What Activates Automatically

Once installed, two hooks run automatically during pipeline execution:

| Hook | Event | What It Does |
|------|-------|--------------|
| **Guidance hook** | `UserPromptSubmit` | Detects current pipeline phase from `.vcp/task/` artifacts, injects advisory guidance |
| **Review validator** | `SubagentStop` | Validates reviewer outputs — blocks reviews that skip acceptance criteria verification |

## Other Skills

| Skill | Purpose |
|-------|---------|
| `/dev-buddy-chatroom` | Multi-model deliberation — fan out a topic to N AI models for consensus |
| `/dev-buddy-config` | Launch a web portal to visually configure presets and pipeline stages |
| `/dev-buddy-manage-presets` | CLI-based preset management (list, add, update, remove AI providers) |

## Next Steps

- **[[Dev Buddy Configuration|Dev-Buddy-Configuration]]** — Configure pipeline stages, providers, and models
- **[[Feature Pipeline|Dev-Buddy-Feature-Pipeline]]** — Deep dive into the feature development pipeline
- **[[Bug Fix Pipeline|Dev-Buddy-Bug-Fix-Pipeline]]** — Deep dive into the bug-fix pipeline
- **[[AI Provider Presets|Dev-Buddy-AI-Provider-Presets]]** — Configure Claude, API providers, and CLI tools like Codex
- **[[Chatroom|Dev-Buddy-Chatroom]]** — Multi-model deliberation workflow
