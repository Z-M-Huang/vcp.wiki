# VCP — Vibe Coding Protocol

**Multi-AI development pipelines with built-in security enforcement.**

VCP is a protocol with **two Claude Code plugins** that orchestrate multiple AI models through structured development pipelines and enforce 41 security and quality standards with real-time blocking. It addresses the documented [2.74x higher security vulnerability rate](https://www.coderabbit.ai/whitepapers/state-of-AI-vs-human-code-generation-report) and systematic quality problems in AI-generated code.

## Plugins

| Plugin | Purpose | Skills | Hooks |
|--------|---------|--------|-------|
| **Dev Buddy** | Multi-AI pipeline orchestration — requirements, planning, reviews, implementation, chatroom | 6 skills | 2 hooks |
| **VCP** | Standards enforcement — security, architecture, quality scanning | 10 skills, 1 agent | 4 hooks |

## Quick Start

```bash
# 1. Add the VCP marketplace
/plugin marketplace add Z-M-Huang/vcp

# 2. Install the VCP plugin (standards enforcement)
/plugin install vcp@vcp

# 3. Install the Dev Buddy plugin (multi-AI pipelines)
/plugin install vcp@dev-buddy

# 4. Initialize your project (VCP)
/vcp-init

# 5. Run your first audit
/vcp-audit src/

# 6. Start a feature pipeline (Dev Buddy)
/dev-buddy-feature-implement Add user authentication
```

See [[Getting Started]] for the full setup guide, including a [Docker option](https://github.com/Z-M-Huang/vcp/blob/main/docker/README.md) with all dependencies pre-installed.

## What Dev Buddy Does

Dev Buddy orchestrates multi-AI pipelines for feature development and bug fixing:

| Pipeline | Stages | What Happens |
|----------|--------|--------------|
| **Feature** (`/dev-buddy-feature-implement`) | 9 default | Team-based requirements → Planning → Plan reviews → Implementation → Code reviews |
| **Bug Fix** (`/dev-buddy-bug-fix`) | 7 default | Sequential RCA → Consolidation → Validation → Minimal fix → Code reviews |

Pipelines use task-based enforcement (`blockedBy` dependencies) to prevent phase skipping, and support configurable stages with multiple AI providers (Claude subscription, API, CLI tools like Codex).

See [[Dev Buddy Quick Start|Dev-Buddy-Quick-Start]] for details.

## What VCP Does

VCP enforces standards through three complementary layers:

| Layer | Mechanism | When |
|-------|-----------|------|
| **Proactive Context** | `SessionStart` hook + `/vcp-context` skill | At session start and on demand |
| **On-Demand Scanning** | 10 skills | When you run them |
| **Real-Time Blocking** | `security-gate.ts` hook | Every Write/Edit/Bash call |

See [[Three‐Layer Enforcement Model]] for details.

## At a Glance

### Dev Buddy Plugin
- **6 skills** — `/dev-buddy-feature-implement`, `/dev-buddy-bug-fix`, `/dev-buddy-chatroom`, `/dev-buddy-once`, `/dev-buddy-config`, `/dev-buddy-manage-presets`
- **8 agents** — requirements-gatherer, planner, plan-reviewer, implementer, code-reviewer, phased-reviewer, root-cause-analyst, cli-executor
- **2 hooks** — `guidance-hook.ts` (UserPromptSubmit), `review-validator.ts` (SubagentStop)
- **Configurable pipelines** with multi-provider support (subscription, API, CLI)

### VCP Plugin
- **41 standards** across 12 scopes — security, architecture, quality, data access, mobile, desktop, CLI, DevOps, agentic AI, and compliance
- **10 skills** — `/vcp-init`, `/vcp-context`, `/vcp-config`, `/vcp-audit`, `/vcp-dependency-check`, `/vcp-pre-commit-review`, `/vcp-root-cause-check`, `/vcp-review-tests`, `/vcp-coverage-gaps`, `/vcp-test-plan`
- **1 agent** — `migration-planner` (phased remediation planning)
- **4 hooks** — `security-context.ts` (SessionStart), `security-gate.ts` (PreToolUse), `test-quality-warning.ts` (PostToolUse), `stop-reminder.ts` (Stop)
- **21 regex patterns** blocking 9 CWE categories in real time

## Wiki Contents

### Guides (Start Here)
- **[[First-Time Setup Guide]]** — Step-by-step from install to first run, both plugins
- **[[How Configuration Works]]** — What each setting does downstream, decision guidance
- **[[Configuration Recipes]]** — Ready-to-use configs for solo dev, team, compliance, budget, and more
- **[[Web Portal Guide]]** — Tab-by-tab walk-through of the Dev Buddy web portal
- **[[Running Your First Pipeline]]** — What to expect at each stage, how to interact
- **[[Daily VCP Workflow]]** — When to use which skill, recommended daily flow
- **[[Troubleshooting]]** — Common errors, debug mode, artifact reading, recovery

### Dev Buddy Plugin
- **[[Dev Buddy Quick Start|Dev-Buddy-Quick-Start]]** — Installation, first pipeline run
- **[[Dev Buddy Configuration|Dev-Buddy-Configuration]]** — Pipeline stages, providers, models
- **[[Feature Pipeline|Dev-Buddy-Feature-Pipeline]]** — Team-based requirements, plan reviews, code reviews
- **[[Bug Fix Pipeline|Dev-Buddy-Bug-Fix-Pipeline]]** — RCA, consolidation, minimal fix
- **[[AI Provider Presets|Dev-Buddy-AI-Provider-Presets]]** — Subscription, API, and CLI presets
- **[[Agents Reference|Dev-Buddy-Agents-Reference]]** — All 8 agent types
- **[[Phased Reviews|Dev-Buddy-Phased-Reviews]]** — Per-step implementation reviews
- **[[Dev Buddy Hooks|Dev-Buddy-Hooks-Reference]]** — Guidance hook and review validator
- **[[Chatroom|Dev-Buddy-Chatroom]]** — Multi-model deliberation for collaborative ideation

### VCP Plugin
- **[[Getting Started]]** — Installation, initialization, first scan
- **[[Configuration]]** — `.vcp/config.json` schema, scopes, compliance, ignore rules
- **[[Skills Reference]]** — All 10 skills with usage, options, and output formats
- **[[Three‐Layer Enforcement Model]]** — How proactive context, scanning, and blocking work together
- **[[Hooks Reference]]** — All 4 hooks with triggers, behavior, and exit codes
- **[[Security Gate Patterns]]** — All 21 regex patterns across 9 CWEs
- **[[Shared Modules]]** — `vcp-context-core.ts`, `resolve-config.ts`, `generate-context.ts`

### Standards
- **[[Standards Overview]]** — All 41 standards organized by scope
- **[[Standards Format Specification]]** — How to write VCP-compliant standards

### Project
- **[[Roadmap]]** — Current status and planned features
- **[[FAQ]]** — Common questions and troubleshooting
- **[[Contributing]]** — How to report problems, propose standards, and submit PRs
- **[[Known Limitations]]** — What VCP can and cannot do today
