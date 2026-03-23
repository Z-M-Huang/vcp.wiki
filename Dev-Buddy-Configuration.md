# Dev Buddy Configuration

## Config File

**Location:** `~/.vcp/dev-buddy.json`

**Format:** v3 (executor-based). Auto-migrated from v2 on first load with backup.

**Management:** Use `/dev-buddy-config` web portal or edit JSON directly.

## v3 Config Schema

```json
{
  "version": "3.0",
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
  "feature_pipeline": ["requirements", "planning", "plan-review", "implementation", "code-review"],
  "bugfix_pipeline": ["rca", "requirements", "planning", "plan-review", "implementation", "code-review"],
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

| Stage Type | Purpose | Constraint |
|------------|---------|------------|
| `requirements` | Gather requirements | Allowed in feature + bugfix |
| `planning` | Create implementation plan | Allowed in feature + bugfix |
| `plan-review` | Review plan | Allowed in feature + bugfix |
| `implementation` | Implement the plan | Allowed in feature + bugfix |
| `code-review` | Review implementation | Allowed in feature + bugfix |
| `rca` | Root cause analysis | **Bugfix pipeline only** |

**Executor references:**
```json
{ "name": "executor-name", "parallel": true }
```

- `parallel: true` — adjacent parallel executors run simultaneously
- Default is sequential (one at a time)

### Validation Rules

- **Implementation stage:** Maximum 1 executor (`max_executors: 1`)
- **Synthesizer rule:** If a stage has more than 1 executor, the last executor must have `parallel: false` (or omit `parallel`). It acts as the synthesizer.
- **Active pipeline stages:** Every stage referenced in `feature_pipeline` or `bugfix_pipeline` must have at least 1 executor
- **Parallel field:** Must be boolean when present

### Pipelines

User-configurable ordered lists of stage types:

```json
{
  "feature_pipeline": ["requirements", "planning", "plan-review", "implementation", "code-review"],
  "bugfix_pipeline": ["rca", "requirements", "planning", "plan-review", "implementation", "code-review"]
}
```

Users can add, remove, and reorder stages via the config portal.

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

## Migration from v2

If your config lacks `"version": "3.0"`, it auto-migrates on first load:

1. Each v2 stage entry becomes an executor
2. Stage types are deduplicated into the stages config
3. Pipeline arrays become ordered stage type lists
4. v2 config backed up to `~/.vcp/dev-buddy.json.v2.backup`

No manual action needed.

## CLI Commands

```bash
bun pipeline-config.ts validate-v3   # Validate current config
bun pipeline-config.ts migrate       # Explicitly trigger migration
bun system-prompts.ts list           # List all system prompts
```
