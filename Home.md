# VCP — Vibe Coding Protocol

**Multi-AI development pipelines with built-in security enforcement.**

VCP is a protocol with **three Claude Code plugins** that orchestrate multiple AI models through structured development stages and enforce 41 security and quality standards with real-time blocking.

## Plugins

| Plugin | Purpose | Components |
|--------|---------|------------|
| **Dev Buddy** | Modular multi-AI stage orchestration with executor-based architecture | 9 skills, 6 stage definitions, 6 role prompts |
| **VCP** | Standards enforcement — security, architecture, quality scanning | 10 skills, 1 agent, 4 hooks |
| **MCP Doc** | Documentation manifest generator for git-doc-mcp | 5 skills |

## Quick Start

```bash
# 1. Add the VCP marketplace
/plugin marketplace add Z-M-Huang/vcp

# 2. Install plugins
/plugin install vcp@vcp
/plugin install vcp@dev-buddy
/plugin install vcp@mcp-doc

# 3. Initialize your project (VCP)
/vcp-init

# 4. Run your first audit
/vcp-audit src/

# 5. Gather requirements for a feature
/dev-buddy-requirements Add user authentication

# 6. Create a plan
/dev-buddy-plan

# 7. Implement with TDD
/dev-buddy-implement
```

See [[Getting Started]] for the full setup guide.

## What Dev Buddy Does

Dev Buddy uses a modular **executor-based architecture**:

```
Stage Definition + Role Prompt + AI Preset + Model = Executor
Executors are assigned to Stages (requirements, planning, review, implementation, rca)
Stage Skills run executors and enforce anti-drift mechanisms
```

| Skill | Command | Purpose |
|-------|---------|---------|
| Requirements | `/dev-buddy-requirements` | Gather requirements with provenance tracking |
| Plan | `/dev-buddy-plan` | Create implementation plan with TDD test cases |
| Review | `/dev-buddy-review` | Review plan (`--plan`) or code (`--code`) with evidence-bound findings |
| Implement | `/dev-buddy-implement` | Implement with TDD loop — tests after each step |
| RCA | `/dev-buddy-rca` | Root cause analysis for bugs (diagnosis only) |
| Create Prompt | `/dev-buddy-create-prompt` | Create custom system prompts |
| Once | `/dev-buddy-once` | Single task with any AI provider |
| Chatroom | `/dev-buddy-chatroom` | Multi-AI competitive debate |
| Config | `/dev-buddy-config` | Web configuration portal |

**Anti-drift enforcement:** Original request injection, TDD loop, step-to-AC mapping, evidence-bound review findings, requirements provenance tracking.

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
- **9 skills** — requirements, plan, review, implement, rca, create-prompt, once, chatroom, config
- **6 stage definitions** — requirements, planning, plan-review, implementation, code-review, rca
- **6 role prompts** — requirements-gatherer, planner, plan-reviewer, implementer, code-reviewer, root-cause-analyst
- **Executor-based architecture** — Stage Definitions + Role Prompts + Presets = Executors, assigned to configurable Stages
- **Multi-provider support** — Anthropic subscription, API (Anthropic/OpenAI compatible), CLI tools (Codex)
- **TDD enforcement** — Tests run after each implementation step, escalation on failure

### VCP Plugin
- **41 standards** across 12 scopes
- **10 skills** — audit, dependency-check, pre-commit-review, review-tests, coverage-gaps, test-plan, root-cause-check, config, context, init
- **1 agent** — `migration-planner` (phased remediation planning)
- **4 hooks** — security-context, security-gate (21 regex patterns, 9 CWEs), test-quality-warning, stop-reminder

## Wiki Contents

### Guides
- **[[First-Time Setup Guide]]** — Step-by-step from install to first run
- **[[How Configuration Works]]** — What each setting does, decision guidance
- **[[Configuration Recipes]]** — Ready-to-use configs for solo dev, team, compliance
- **[[Web Portal Guide]]** — Tab-by-tab walk-through of the config portal
- **[[Daily VCP Workflow]]** — When to use which skill, recommended daily flow
- **[[Troubleshooting]]** — Common errors, debug mode, recovery

### Dev Buddy Plugin
- **[[Dev Buddy Quick Start|Dev-Buddy-Quick-Start]]** — Installation, first stage skill run
- **[[Dev Buddy Configuration|Dev-Buddy-Configuration]]** — Executors, stages, pipelines (v3 config)
- **[[Stage Skills Guide|Dev-Buddy-Stage-Skills]]** — How each stage skill works
- **[[AI Provider Presets|Dev-Buddy-AI-Provider-Presets]]** — Subscription, API, and CLI presets
- **[[System Prompts Reference|Dev-Buddy-System-Prompts-Reference]]** — Stage definitions + role prompts
- **[[Chatroom|Dev-Buddy-Chatroom]]** — Multi-model deliberation

### VCP Plugin
- **[[Configuration]]** — `.vcp/config.json` schema, scopes, compliance
- **[[Skills Reference]]** — All 10 skills with usage and output formats
- **[[Three‐Layer Enforcement Model]]** — How proactive context, scanning, and blocking work
- **[[Hooks Reference]]** — All 4 hooks with triggers and behavior
- **[[Security Gate Patterns]]** — All 21 regex patterns across 9 CWEs
- **[[Shared Modules]]** — Context generation, config resolution

### Standards
- **[[Standards Overview]]** — All 41 standards organized by scope
- **[[Standards Format Specification]]** — How to write VCP-compliant standards

### Project
- **[[Roadmap]]** — Current status and planned features
- **[[FAQ]]** — Common questions
- **[[Contributing]]** — How to report problems and submit PRs
- **[[Known Limitations]]** — What VCP can and cannot do today
