# Getting Started

## Prerequisites

- **Bun** — required for VCP hooks, workflow scripts, and plugin MCP servers.
- **Claude Code** or **OpenAI Codex CLI v0.124.0+**.
- Optional: Docker image `zhironghuang/vcp:latest` with Claude Code, Codex CLI, Gemini CLI, Bun, and common dev tools.

## Claude Code Install

```text
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@vcp
/plugin install vcp@dev-buddy
/plugin install vcp@mcp-doc
```

Initialize a project:

```text
/vcp-init
/vcp-audit src/
```

## Codex CLI Install

```bash
git clone https://github.com/Z-M-Huang/vcp ~/.codex/plugins/vcp
cd ~/.codex/plugins/vcp
bun install

cd /path/to/your/project
codex
```

Inside Codex:

```text
$skills
/mcp
$vcp-init
$vcp-audit src/
```

Codex reads `.codex-plugin/plugin.json` and plugin-local `.mcp.json` files. If MCP servers do not appear, follow [`docs/codex-install.md`](https://github.com/Z-M-Huang/vcp/blob/main/docs/codex-install.md) and add absolute `mcp_servers` entries to `~/.codex/config.toml`.

## What `/vcp-init` Creates

Global config:

```json
{
  "$schema": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/schemas/vcp-global.schema.json",
  "standards_url": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/standards/manifest.json",
  "pluginRoot": "/absolute/path/to/plugins/vcp",
  "debug": false,
  "defaults": {}
}
```

Project config:

```json
{
  "$schema": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/schemas/vcp.schema.json",
  "version": "1.0",
  "scopes": {
    "web-frontend": true,
    "web-backend": true,
    "database": false
  },
  "compliance": [],
  "frameworks": ["react", "express"],
  "exclude": ["node_modules/**", "dist/**"],
  "severity": "medium",
  "ignore": [],
  "pluginRoot": "/absolute/path/to/plugins/vcp"
}
```

`pluginRoot` is retained for legacy launcher paths; the MCP servers also expose `detect_installation`, `validate_plugin_root`, and `resolve_config` for host-aware workflows.

## First VCP Checks

```text
/vcp-context              # or $vcp-context
/vcp-dependency-check     # or $vcp-dependency-check
/vcp-pre-commit-review    # or $vcp-pre-commit-review
```

## Dev Buddy First Run

Claude production path:

```text
/plugin install vcp@dev-buddy
/dev-buddy-config
/dev-buddy-ralph Add user authentication with JWT
```

Codex path:

```text
$dev-buddy-config
$dev-buddy-ralph Add user authentication with JWT
```

In v0.6.0 the Dev Buddy MCP tools (`ralph_start`, `ralph_next`, `ralph_list`, `ralph_health`) persist and advance skeleton run state under `.vcp/ralph/<run-id>/`; the LLM-driven production Ralph workflow remains the legacy Claude stage-skill path until MCP step handlers are ported.

## Docker Setup

```bash
git clone https://github.com/Z-M-Huang/vcp.git
cd vcp/docker
cp .env.example .env
docker compose up -d
docker exec -it vcp-docker bash
```

The default compose file persists Claude data under `HOST_CLAUDE_DATA_DIR`. Codex uses `/home/devuser/.codex`; add a separate mount for that path if you need Codex plugin data to survive container deletion.

## Next Steps

- [[Configuration]]
- [[Skills Reference]]
- [[Dev Buddy Quick Start|Dev-Buddy-Quick-Start]]
- [[Dev Buddy Configuration|Dev-Buddy-Configuration]]
- [[MCP Doc Quick Start|MCP-Doc-Quick-Start]]
