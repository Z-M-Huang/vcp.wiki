# Configuration Recipes

## Solo Developer

VCP project config:

```json
{
  "version": "1.0",
  "scopes": { "web-frontend": true, "web-backend": true, "database": false },
  "compliance": [],
  "frameworks": ["react"],
  "exclude": ["node_modules/**", "dist/**"],
  "severity": "medium",
  "ignore": []
}
```

Dev Buddy config: keep defaults and run `/dev-buddy-config` only to add API/CLI presets when needed.

## Team Baseline

Use global defaults for shared severity and ignore entries:

```json
{
  "standards_url": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/standards/manifest.json",
  "debug": false,
  "defaults": {
    "severity": "medium",
    "ignore": []
  }
}
```

Commit `.vcp/config.json` for project scopes and excludes. Do not commit `~/.vcp/ai-presets.json`.

## Compliance Project

```json
{
  "version": "1.0",
  "scopes": { "web-backend": true, "database": true, "devops": true },
  "compliance": ["gdpr", "pci-dss"],
  "frameworks": ["node", "postgresql"],
  "exclude": ["node_modules/**", "dist/**", "coverage/**"],
  "severity": "low",
  "ignore": []
}
```

Use `/vcp-audit compliance gdpr` and `/vcp-audit compliance pci-dss` before release.

## Dev Buddy Multi-Model Review

Add API reviewers to discovery and code review while keeping build singleton:

```json
{
  "stages": {
    "ralph-code-review": {
      "executors": [
        { "system_prompt": "ralph-code-reviewer", "preset": "openai-api", "model": "gpt-5.4", "parallel": true },
        { "system_prompt": "ralph-code-reviewer", "preset": "anthropic-api", "model": "claude-sonnet-4.5", "parallel": true },
        { "system_prompt": "ralph-code-reviewer", "preset": "anthropic-subscription", "model": "sonnet" }
      ]
    },
    "unit-review": {
      "executors": [
        { "system_prompt": "unit-reviewer", "preset": "openai-api", "model": "gpt-5.4" }
      ]
    }
  }
}
```

The last executor in a multi-executor stage is the synthesizer and should not set `parallel: true`.

## Debugging Hooks

```text
/vcp-config global set debug true
```

Logs appear in `.vcp/vcp.log`. Add `.vcp/*.log` to `.gitignore`.
