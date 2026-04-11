# Web Portal Guide

The Dev Buddy web portal (`/dev-buddy-config`) is where you manage AI presets, executors, stages, pipelines, role prompts, and settings.

## Launching the Portal

```bash
/dev-buddy-config
```

Opens a localhost-only web portal with auto-shutdown after 60 minutes of inactivity.

**Theme:** Defaults to light mode. Toggle dark mode via the button in the header. Preference persists across sessions.

## Tabs

### AI Presets

Manage AI provider credentials. Three preset types:

| Type | Description | Fields |
|------|-------------|--------|
| **Subscription** | Anthropic Claude subscription | Name only |
| **API** | External API provider | Base URL, API key, models, protocol (Anthropic/OpenAI), timeout |
| **CLI** | Command-line tool (e.g., Codex) | Command, args template, models, timeout |

**Actions:** Add, edit, delete, test connectivity, reveal/hide API keys.

### Role Prompts

View built-in role prompts and manage custom ones. Role prompts define the agent's persona and expertise — stage rules (output format, process, completion requirements) are provided automatically by stage definitions.

- **Built-in** (read-only) — shipped with the plugin in `system-prompts/built-in/`
- **Custom** — user-created in `~/.vcp/system-prompts/`. Use `/dev-buddy-create-prompt` for guided creation.

Each prompt shows: name, source (built-in/custom), description.

### Executors

Create and manage executors. Each executor combines:
- **System Prompt** — the agent's behavior (from System Prompts tab)
- **Preset** — the AI provider (from AI Presets tab)
- **Model** — which model to use

**Actions:** Create, delete. Executors referenced by stages cannot be deleted.

### Stages

6 fixed stage types. Each stage has an ordered list of executor assignments:

| Stage | Purpose |
|-------|---------|
| `requirements` | Requirements gathering |
| `planning` | Implementation planning |
| `plan-review` | Plan validation |
| `implementation` | Code implementation |
| `code-review` | Code validation |
| `rca` | Root cause analysis |

Each executor in a stage has a **Parallel** toggle:
- **ON** — runs simultaneously with adjacent parallel executors
- **OFF** — runs sequentially after parallel group completes

- **Synthesizer badge:** When a stage has multiple executors, the last row shows a "Synthesizer" badge. Its parallel checkbox is automatically disabled.
- **Max executors:** Singleton stages (`ralph-build`, `ralph-uat`) allow max 1 executor. The "Add Executor" button is disabled for these stages.
- **Parallel toggle hidden:** For singleton stages (`ralph-build`, `ralph-uat`), the parallel checkbox is hidden since these stages always have a single executor.

### Pipelines

Create and manage custom named pipelines. Each pipeline is an ordered list of stages.

**Default pipelines:**
- **feature** — requirements → planning → plan-review → implementation → code-review
- **bug-fix** — rca → requirements → planning → plan-review → implementation → code-review

**CRUD operations:**
- **Create** — Add a new pipeline with a custom name and stage sequence
- **Rename** — Change a pipeline's name (updates all references)
- **Delete** — Remove a pipeline (with confirmation)
- **Edit** — Add, remove, and reorder stages within a pipeline

**Pipeline name rules:** Must match `/^[a-z0-9][a-z0-9-]*$/` (lowercase alphanumeric + hyphens, max 50 chars).

Any stage type can appear in any pipeline — there are no per-stage pipeline constraints.

### Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Max Iterations | 10 | Maximum fix/re-review iterations per pipeline run |
| Max TDD Iterations | 5 | Maximum test-fail retries per implementation step |

### Chatroom

Configure participants for multi-AI competitive debate (`/dev-buddy-chatroom`):
- Add participants (preset + model)
- Set max rounds (1-10)
- Maximum 10 participants
- **System Prompt (Persona):** Each participant can optionally have a system prompt to give it a specific AI persona (e.g., "code-reviewer", "planner"). Select from the dropdown or leave as "No Persona" for general-purpose behavior.
- **Config location:** Chatroom config is stored at `~/.vcp/dev-buddy-chatroom.json`, separate from the main pipeline config.
- **Parallel execution:** Each participant receives the topic in parallel, producing independent responses before deliberation rounds begin.
- **Persona behavior:** System prompts give participants specific personas, shaping how they analyze the topic and what perspective they bring to the debate.

## Security

- **Localhost-only** — CORS restricted to exact `http://localhost:{port}` origin
- **API keys masked** — reveal via rate-limited button
- **Auto-shutdown** — 60-minute inactivity timeout
- **Field allowlisting** — PUT endpoints accept only known fields (CWE-915)
