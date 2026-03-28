# Dev Buddy Configuration

## Config File

**Location:** `~/.vcp/dev-buddy.json`

**Format:** v4 (custom pipelines). Auto-migrated from v3/v2 on first load with backup.

**Management:** Use `/dev-buddy-config` web portal or edit JSON directly.

## v4 Config Schema

```json
{
  "version": "4.0",
  "executors": {
    "opus-planner": {
      "system_prompt": "planner",
      "preset": "anthropic-subscription",
      "model": "opus"
    },
    "sonnet-reviewer": {
      "system_prompt": "code-reviewer",
      "preset": "anthropic-subscription",
      "model": "sonnet"
    }
  },
  "stages": {
    "requirements": { "executors": [{ "name": "default-requirements" }] },
    "planning": { "executors": [{ "name": "opus-planner" }] },
    "plan-review": { "executors": [{ "name": "sonnet-reviewer" }] },
    "implementation": { "executors": [{ "name": "default-implementer" }] },
    "code-review": {
      "executors": [
        { "name": "sonnet-reviewer", "parallel": true },
        { "name": "codex-reviewer", "parallel": true }
      ]
    },
    "rca": {
      "executors": [
        { "name": "default-rca-sonnet", "parallel": true },
        { "name": "default-rca-opus", "parallel": true }
      ]
    }
  },
  "pipelines": {
    "feature": ["requirements", "planning", "plan-review", "implementation", "code-review"],
    "bug-fix": ["rca", "requirements", "planning", "plan-review", "implementation", "code-review"]
  },
  "max_iterations": 10,
  "max_tdd_iterations": 5
}
```

## Config Sections

### Executors

An executor combines a role prompt with an AI provider and model. The `system_prompt` field references a role prompt by name.

| Field | Required | Description |
|-------|----------|-------------|
| `system_prompt` | Yes | Name of the role prompt (from `system-prompts/built-in/` or `~/.vcp/system-prompts/`) |
| `preset` | Yes | AI preset name (from `~/.vcp/ai-presets.json`) |
| `model` | Yes | Model identifier (validated against preset's models list) |

### Stages

6 fixed stage types, each with an ordered list of executor references:

| Stage Type | Purpose |
|------------|---------|
| `requirements` | Gather requirements |
| `planning` | Create implementation plan |
| `plan-review` | Review plan |
| `implementation` | Implement the plan |
| `code-review` | Review implementation |
| `rca` | Root cause analysis |

Any stage can appear in any pipeline — there are no per-stage pipeline constraints.

**Executor references:**
```json
{ "name": "executor-name", "parallel": true }
```

- `parallel: true` — adjacent parallel executors run simultaneously
- Default is sequential (one at a time)

### Validation Rules

- **Implementation stage:** Maximum 1 executor (`max_executors: 1`)
- **Synthesizer rule:** If a stage has more than 1 executor, the last executor must have `parallel: false` (or omit `parallel`). It acts as the synthesizer.
- **Active pipeline stages:** Every stage referenced in any pipeline must have at least 1 executor
- **Parallel field:** Must be boolean when present

### Pipelines

User-configurable named pipelines. Each pipeline is an ordered list of stage types:

```json
{
  "pipelines": {
    "feature": ["requirements", "planning", "plan-review", "implementation", "code-review"],
    "bug-fix": ["rca", "requirements", "planning", "plan-review", "implementation", "code-review"],
    "hotfix": ["rca", "implementation", "code-review"]
  }
}
```

- Pipeline names must match `/^[a-z0-9][a-z0-9-]*$/` (lowercase alphanumeric + hyphens, max 50 chars)
- Users can create, rename, delete, and reorder pipelines via the config portal
- Run any pipeline with `/dev-buddy-run <pipeline-name>` (e.g., `/dev-buddy-run feature`)
- `/dev-buddy-feature-implement` and `/dev-buddy-bug-fix` are deprecated aliases — use `/dev-buddy-run feature` and `/dev-buddy-run bug-fix` instead

### Settings

| Field | Default | Description |
|-------|---------|-------------|
| `max_iterations` | 10 | Maximum fix/re-review iterations per pipeline run |
| `max_tdd_iterations` | 5 | Maximum test-fail retries per implementation step |

## Other Config Files

| File | Purpose |
|------|---------|
| `~/.vcp/ai-presets.json` | AI provider presets (subscription, API, CLI) |
| `~/.vcp/system-prompts/*.md` | Custom system prompts |
| `~/.vcp/dev-buddy-chatroom.json` | Chatroom participant config |
| `~/.claude/plans/` | Plan file — all pipeline phases append to one file (Claude Code native plan mode) |

## Migration

### From v3

If your config has `"version": "3.0"`, it auto-migrates on first load:

1. `feature_pipeline` becomes `pipelines.feature`
2. `bugfix_pipeline` becomes `pipelines["bug-fix"]`
3. v3 config backed up to `~/.vcp/dev-buddy.json.v3.backup`

### From v2

If your config lacks a `"version"` field, it auto-migrates through v3 to v4:

1. Each v2 stage entry becomes an executor
2. Stage types are deduplicated into the stages config
3. Pipeline arrays become named pipelines under `pipelines`
4. v2 config backed up to `~/.vcp/dev-buddy.json.v2.backup`

No manual action needed for either migration.

## CLI Commands

```bash
bun pipeline-config.ts validate-v4   # Validate current config
bun pipeline-config.ts migrate       # Explicitly trigger migration
bun system-prompts.ts list           # List all system prompts
```
