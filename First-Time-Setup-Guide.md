# First-Time Setup Guide

Use this checklist for a new machine.

## 1. Install Bun

```bash
curl -fsSL https://bun.sh/install | bash
bun --version
```

## 2. Choose a Host

### Claude Code

```text
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@vcp
/plugin install vcp@dev-buddy
/plugin install vcp@mcp-doc
```

### Codex CLI

```bash
git clone https://github.com/Z-M-Huang/vcp ~/.codex/plugins/vcp
cd ~/.codex/plugins/vcp
bun install
codex
```

Inside Codex, use `$skills` and `/mcp` to confirm discovery.

## 3. Initialize Your Project

Run from the project root:

```text
/vcp-init    # Claude
$vcp-init    # Codex
```

This creates `~/.vcp/config.json` and `.vcp/config.json`, detects scopes, and records the plugin path.

## 4. Run Baseline Checks

```text
/vcp-context
/vcp-dependency-check
/vcp-audit quick
```

Codex uses the same names with `$`.

## 5. Configure Dev Buddy

```text
/dev-buddy-config
```

The portal manages `~/.vcp/dev-buddy.json` v5 and `~/.vcp/ai-presets.json` v2. The default Ralph pipeline is:

```text
discovery -> ralph-requirements -> decomposition -> ralph-build -> ralph-code-review -> ralph-uat
```

`plan-lint` and optional `unit-review` are stage definitions outside the linear pipeline.

## 6. Add Git Ignores

Recommended project ignores:

```gitignore
.vcp/*.log
.vcp/plan/.state/
.vcp/plan/.archive/
.vcp/ralph/
```

Keep `.vcp/config.json` committed when your team wants shared VCP scope/severity/ignore settings.

## Next

- [[Getting Started]]
- [[Configuration]]
- [[Dev Buddy Quick Start|Dev-Buddy-Quick-Start]]
- [[Known Limitations]]
