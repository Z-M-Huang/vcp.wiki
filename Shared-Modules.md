# Shared Modules

v0.6.0 moved common runtime code into Bun workspace packages under `lib/*`. Plugin-local files remain as shims where older imports still exist.

## Workspace Packages

| Package | Purpose |
|---------|---------|
| `@vcp-lib/config` | Global/project VCP config loading, validation, merge semantics |
| `@vcp-lib/context-core` | Standards manifest fetching, applicability resolution, context formatting |
| `@vcp-lib/logging` | Structured diagnostic logging for hooks and Dev Buddy scripts |
| `@vcp-lib/runtime-adapter` | Host-neutral project-root detection |
| `@vcp-lib/llm-runner` | Preset types, preset I/O, API and CLI runner helpers |
| `@vcp-lib/prompt-assets` | Dev Buddy stage definitions and role prompt loading |

## Plugin Shims

`plugins/vcp/lib/` keeps CLI entrypoints used by skills and MCP tools:

```text
plugins/vcp/lib/
├── generate-context.ts
├── global-config.ts
├── resolve-config.ts
└── vcp-context-core.ts
```

Dev Buddy keeps compatibility shims for older imports:

```text
plugins/dev-buddy/types/stage-definitions.ts -> @vcp-lib/prompt-assets
plugins/dev-buddy/types/presets.ts           -> @vcp-lib/llm-runner
```

## MCP Prompt/Tool Pattern

Each plugin now exposes workflow text through its MCP server:

| Plugin | Prompt/resource namespace | Fallback tools |
|--------|---------------------------|----------------|
| VCP | `vcp://prompts/<command>` | `get_prompt`, `resolve_config`, `detect_installation` |
| Dev Buddy | `dev-buddy://prompts/<command>` | `get_prompt`, `get_run_state`, `get_stage_definition`, `list_presets` |
| MCP Doc | `mcp-doc://prompts/<command>` | `get_prompt`, `get_host_instructions` |

This keeps `SKILL.md` files thin and makes host differences explicit.

## Config Resolution

VCP config resolution order:

1. Project `.vcp/config.json`
2. Global `~/.vcp/config.json`
3. Built-in defaults

`ignore` arrays merge as a union. `severity` falls back to the global default when the project omits it. Scopes and compliance are project-owned at runtime.

## Logging

`@vcp-lib/logging` writes project-local logs only when debug is enabled. VCP hooks use `.vcp/vcp.log`; Dev Buddy scripts use `.vcp/dev-buddy.log`.
