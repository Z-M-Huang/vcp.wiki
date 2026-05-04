# Web Portal Guide

`/dev-buddy-config` starts the Dev Buddy configuration portal. Codex uses `$dev-buddy-config`.

## What It Manages

| Area | File |
|------|------|
| Dev Buddy stages and settings | `~/.vcp/dev-buddy.json` v5 |
| AI provider presets | `~/.vcp/ai-presets.json` v2 |
| Custom system prompts | `~/.vcp/system-prompts/*.md` |

## Stages

The portal edits executor lists for:

- `discovery`
- `ralph-requirements`
- `decomposition`
- `ralph-build`
- `ralph-code-review`
- `ralph-uat`
- `unit-review`

`plan-lint` is a stage definition gate and does not need executors.

## Presets

Preset types:

| Type | Use |
|------|-----|
| `subscription` | Claude Code subscription path |
| `api` | Vercel AI SDK provider path for Anthropic/OpenAI |
| `cli` | External CLI process path |

API presets are required for script-first flows that run outside a host-native subscription tool.

## Settings

Important values:

- `max_build_attempts`
- `max_outer_iterations`
- `max_discovery_iterations`
- `max_requirements_iterations`
- `max_decomposition_iterations`
- `config_port`
- `theme`

## Validation

The portal writes v5 config and relies on `pipeline-config.ts` validation:

- active pipeline stages must have executors
- optional `unit-review` may be empty
- singleton stages stay singleton
- final synthesizer in multi-executor stages must not be parallel

## Troubleshooting

If the portal cannot start:

```bash
bun plugins/dev-buddy/scripts/pipeline-config.ts validate --cwd /path/to/project
```

If the port is busy, change `config_port` in `~/.vcp/dev-buddy.json`.
