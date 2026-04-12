# AI Provider Presets

Presets configure which AI providers are used for each pipeline stage. They are stored at `~/.vcp/ai-presets.json`.

## Preset Types

Dev Buddy supports three preset types:

### Subscription Preset

Uses Claude via the Task tool (your existing Claude Code subscription). No API key needed.

```json
{
  "type": "subscription",
  "name": "My Claude Subscription"
}
```

This is the default — an `anthropic-subscription` preset is auto-created on first run. It supports `sonnet`, `opus`, and `haiku` models.

### API Preset

Connects to any Anthropic-compatible or OpenAI-compatible endpoint. Requires an API key.

```json
{
  "type": "api",
  "name": "OpenRouter",
  "base_url": "https://openrouter.ai/api/v1",
  "api_key": "sk-or-...",
  "models": ["anthropic/claude-sonnet-4-5", "anthropic/claude-opus-4"]
}
```

API presets use a per-invocation task runner (`api-task-runner.ts`) that uses the Vercel AI SDK with the appropriate provider constructor based on the `protocol` field, runs one task, outputs JSON to stdout, and exits. Each invocation is independent — multiple instances run in parallel safely. Tools (read, write, edit, bash, glob, grep) are provided by the `agentool` library.

**Optional API fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `protocol` | `'anthropic'` \| `'openai'` | `'anthropic'` | API protocol — determines which Vercel AI SDK provider constructor is used |
| `reasoning_effort` | string | — | OpenAI only: `'minimal'`, `'low'`, `'medium'`, `'high'`, or `'xhigh'` |
| `max_output_tokens` | number | 16384 | OpenAI only: maximum output tokens per API call. Must be a positive integer ≤ 1,000,000 |
| `timeout_ms` | number | 300000 | Per-task wall-clock timeout in milliseconds (default 5 min) |

**Protocol routing:**

| Protocol | Vercel AI SDK Provider | API Style |
|----------|----------------------|-----------|
| `anthropic` (default) | `@ai-sdk/anthropic` | Anthropic Messages API |
| `openai` | `@ai-sdk/openai` (Chat Completions) | OpenAI Chat Completions API |

Credentials (`api_key`, `base_url`) are passed directly to the provider constructor — no environment variable mapping needed.

**Example: OpenAI-compatible API preset:**

```json
{
  "type": "api",
  "name": "My OpenAI Provider",
  "protocol": "openai",
  "base_url": "https://api.example.com",
  "api_key": "sk-...",
  "models": ["gpt-5"],
  "reasoning_effort": "medium",
  "max_output_tokens": 4096
}
```

The `protocol` field is always editable in the web portal. When `max_output_tokens` is set, connectivity tests use that value; if the model rejects it (HTTP 400 with a token-limit error), the portal shows a hint suggesting you lower the value. Base URL normalization automatically strips trailing `/v1` or `/v1/` on save.

### CLI Preset

Invokes an external CLI tool (like Codex CLI) with command templates.

```json
{
  "type": "cli",
  "name": "OpenAI Codex CLI",
  "command": "codex",
  "args_template": "exec --full-auto --model {model} {prompt}",
  "models": ["o3", "o4-mini"]
}
```

**Available placeholders** in `args_template`:
- `{model}` — Model name from stage config (validated against `models[]`)
- `{output_file}` — Derived output file path
- `{schema_path}` — Path to JSON schema for structured output validation
- `{prompt}` — AI-generated review/task prompt
- `{reasoning_effort}` — Reasoning effort level (only when `supports_reasoning_effort` is true)

**Optional CLI fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `resume_args_template` | string | — | Template for resuming a session |
| `supports_resume` | boolean | false | Whether the CLI tool supports session resume |
| `supports_reasoning_effort` | boolean | false | Whether the tool supports reasoning effort config |
| `reasoning_effort` | string | — | Default reasoning effort: `low`, `medium`, `high`, or `xhigh` |
| `timeout_ms` | number | 1200000 | Custom timeout in milliseconds (default 20 min) |

## Full Preset Config Format

```json
{
  "version": "2.0",
  "presets": {
    "anthropic-subscription": {
      "type": "subscription",
      "name": "Anthropic Subscription"
    },
    "openrouter": {
      "type": "api",
      "name": "OpenRouter",
      "base_url": "https://openrouter.ai/api/v1",
      "api_key": "sk-or-...",
      "models": ["anthropic/claude-sonnet-4-5"]
    },
    "my-openai-provider": {
      "type": "api",
      "name": "My OpenAI Provider",
      "protocol": "openai",
      "base_url": "https://api.example.com",
      "api_key": "sk-...",
      "models": ["gpt-5"],
      "reasoning_effort": "medium",
      "max_output_tokens": 4096
    },
    "codex-cli": {
      "type": "cli",
      "name": "OpenAI Codex CLI",
      "command": "codex",
      "args_template": "exec --full-auto --model {model} {prompt}",
      "models": ["o3", "o4-mini"]
    }
  }
}
```

## Managing Presets

### Web Portal

```
/dev-buddy-config
```

The AI Presets tab provides a visual interface for managing all presets with secure credential handling (keys masked by default, reveal button with rate limiting). You can test connectivity before or after saving — click "Test Connectivity" in the add/edit form to verify credentials without saving them first.

### CLI Management

```
/dev-buddy-config
```

Operations:
- **List** — Display all presets with masked credentials
- **Add** — Create a new preset (API, subscription, or CLI)
- **Update** — Modify fields on an existing preset (read-merge-write)
- **Remove** — Delete a preset (warns if referenced in pipeline config)

## Using Presets in Stage Config

Reference a preset by name in the `preset` field of any stage executor:

```json
{
  "stages": {
    "ralph-code-review": {
      "executors": [
        { "system_prompt": "ralph-code-reviewer", "preset": "codex-cli", "model": "o3" }
      ]
    }
  }
}
```

The `model` value must be in the preset's `models` array (for API/CLI presets) or a valid Claude model name (for subscription presets).

### `--allowed-tools` Enforcement

API executors dispatched via `api-task-runner.ts` receive `--allowed-tools` based on the stage definition's `tools` frontmatter. This structurally restricts which tools the API executor can call. The tool registry (`TOOL_REGISTRY` in `api-task-runner.ts`) provides canonical Anthropic-to-OpenAI tool name mapping.

Subscription executors (Agent tool) and CLI executors cannot be structurally restricted — they rely on prompt-level enforcement only.

## Security

- **Key masking** — API keys are masked in all log output and web portal display (last 4 chars only)
- **Localhost-only** — The web portal CORS is restricted to the exact `http://localhost:{port}` origin
- **Auto-shutdown** — The web portal shuts down after 60 minutes of inactivity
- **Environment variables** — Prefer providing credentials via environment variables rather than hardcoding
- **Model validation** — Model identifiers must match `/^[a-zA-Z0-9._-]+$/` to prevent shell metacharacter injection
- **File permissions** — Preset file (`~/.vcp/ai-presets.json`) is written with `0o600` permissions (owner read/write only)
- **Direct API calls** — API task runner calls provider APIs directly via Vercel AI SDK (no subprocess spawning for API presets)
