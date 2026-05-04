# Roadmap

## Current Status: v0.6.0

VCP v0.6.0 is the cross-host documentation/runtime alignment release:

- VCP plugin: 10 skills, 1 agent, 4 hooks.
- Dev Buddy plugin: 11 skills, 8 stage definitions, 7 role prompts, 0 hooks.
- MCP Doc plugin: 5 skills.
- Claude Code marketplace manifests remain supported.
- Codex plugin manifests and `.mcp.json` files are now shipped.
- Shared runtime code moved into `lib/*` workspace packages.
- Dev Buddy v5 config and persisted per-unit JSON state are documented.

## Completed

- 41 standards across 12 scopes.
- VCP three-layer enforcement model.
- Security gate with 21 patterns across 9 CWEs.
- Global/project config with merged ignores and global defaults.
- Dev Buddy Ralph stage-skill workflow with plan-lint, build-actions boundaries, optional unit-review, and disk-backed state.
- Plugin MCP servers exposing workflow prompts/resources/tools.

## Next

- Port Dev Buddy MCP step handlers from skeletons to LLM-driven execution.
- Add stronger Codex onboarding helpers for MCP server registration.
- Pin standards to release tags for v1.0 stability.
- Improve deterministic mcp-doc generate/sync runners.
- Add automation to keep `AGENTS.md` and `CLAUDE.md` synchronized.

## Release Guidance

Do not push wiki commits until the repo release branch is merged and the GitHub release exists.
