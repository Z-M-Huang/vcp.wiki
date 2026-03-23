# Dev Buddy Quick Start

## What is Dev Buddy?

Dev Buddy is a Claude Code plugin for **modular multi-AI stage orchestration**. It breaks development workflows into independent stages (requirements, planning, review, implementation, RCA) — each appending to a **single plan file** with TDD-first test planning, pessimistic-first analysis, and TaskManagement progress tracking.

## Installation

```bash
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@dev-buddy
```

## Core Concepts

```
Stage Definition + Role Prompt + AI Preset + Model = Executor
Executors are assigned to Stages (6 fixed types)
Stage Skills dispatch executors with anti-drift enforcement
```

- **Stage Definitions** — 6 fixed types: requirements, planning, plan-review, implementation, code-review, rca
- **Role Prompts** — Reusable agent role definitions (built-in or custom)

## 9 Skills

| Category | Skills |
|----------|--------|
| **Stage Skills** | `/dev-buddy-requirements`, `/dev-buddy-plan`, `/dev-buddy-review`, `/dev-buddy-implement`, `/dev-buddy-rca` |
| **Utilities** | `/dev-buddy-once`, `/dev-buddy-chatroom`, `/dev-buddy-config`, `/dev-buddy-create-prompt` |

## Your First Feature

```bash
/dev-buddy-requirements Add user authentication with JWT
/dev-buddy-plan
/dev-buddy-review --plan
/dev-buddy-implement
/dev-buddy-review --code
```

## Your First Bug Fix

```bash
/dev-buddy-rca Login fails with 500 when email has plus sign
/dev-buddy-requirements
/dev-buddy-plan
/dev-buddy-implement
```

## Configuration

```bash
/dev-buddy-config  # Opens web portal
```

Config file: `~/.vcp/dev-buddy.json` (v3 format, auto-migrated from v2).

## Next Steps

- [[Dev Buddy Configuration|Dev-Buddy-Configuration]] — Full config schema
- [[Stage Skills Guide|Dev-Buddy-Stage-Skills]] — How each stage works
- [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets]] — Setting up providers
- [[System Prompts Reference|Dev-Buddy-System-Prompts-Reference]] — Built-in + custom prompts
