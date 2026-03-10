# Web Portal Guide

The Dev Buddy web portal (`/dev-buddy-config`) is where you manage AI presets, pipeline stages, and chatroom participants. This page covers each tab field by field.

## Launching the Portal

```
/dev-buddy-config
```

The portal starts on a random port (printed to stdout), attempts to open your browser, and shuts down after 60 minutes of inactivity.

If the browser doesn't auto-open (SSH, Docker, headless environments), navigate to the printed URL manually:
```
Web portal running at http://localhost:41887
```

The portal is **localhost-only** — CORS restricts requests to the exact `http://localhost:{port}` origin.

---

## Tab 1: AI Presets

Manages presets stored in `~/.vcp/ai-presets.json`. Presets tell pipeline stages where to send their work.

### Viewing Existing Presets

Each preset is shown as a card with:
- **Preset name** (the key used in pipeline config)
- **Type badge** — `subscription`, `api`, or `cli`
- **Display name** — Human-readable label
- **Details** — Provider-specific fields (base URL, models, command, etc.)
- **Action buttons** — Test, Edit, Remove

API keys are **masked by default** (showing the first 3 and last 4 characters, e.g., `sk-***x789`). Click **Reveal** to show the full key temporarily. Click **Hide** to mask it again.

### Adding a Subscription Preset

Subscription presets use your Claude Code subscription. The default `anthropic-subscription` preset is auto-created — you rarely need to add another.

1. Click **+ Add Preset**
2. Enter a **Preset Name** (key) — e.g., `my-claude`
3. Enter a **Display Name** — e.g., `My Claude Subscription`
4. Select **Type: Subscription**
5. Click **Add Preset**

Subscription presets have no additional fields. They support `sonnet`, `opus`, and `haiku` models.

### Adding an API Preset

API presets connect to Anthropic-compatible or OpenAI-compatible endpoints.

1. Click **+ Add Preset**
2. Enter a **Preset Name** — e.g., `openrouter`
3. Enter a **Display Name** — e.g., `OpenRouter API`
4. Select **Type: API**
5. Configure the API fields:

| Field | What to enter | Example |
|-------|--------------|---------|
| **API Format** | `Anthropic` for Claude-compatible APIs, `OpenAI` for GPT-compatible APIs | Anthropic |
| **Base URL** | Provider's API endpoint (trailing `/v1` is auto-stripped) | `https://openrouter.ai/api/v1` |
| **Provider Credential** | Your API key for this provider | `sk-or-v1-abc123...` |
| **Models** | Comma-separated model IDs (case-sensitive, only letters/numbers/dots/hyphens/underscores — no slashes) | `claude-sonnet-4-5-20250514, claude-opus-4-20250514` |
| **Task Timeout** | Minutes before a task times out (default: 5 min) | `10` |

**OpenAI format only:**

| Field | What to enter | Notes |
|-------|--------------|-------|
| **Reasoning Effort** | Optional: minimal, low, medium, high, xhigh | Only for reasoning models (o-series) |
| **Max Output Tokens** | Optional: max tokens per response (default 16384) | Reduce if the model rejects the default |

6. Click **Test Connectivity** — Sends a minimal request to verify credentials. Shows pass/fail per model with latency.
7. Click **Add Preset**

### Adding a CLI Preset

CLI presets invoke external tools like Codex CLI.

1. Click **+ Add Preset**
2. Enter a **Preset Name** — e.g., `codex-cli`
3. Enter a **Display Name** — e.g., `OpenAI Codex CLI`
4. Select **Type: CLI**
5. Configure the CLI fields:

| Field | What to enter | Example |
|-------|--------------|---------|
| **Command** | The CLI tool's binary name (must be on `$PATH`) | `codex` |
| **Args Template** | Command template for pipeline stages. Available placeholders: `{model}`, `{output_file}`, `{schema_path}`, `{prompt}`, `{reasoning_effort}` | `exec --full-auto --model {model} -o {output_file} --output-schema {schema_path} {prompt}` |
| **One-Shot Args Template** | Template for `/dev-buddy-once`. Placeholders: `{model}`, `{prompt}`, `{reasoning_effort}` | `exec --full-auto --model {model} "{prompt}"` |
| **Models** | Comma-separated model IDs | `o3, o4-mini` |
| **Timeout** | Minutes before a task times out (default: 20 min) | `30` |

