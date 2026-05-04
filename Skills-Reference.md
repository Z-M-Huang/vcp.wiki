# Skills Reference

VCP has 10 skills. Claude Code invokes them with `/`; Codex CLI invokes them with `$`.

| Skill | Purpose |
|-------|---------|
| `vcp-init` | Create/update `~/.vcp/config.json` and `.vcp/config.json` |
| `vcp-config` | View and modify global/project config |
| `vcp-context` | Inject applicable standards context |
| `vcp-audit` | Audit code against applicable standards |
| `vcp-pre-commit-review` | Review changed files and produce PASS/BLOCK |
| `vcp-dependency-check` | Check lockfiles, version ranges, package existence, suspicious dependencies |
| `vcp-review-tests` | Review tests for mock abuse, tautologies, and missing edge cases |
| `vcp-coverage-gaps` | Map source files to tests and identify untested functions |
| `vcp-test-plan` | Generate focused test plans |
| `vcp-root-cause-check` | Check whether a fix addresses root cause |

## Host-Aware Workflows

Each skill is a launcher. The authoritative workflow text is exposed by the VCP MCP server as:

- prompts such as `vcp_audit`
- resources such as `vcp://prompts/vcp-audit`
- fallback tool `get_prompt({ command, host, arguments, project_path })`

Codex users should prefer paired MCP tools when prompts/resources are not surfaced automatically.

## Common Commands

```text
/vcp-init
/vcp-config show
/vcp-context
/vcp-audit src/
/vcp-audit quick
/vcp-audit compliance gdpr
/vcp-pre-commit-review
/vcp-dependency-check
/vcp-review-tests tests/
/vcp-coverage-gaps src/
/vcp-test-plan src/auth.ts
/vcp-root-cause-check "fix for payment timeout"
```

Codex equivalents replace `/` with `$`.

## Config Tools

The VCP MCP server provides deterministic helpers:

| Tool | Purpose |
|------|---------|
| `detect_installation` | Identify active plugin root |
| `validate_plugin_root` | Validate legacy `pluginRoot` |
| `resolve_config` | Resolve standards URL, applicable standards, ignores, severity, excludes |
| `list_prompts` | List VCP workflow prompts |
| `get_prompt` | Fetch host-aware workflow instructions |

## Output Expectations

- `vcp-audit` and `vcp-pre-commit-review` should include findings with severity, standard/rule references, file paths, and remediation.
- `vcp-pre-commit-review` should end with a clear PASS/BLOCK verdict.
- `vcp-dependency-check` should distinguish lockfile hygiene, version range risks, hallucinated packages, and suspicious package names.
- `vcp-review-tests` should prioritize behavioral assertions over mock-call assertions.
