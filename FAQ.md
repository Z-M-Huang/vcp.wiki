# FAQ

## General

### What is VCP?

VCP is a set of AI-optimized engineering standards plus plugins that inject context, scan code, and block dangerous edits in AI coding sessions.

### Which hosts are supported?

VCP v0.6.0 supports Claude Code and OpenAI Codex CLI. Claude uses slash commands. Codex uses dollar-prefixed skill commands and MCP tools.

### Do I need all three plugins?

No. Install VCP for standards enforcement. Add Dev Buddy for multi-AI Ralph workflows. Add MCP Doc when you want project documentation indexed as MCP resources.

## Setup

### How do I install on Claude Code?

```text
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@vcp
/vcp-init
```

### How do I install on Codex?

```bash
git clone https://github.com/Z-M-Huang/vcp ~/.codex/plugins/vcp
cd ~/.codex/plugins/vcp
bun install
codex
```

Then run `$vcp-init` inside Codex.

### Why do I need Bun?

Bun runs TypeScript hooks, workflow scripts, and MCP server binaries.

### What if MCP servers do not load in Codex?

Check `/mcp`. If the servers are missing, add absolute `mcp_servers` entries to `~/.codex/config.toml` as shown in [`docs/codex-install.md`](https://github.com/Z-M-Huang/vcp/blob/main/docs/codex-install.md), then restart Codex.

## VCP

### What are the 10 VCP skills?

`vcp-init`, `vcp-config`, `vcp-context`, `vcp-audit`, `vcp-pre-commit-review`, `vcp-dependency-check`, `vcp-review-tests`, `vcp-coverage-gaps`, `vcp-test-plan`, and `vcp-root-cause-check`.

### Can I suppress a security gate finding?

Yes. Add the CWE to the merged ignore list:

```json
{ "ignore": ["CWE-798"] }
```

Use this sparingly. Suppressing a CWE disables all security-gate patterns under that CWE.

### Can I use custom standards?

Yes. Set `standards_url` in `~/.vcp/config.json` or `.vcp/config.json` to your own manifest URL. URLs are validated before fetch.

## Dev Buddy

### What changed in v0.6.0?

Dev Buddy now has 11 skills, 8 stage definitions, 7 role prompts, v5 config, no hooks, persisted per-unit JSON state, and a cross-host MCP skeleton.

### What is the production Ralph path?

In v0.6.0, use the legacy Claude stage-skill path for production Ralph feature work. The MCP path persists and advances skeleton state but the step handlers do not yet perform LLM work.

### Where does Dev Buddy store state?

Legacy stage-skill state:

```text
.vcp/plan/
├── ralph-{slug}.md
├── ralph/{slug}/unit-N.md
└── .state/ralph-{slug}/units/unit-N.json
```

MCP skeleton state:

```text
.vcp/ralph/<run-id>/state.json
```

### How do I reset a stale legacy Ralph run?

Archive or remove the relevant `.vcp/plan/ralph-{slug}.md`, `.vcp/plan/ralph/{slug}/`, and `.vcp/plan/.state/ralph-{slug}/` directories. Keep unrelated current runs intact.

### Can I add Codex as a reviewer?

Yes. Add a CLI or API preset in `/dev-buddy-config`, then attach it to review stages. API presets support structural tool restrictions; CLI presets rely on prompt-level guidance.

## MCP Doc

### Does MCP Doc replace git-doc-mcp?

No. MCP Doc creates and maintains `.mcp/manifest.yml` plus generated tools. The target project is still served by git-doc-mcp.
