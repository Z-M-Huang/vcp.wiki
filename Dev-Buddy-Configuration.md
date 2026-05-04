# Dev Buddy Configuration

## Files

| File | Purpose |
|------|---------|
| `~/.vcp/dev-buddy.json` | v5 stage, pipeline, and retry settings |
| `~/.vcp/ai-presets.json` | v2 provider presets for subscription, API, and CLI executors |
| `~/.vcp/system-prompts/*.md` | Optional custom role prompts |
| `.vcp/plan/` | Legacy stage-skill Ralph plans and per-unit JSON state |
| `.vcp/ralph/<run-id>/` | MCP skeleton Ralph run state |

## v5 Schema

```json
{
  "version": "5.0",
  "stages": {
    "discovery": { "executors": [{ "system_prompt": "discoverer", "preset": "anthropic-subscription", "model": "sonnet" }] },
    "ralph-requirements": { "executors": [{ "system_prompt": "ralph-requirements-analyst", "preset": "anthropic-subscription", "model": "opus" }] },
    "decomposition": { "executors": [{ "system_prompt": "decomposer", "preset": "anthropic-subscription", "model": "opus" }] },
    "ralph-build": { "executors": [{ "system_prompt": "unit-builder", "preset": "anthropic-subscription", "model": "sonnet" }] },
    "ralph-code-review": { "executors": [{ "system_prompt": "ralph-code-reviewer", "preset": "anthropic-subscription", "model": "sonnet" }] },
    "ralph-uat": { "executors": [{ "system_prompt": "uat-evaluator", "preset": "anthropic-subscription", "model": "sonnet" }] },
    "unit-review": { "executors": [] }
  },
  "pipelines": {
    "ralph": ["discovery", "ralph-requirements", "decomposition", "ralph-build", "ralph-code-review", "ralph-uat"]
  },
  "max_iterations": 10,
  "max_build_attempts": 3,
  "max_outer_iterations": 3,
  "max_discovery_iterations": 3,
  "max_requirements_iterations": 3,
  "max_decomposition_iterations": 2
}
```

`plan-lint` is a stage definition invoked between decomposition and build. It is not listed in `pipelines.ralph` because the orchestrator treats it as a gate. `unit-review` is optional and disabled when its executor array is empty.

## Stage Types

| Stage | Role Prompt | Notes |
|-------|-------------|-------|
| `discovery` | `discoverer` | Multi-AI codebase and running-app exploration |
| `ralph-requirements` | `ralph-requirements-analyst` | ACs, UAT scenarios, risks |
| `decomposition` | `decomposer` | Unit plans, contracts, backpressure commands |
| `plan-lint` | stage definition only | Sandbox validation, no executor config |
| `ralph-build` | `unit-builder` | Single build executor, per-unit loop |
| `unit-review` | `unit-reviewer` | Optional semantic per-unit review |
| `ralph-code-review` | `ralph-code-reviewer` | Multi-AI flow tracing |
| `ralph-uat` | `uat-evaluator` | Single UAT executor |

## Executor Format

```json
{
  "system_prompt": "ralph-code-reviewer",
  "preset": "openai-api",
  "model": "gpt-5.4",
  "parallel": true
}
```

Rules:
- `system_prompt`, `preset`, and `model` are required.
- Adjacent executors with `parallel: true` run together.
- In a multi-executor stage, the last executor is the synthesizer and must not be parallel.
- `ralph-build` and `ralph-uat` are singleton stages.

## Migration

`pipeline-config.ts` auto-migrates v2, v3, and v4 configs to v5 on first load and writes a backup next to the original file. Legacy feature/bugfix pipelines become `pipelines.ralph`; old stage names map to the Ralph stage names above.

## Manage

```text
/dev-buddy-config
```

Codex uses `$dev-buddy-config`.

CLI validation:

```bash
bun plugins/dev-buddy/scripts/pipeline-config.ts validate --cwd /path/to/project
```
