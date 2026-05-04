# Known Limitations

## VCP Security Gate

### Regex checks are not taint tracking

`security-gate.ts` inspects the current Write/Edit/Bash payload. It cannot follow a value from one file or variable into a later sink.

Mitigation: run `/vcp-audit` or `/vcp-pre-commit-review` for AI-driven flow analysis.

### Bash obfuscation coverage is targeted

CWE-116 checks catch decode-to-shell patterns such as base64/xxd piped into shell execution. Less common multi-stage shell obfuscation can still slip through.

### PostToolUse is advisory

`test-quality-warning.ts` reports mock-abuse findings after Write/Edit. It does not block. Treat it as a warning and use `/vcp-review-tests` for deeper analysis.

## Standards

### Default standards URL tracks main

The default `standards_url` points at the repository's `main` branch. This keeps standards current before v1.0 but means they are mutable. Organizations that require pinning should point `standards_url` to a tagged release or internal mirror.

## Host Differences

### Codex may not auto-inject MCP resources

Use paired tools such as `get_prompt`, `get_run_state`, `get_stage_definition`, `list_presets`, and `resolve_config` when resources are not visible in context.

### Claude-specific UI metadata is ignored by Codex

Codex may ignore SKILL frontmatter such as `allowed-tools` or `argument-hint`. Runtime enforcement belongs in scripts, hooks, and MCP tools.

## Dev Buddy

### MCP Ralph is a skeleton in v0.6.0

`ralph_start`, `ralph_next`, `ralph_list`, and `ralph_health` are real MCP tools. They persist state under `.vcp/ralph/<run-id>/` and exercise state transitions, locking, leases, prompts, resources, and paired tools. The six step handlers do not yet perform LLM-driven work.

Production Ralph feature work should use the legacy Claude stage-skill workflow until the MCP step ports land.

### API tool restrictions do not cover every executor type

API executors can be structurally restricted by the agentool tool registry. Subscription and CLI executors rely on prompt-level restrictions.

### Mechanical excerpts may contain sensitive output

Build failures persist stdout/stderr head and tail excerpts in per-unit JSON state so retries survive restarts. If your test tooling prints secrets, those excerpts can be shown to later executors.

Mitigation: configure tools not to print secrets, and avoid passing secrets through test output.

### Head/tail excerpts can miss middle-of-stream failures

Only bounded head and tail snippets are carried into retry context. Extremely verbose tools can hide the useful line in the middle.

Mitigation: reduce test runner verbosity or filter logs before running backpressure commands.

## MCP Doc

`mcp-doc-init` and `mcp-doc-scan` are the most deterministic paths. Generate/sync workflows remain guided by MCP prompts and host tools rather than a fully deterministic runner in v0.6.0.