**Optional checkboxes:**

| Checkbox | Effect |
|----------|--------|
| **Supports Resume** | Shows the resume args template field. Enable if the CLI tool supports session resume. |
| **Supports Reasoning Effort** | Shows reasoning effort selector and adds `{reasoning_effort}` placeholder support. |

6. Click **Test Command** — Verifies the command exists on `$PATH`. Shows the resolved binary path.
7. Click **Add Preset**

### Editing a Preset

Click **Edit** on any preset card. The add form opens pre-filled with the preset's current values. The preset name (key) and type are locked — you can change all other fields. Click **Update Preset** to save.

### Removing a Preset

Click **Remove** on any preset card. If the preset is referenced in pipeline or chatroom config, consider updating those configs first.

### Testing a Saved Preset

Click **Test** on any preset card to verify connectivity without editing:
- **API presets** — Sends a minimal request per model. Anthropic-format presets retry up to 3 attempts with backoff; OpenAI-format presets make a single attempt. Shows pass/fail, latency (ms), attempt count, and error category if failed.
- **CLI presets** — Checks if the command exists on `$PATH`. Shows the resolved path.
- **Subscription presets** — Shows an info message (no connectivity test needed).

---

## Tab 2: Pipeline Config

Configures pipeline stages stored in `~/.vcp/dev-buddy.json`.

### Sub-Tabs

The Pipeline Config tab has two sub-tabs:
- **Feature Pipeline** — For `/dev-buddy-feature-implement`
- **Bug-Fix Pipeline** — For `/dev-buddy-bug-fix`

### Reading a Stage Card

Each stage is shown as a card with:

```
[drag handle]  [stage-type badge]  [provider dropdown]  [parallel checkbox]  [model dropdown]  [x delete]
```

