# Dev Buddy Quick Start

## What is Dev Buddy?

Dev Buddy is a Claude Code plugin for **multi-AI stage orchestration** using the Ralph loop architecture. It breaks development workflows into 6 stages (discovery, requirements, decomposition, build, code review, UAT) with two nested loops, unit-based implementation with fresh context per attempt, and multi-AI diversity at each stage.

## Installation

```bash
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@dev-buddy
```

## Core Concepts

```
Stage Definition + Role Prompt + AI Preset + Model = Executor
Executors are assigned to Stages (6 Ralph types)
Stage Skills dispatch executors with structural enforcement
```

- **Stage Definitions** — 6 types: discovery, ralph-requirements, decomposition, ralph-build, ralph-code-review, ralph-uat
- **Role Prompts** — Reusable agent role definitions (built-in or custom)

## 10 Skills

| Category | Skills |
|----------|--------|
| **Orchestrator** | `/dev-buddy-ralph <description>` |
| **Stage Skills** | `/dev-buddy-discover`, `/dev-buddy-requirements`, `/dev-buddy-decompose`, `/dev-buddy-build`, `/dev-buddy-code-review`, `/dev-buddy-uat` |
| **Utilities** | `/dev-buddy-once`, `/dev-buddy-chatroom`, `/dev-buddy-config` |

## Your First Feature

```bash
/dev-buddy-ralph Add user authentication with JWT
```

This runs the full Ralph loop: discovery -> requirements + UAT design -> decomposition -> build (inner loop) -> code review -> UAT (outer loop). The orchestrator pauses for user approval after discovery, requirements, and decomposition, and escalates on max attempts.

## Configuration

```bash
/dev-buddy-config  # Opens web portal
```

Config file: `~/.vcp/dev-buddy.json` (v5 format, auto-migrated from v4/v3/v2).

## Next Steps

- [[Dev Buddy Configuration|Dev-Buddy-Configuration]] — Full config schema
- [[Stage Skills Guide|Dev-Buddy-Stage-Skills]] — Ralph loop architecture and how each stage works
- [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets]] — Setting up providers
- [[System Prompts Reference|Dev-Buddy-System-Prompts-Reference]] — Built-in + custom prompts
