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

## 10 Skills

| Category | Skills |
|----------|--------|
| **Pipeline Runner** | `/dev-buddy-run <pipeline>` |
| **Stage Skills** | `/dev-buddy-requirements`, `/dev-buddy-plan`, `/dev-buddy-review`, `/dev-buddy-implement`, `/dev-buddy-rca` |
| **Utilities** | `/dev-buddy-once`, `/dev-buddy-chatroom`, `/dev-buddy-config`, `/dev-buddy-create-prompt` |

## Your First Feature

```bash
/dev-buddy-run feature Add user authentication with JWT
```

This runs the `feature` pipeline end-to-end: requirements -> planning -> plan-review -> implementation -> code-review. The pipeline pauses for user confirmation at plan-review and code-review stages.

> **Deprecated:** `/dev-buddy-feature-implement` is deprecated and will be removed in a future release.

## Your First Bug Fix

```bash
/dev-buddy-run bug-fix Login fails with 500 when email has plus sign
```

This runs the `bug-fix` pipeline: rca -> requirements -> planning -> plan-review -> implementation -> code-review.

> **Deprecated:** `/dev-buddy-bug-fix` is deprecated and will be removed in a future release.

## Custom Pipelines

Create your own pipelines in the config for specialized workflows:

```bash
/dev-buddy-run hotfix Critical: payment gateway timeout
```

A `hotfix` pipeline might skip requirements and planning: `["rca", "implementation", "code-review"]`.

## Configuration

```bash
/dev-buddy-config  # Opens web portal
```

Config file: `~/.vcp/dev-buddy.json` (v4 format, auto-migrated from v3/v2).

## Next Steps

- [[Dev Buddy Configuration|Dev-Buddy-Configuration]] — Full config schema
- [[Stage Skills Guide|Dev-Buddy-Stage-Skills]] — How each stage works
- [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets]] — Setting up providers
- [[System Prompts Reference|Dev-Buddy-System-Prompts-Reference]] — Built-in + custom prompts