- **Drag handle** (left dots) — Drag to reorder stages
- **Stage type badge** — Color-coded: requirements, planning, plan-review, implementation, code-review, rca
- **Provider dropdown** — Which preset runs this stage
- **Parallel checkbox** — (review stages only) Run in parallel with adjacent parallel stages
- **Review Gate checkbox** — (requirements/planning only) Pause for user approval after this stage
- **Model dropdown** — Which model to use (populated from the selected preset's model list)
- **Delete button** — Remove this stage (not available on implementation)

### Adding a Stage

1. At the bottom of the pipeline, find the **"Select stage type to add..."** dropdown
2. Choose a stage type (available types depend on what's already in the pipeline — singletons are excluded if already present)
3. Click **+ Add Stage**
4. Configure the provider and model on the new card
5. Drag it to the desired position

### Reordering Stages

Drag any stage card by its handle (dots on the left) to a new position. The pipeline executes in top-to-bottom order.

**Note for bug-fix pipeline:** RCA stages are grouped in an "RCA Stages" section at the top. They must remain contiguous at the beginning.

### Configuring Parallel Stages

Check the **Parallel** checkbox on adjacent review stages to make them run simultaneously:

```
plan-review  [anthropic-subscription / sonnet]  [x] Parallel
plan-review  [anthropic-subscription / opus]    [x] Parallel
plan-review  [codex-cli / o3]                   [ ] Parallel  ← sequential gate
```

In this example, the first two plan reviews run in parallel. The third waits for both to finish before running.

### Configuring Phased Reviews

On **implementation** stage cards, you'll see a collapsible **Phased Reviews** section:

1. Click **"Phased Reviews (0)"** to expand
2. Click **+ Add Reviewer** to add a phased reviewer
3. Select a provider and model for each reviewer
4. Optionally check **Parallel** to run adjacent reviewers simultaneously
5. Drag reviewers to reorder

Phased reviewers verify each implementation step before the next begins. See [[Phased Reviews|Dev-Buddy-Phased-Reviews]] for the full workflow.

### Pipeline Settings

Below the stage list, you'll find global settings:

| Setting | Default | What it controls |
|---------|---------|-----------------|
| **Max Review Iterations** | 10 | Total re-review cycles across all stages before escalating |
| **Max Phased Review Iterations per Step** | 3 | Fix/re-review cycles per step during phased implementation |
| **Review Interval** | 1 | How many implementation steps before a phased review triggers |
| **Team Name Pattern** | `pipeline-{BASENAME}-{HASH}` | Naming pattern for the pipeline team used in task tracking |

### Bug-Fix Pipeline: RCA Group

The bug-fix pipeline shows an **RCA Stages** group at the top. RCA stages must remain contiguous at the beginning of the pipeline.

The RCA group has a **Review Gate** checkbox: when checked (`rca_review_gate: true`), the pipeline pauses after all RCA stages complete and the orchestrator consolidates findings. You review and approve the diagnosis before the fix begins.

### Resetting to Defaults

Click **Reset to Default** to restore the factory default pipeline (9 stages for feature, 7 for bug-fix). This does not save automatically — click **Save Config** to persist.

### Saving

Click **Save Config** (top-right) to write the pipeline config to `~/.vcp/dev-buddy.json`. The portal validates the config before saving — invalid configurations (missing models, wrong stage types) are rejected with an error message.

---

## Tab 3: Chatroom

This tab configures chatroom participants stored in `~/.vcp/dev-buddy-chatroom.json`.

### Adding Participants

1. Click **+ Add Participant**
2. Select a **Preset** from the dropdown (must already exist in AI Presets)
3. Select a **Model** for that preset
4. Repeat for additional participants (up to 10)

Claude is always a built-in participant — you don't need to add it here. These are the *external* participants that debate alongside Claude.

**Note:** CLI presets can only be used as chatroom participants if they have `one_shot_args_template` configured.

### Setting Max Rounds

Adjust the **Max Rounds** input (1-10). Controls how many rounds of debate run before the chatroom gives you results whether or not the models agreed.

- **1 round** — Each participant responds once, Claude synthesizes. No iteration.
- **3 rounds (default)** — Up to 3 rounds of debate seeking consensus.
- **5+ rounds** — For complex topics where convergence is difficult.

### Saving

Click **Save Config** to write the chatroom config. Participant presets and models are validated against your saved presets.

### Resetting to Defaults

Click **Reset to Default** to clear all participants and reset max rounds to 3.

---

## Common Tasks

### "I want to use OpenRouter as a reviewer"

1. **AI Presets tab** → + Add Preset → Type: API → Fill in OpenRouter base URL and API key → Add models → Test Connectivity → Add Preset
2. **Pipeline Config tab** → Add a `code-review` stage → Set provider to your OpenRouter preset → Select model → Save Config

### "I want Codex as the final gate"

1. **AI Presets tab** → + Add Preset → Type: CLI → Command: `codex` → Fill args template → Add models (o3, o4-mini) → Test Command → Add Preset
2. **Pipeline Config tab** → Add a `code-review` stage at the bottom → Set provider to your Codex preset → Select model → Uncheck Parallel (so it runs last) → Save Config

### "I want faster pipelines"

**Pipeline Config tab** → Remove extra review stages (keep at least one code-review) → Save Config

### "I want phased implementation reviews"

**Pipeline Config tab** → Find the implementation card → Expand "Phased Reviews" → + Add Reviewer → Configure provider/model → Save Config

---

## Troubleshooting the Portal

| Issue | Cause | Fix |
|-------|-------|-----|
| Browser doesn't open | Headless/SSH/Docker environment | Navigate to the printed URL manually |
| "Failed to load presets" | Config file permissions | Check `~/.vcp/ai-presets.json` exists and is readable |
| "Network error" | Portal shut down | Re-run `/dev-buddy-config` |
| Test shows "Fail" for a model | Wrong model name or expired key | Verify model name matches provider's API exactly (case-sensitive) |
| Can't add a stage type | Singleton already exists | Only one requirements, planning, and implementation stage allowed per pipeline |

---

## See Also

- [[Dev Buddy Configuration|Dev-Buddy-Configuration]] — Full config schema reference
- [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets]] — Preset type details and security
- [[Configuration Recipes]] — Ready-to-use configurations for common scenarios
