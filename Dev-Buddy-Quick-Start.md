# Dev Buddy Quick Start

Dev Buddy is VCP's multi-AI Ralph workflow plugin. It ships 11 skills, 8 stage definitions, 7 role prompts, and no hooks.

## Install

Claude:

```text
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@dev-buddy
```

Codex:

```bash
git clone https://github.com/Z-M-Huang/vcp ~/.codex/plugins/vcp
cd ~/.codex/plugins/vcp
bun install
codex
```

## Configure

```text
/dev-buddy-config
```

Codex uses `$dev-buddy-config`.

The portal manages:
- `~/.vcp/dev-buddy.json` v5
- `~/.vcp/ai-presets.json` v2
- built-in and custom system prompts

## Run Ralph

Claude production path:

```text
/dev-buddy-ralph Add user authentication with JWT
```

Codex skill invocation:

```text
$dev-buddy-ralph Add user authentication with JWT
```

In v0.6.0, the LLM-driven production Ralph path is still the Claude stage-skill workflow. The Dev Buddy MCP server exposes a cross-host skeleton path (`ralph_start`, `ralph_next`, `ralph_list`, `ralph_health`) that persists state under `.vcp/ralph/<run-id>/` but does not yet run LLM step work.

## Workflow Shape

```text
Discovery -> Requirements+UAT -> Decomposition -> Plan-lint -> Build -> Code Review -> UAT
```

- User checkpoints after Discovery, Requirements, and Decomposition.
- Plan-lint validates red tests and backpressure commands before build attempts are consumed.
- Build runs one unit at a time through `build-loop-runner.ts`.
- Optional `unit-review` runs after a unit passes mechanical backpressure.
- Code Review and UAT can send work back to Build.

## Skill List

| Skill | Purpose |
|-------|---------|
| `/dev-buddy-ralph` | Full Ralph orchestrator |
| `/dev-buddy-discover` | Codebase and running-app discovery |
| `/dev-buddy-requirements` | Acceptance criteria and UAT design |
| `/dev-buddy-decompose` | Unit plan decomposition |
| `/dev-buddy-plan-lint` | Decomposition validation |
| `/dev-buddy-build` | Per-unit implementation |
| `/dev-buddy-code-review` | Multi-AI semantic review |
| `/dev-buddy-uat` | UAT execution |
| `/dev-buddy-once` | One task through one preset |
| `/dev-buddy-chatroom` | Multi-AI debate |
| `/dev-buddy-config` | Web portal |

## Next

- [[Dev Buddy Configuration|Dev-Buddy-Configuration]]
- [[Stage Skills Guide|Dev-Buddy-Stage-Skills]]
- [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets]]
- [[Web Portal Guide]]
