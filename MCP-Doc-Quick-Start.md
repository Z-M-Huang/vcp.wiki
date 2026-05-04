# MCP Doc Quick Start

MCP Doc generates a `.mcp/manifest.yml` for git-doc-mcp and creates search/path/tree tools for project documentation.

## Install

Claude:

```text
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@mcp-doc
```

Codex:

```bash
git clone https://github.com/Z-M-Huang/vcp ~/.codex/plugins/vcp
cd ~/.codex/plugins/vcp
bun install
codex
```

## Initialize Docs

```text
/mcp-doc-init
```

Codex uses `$mcp-doc-init`.

Creates:

```text
.mcp/
├── manifest.yml
└── actions/
    ├── search-docs.js
    ├── get-doc-tree.js
    └── get-applicable-docs.js
.mcp.json
```

The plugin's own MCP Doc guidance server is separate from the generated git-doc-mcp server that serves the target project's manifest.

## Common Commands

| Command | Purpose |
|---------|---------|
| `/mcp-doc-init` | Scan docs and create manifest/tools |
| `/mcp-doc-scan` | Report documentation coverage gaps |
| `/mcp-doc-generate <path|all>` | Generate missing README-style docs |
| `/mcp-doc-sync` | Update manifest after docs change |
| `/mcp-doc-add-tool` | Add a custom manifest-backed tool |

Codex equivalents use `$`.

## Host Notes

MCP Doc exposes workflow prompts/resources through `mcp-doc://prompts/<command>` and fallback tool `get_prompt`. Codex users should call `get_prompt` or `get_host_instructions` when resources are not auto-injected.

## Next

- [[MCP Doc Skills Reference|MCP-Doc-Skills-Reference]]
- [[Known Limitations]]
