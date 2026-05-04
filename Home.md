# VCP — Vibe Coding Protocol

**Multi-AI development pipelines with built-in security enforcement.**

VCP v0.6.0 ships three host-aware plugins for Claude Code and OpenAI Codex CLI. Claude Code installs from the marketplace; Codex installs from `~/.codex/plugins` and reads each plugin's `.codex-plugin/plugin.json` plus `.mcp.json`.

## Plugins

| Plugin | Purpose | Components |
|--------|---------|------------|
| **VCP** | Standards enforcement, context injection, real-time security gate, code scanning | 10 skills, 1 agent, 4 hooks |
| **Dev Buddy** | Ralph loop multi-AI feature workflow | 11 skills, 8 stage definitions, 7 role prompts, 0 hooks |
| **MCP Doc** | Documentation manifest generator for git-doc-mcp | 5 skills |

## Quick Start

### Claude Code

```text
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@vcp
/plugin install vcp@dev-buddy
/plugin install vcp@mcp-doc
/vcp-init
/vcp-audit src/
/dev-buddy-ralph Add user authentication
```

### Codex CLI

```bash
git clone https://github.com/Z-M-Huang/vcp ~/.codex/plugins/vcp
cd ~/.codex/plugins/vcp
bun install

cd /path/to/project
codex
```

Inside Codex:

```text
$vcp-init
$vcp-audit src/
$dev-buddy-ralph Add user authentication
```

See [[Getting Started]] and [`docs/codex-install.md`](https://github.com/Z-M-Huang/vcp/blob/main/docs/codex-install.md).

## Dev Buddy at a Glance

Dev Buddy's production Ralph path in v0.6.0 is the legacy Claude stage-skill workflow:

```text
Discovery -> Requirements+UAT -> Decomposition -> Plan-lint -> Build -> Code Review -> UAT
```

The build inner loop uses immutable `unit-N.md` specs plus persisted JSON state in `.vcp/plan/.state/ralph-{slug}/units/unit-N.json`. `build-loop-runner.ts` owns dispatch/backpressure I/O; `ralph/build-actions.ts` owns state transitions.

The cross-host MCP Ralph path is available through `ralph_start`, `ralph_next`, `ralph_list`, and `ralph_health`, with state under `.vcp/ralph/<run-id>/`. In v0.6.0 those six MCP step handlers are skeletons; use the stage-skill path for production Ralph feature work.

See [[Dev Buddy Quick Start|Dev-Buddy-Quick-Start]], [[Dev Buddy Configuration|Dev-Buddy-Configuration]], and [[Stage Skills Guide|Dev-Buddy-Stage-Skills]].

## VCP at a Glance

VCP enforces standards through three layers:

| Layer | Mechanism |
|-------|-----------|
| **Proactive context** | `security-context.ts` and `/vcp-context` / `$vcp-context` |
| **On-demand scanning** | 10 skills including audit, dependency check, pre-commit review, test review |
| **Real-time blocking** | `security-gate.ts` on Write/Edit/Bash, 21 patterns across 9 CWEs |

See [[Three‐Layer Enforcement Model]], [[Skills Reference]], [[Hooks Reference]], and [[Security Gate Patterns]].

## Wiki Contents

### Guides
- [[Getting Started]]
- [[First-Time Setup Guide]]
- [[Configuration]]
- [[Configuration Recipes]]
- [[Web Portal Guide]]
- [[Daily VCP Workflow]]
- [[Troubleshooting]]

### Dev Buddy
- [[Dev Buddy Quick Start|Dev-Buddy-Quick-Start]]
- [[Dev Buddy Configuration|Dev-Buddy-Configuration]]
- [[Stage Skills Guide|Dev-Buddy-Stage-Skills]]
- [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets]]
- [[System Prompts Reference|Dev-Buddy-System-Prompts-Reference]]
- [[Chatroom|Dev-Buddy-Chatroom]]

### MCP Doc
- [[MCP Doc Quick Start|MCP-Doc-Quick-Start]]
- [[MCP Doc Skills Reference|MCP-Doc-Skills-Reference]]

### Project
- [[Roadmap]]
- [[Known Limitations]]
- [[FAQ]]
- [[Contributing]]
