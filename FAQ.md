# FAQ

## General

### What is VCP?

VCP (Vibe Coding Protocol) is a set of principled standards and a Claude Code plugin that enforces security, architecture, and quality rules on AI-generated code. It addresses the documented problems with AI code quality — including a 2.74x higher vulnerability rate and 8x code duplication increase.

### Who is VCP for?

Anyone using AI coding assistants (currently Claude Code) who wants their AI-generated code to be secure, well-architected, and maintainable. VCP is especially valuable for:
- Teams adopting AI coding tools at scale
- Projects handling sensitive data (PII, payment info, healthcare records)
- Codebases where architectural integrity matters

### Does VCP replace code review?

No. VCP catches common patterns and enforces standards, but it does not replace human judgment. Think of it as an additional layer of automated review that handles the repetitive checks.

---

## Setup

### How do I install VCP?

See [[Getting Started]] for the full guide. The short version:

```
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@vcp
/vcp-init
```

### Can I use VCP in Docker?

Yes. VCP provides a ready-to-use Docker image ([`zhironghuang/vcp:latest`](https://hub.docker.com/r/zhironghuang/vcp)) with Claude Code, Codex CLI, Gemini CLI, Bun, and all dependencies pre-installed. See [[Getting Started]] § Docker Setup for quick start instructions, or [`docker/README.md`](https://github.com/Z-M-Huang/vcp/blob/main/docker/README.md) for full documentation.

### Do I need Bun?

Yes. VCP hooks are TypeScript files executed directly by [Bun](https://bun.sh/). Without Bun, the security gate, context injection, and stop reminder hooks won't work. Skills (which are AI-driven) still function without Bun. If you use the Docker image, Bun is pre-installed.

### What if `/vcp-init` can't find the plugin path?

`/vcp-init` searches for the VCP marker file under `~/.claude/`. If it can't find it, it warns you and omits the `pluginRoot` field. Without `pluginRoot`, scanning skills won't work — they'll ask you to run `/vcp-init` again after the plugin is properly installed.

### Can I use VCP without `.vcp/config.json`?

Partially:
- **Security gate** works without config (blocks all patterns, no CWE ignores)
- **Context injection** falls back to core rules only
- **Scanning skills** will tell you to run `/vcp-init` and stop

For full functionality, run `/vcp-init` to create the config.

---

## Configuration

### What scopes should I enable?

Enable scopes that match your project's technology:

| Your project has... | Enable |
|---------------------|--------|
| React, Vue, Svelte, or other frontend frameworks | `web-frontend` |
| Express, Django, FastAPI, or other server frameworks | `web-backend` |
| Direct database interactions (SQL, ORM, migrations) | `database` |
| React Native, Flutter, Swift, or Kotlin mobile apps | `mobile` |
| Electron or Tauri desktop apps | `desktop` |
| CLI tools (commander, yargs, argparse, click, cobra) | `cli` |
| Dockerfiles, CI/CD workflows, Terraform, Kubernetes | `devops` |

Core standards are always active regardless of scope settings.

### When should I add compliance frameworks?

Only when your project must comply with specific regulations:
- **GDPR** — You handle EU personal data
- **PCI DSS** — You process payment card data
- **HIPAA** — You handle protected health information

Don't add compliance frameworks "just in case" — they add significant rule coverage that may not be relevant.

### How do I suppress a rule that doesn't apply?

Add it to the `ignore` array in `.vcp/config.json`:

```json
"ignore": [
  "core-architecture/rule-5",
  "CWE-798"
]
```

Three formats are supported:
- Standard ID: `"core-architecture"` — suppresses entire standard
- Rule reference: `"core-security/rule-3"` — suppresses one rule
- CWE pattern: `"CWE-798"` — suppresses security gate pattern

See [[Configuration]] for details.

### What severity threshold should I use?

The default `"medium"` is recommended for most projects. It reports critical, high, and medium findings.

- Use `"high"` if you want fewer, more impactful findings
- Use `"critical"` if you only want the most severe issues
- Use `"low"` if you want maximum coverage

---

## Skills

### What's the difference between `/vcp-audit` and `/vcp-pre-commit-review`?

- `/vcp-audit` scans a specific path (or the whole project) against **all applicable standards** — use for comprehensive code audits
- `/vcp-pre-commit-review` scans **only changed files** against all applicable standards and produces a PASS/BLOCK verdict

Use `/vcp-audit` for broad analysis. Use `/vcp-pre-commit-review` as your final pre-commit gate. Use `/vcp-audit quick` for a fast release readiness check.

### When should I use `/vcp-context`?

Run it when:
- You're in a long session and notice the AI writing code that ignores VCP rules
- After context compaction (when Claude summarizes earlier conversation)
- When switching to a different coding task within the same session

The `SessionStart` hook injects context automatically, but it may be affected by upstream bugs. `/vcp-context` is the reliable manual fallback.

### Why do skills require `pluginRoot`?

Skills execute as AI instructions (SKILL.md), not as code. They can't import TypeScript modules directly. The `pluginRoot` field tells skills where to find the shared TypeScript modules (`resolve-config.ts`, `generate-context.ts`) that they call via Bash.

---

## Security Gate

### The security gate blocked my code. What do I do?

The blocking message tells you:
1. Which CWE was triggered
2. What the pattern detected
3. What to do instead

Common fixes:
- **CWE-798 (hardcoded secret):** Move the secret to an environment variable
- **CWE-89 (SQL injection):** Use parameterized queries instead of string concatenation
- **CWE-95 (code injection):** Don't pass variables to eval — find an alternative approach
- **CWE-79 (XSS):** Use `.textContent` instead of `.innerHTML`, or sanitize first

### Can I disable the security gate for a specific CWE?

Yes, add the CWE to your `.vcp/config.json` ignore list:

```json
"ignore": ["CWE-798"]
```

This disables **all** patterns under that CWE. You cannot disable individual patterns within a CWE.

### The security gate is blocking legitimate code. Is it a false positive?

The security gate uses regex pattern matching, which can produce false positives. If the code is genuinely safe:
1. Add the specific CWE to your ignore list
2. Consider filing an issue to improve the pattern

The scanning skills (`/vcp-audit`) provide deeper, AI-driven analysis that better understands context and can distinguish safe patterns from dangerous ones.

---

## Standards

### How are standards loaded?

Standards are fetched at runtime from the VCP GitHub repository via HTTP. The manifest (`manifest.json`) provides the index, and individual standard files are fetched on demand. This means skills always use the latest published standards.

### Can I use custom standards?

Not currently. VCP standards are published in the repository and fetched at runtime. Custom standards support may be added in a future version.

### Why are standards on a mutable branch?

During the pre-1.0 development phase, standards are fetched from the `main` branch so they can be updated quickly. At v1.0, standards will be pinned to tagged releases for stability.

---

## Dev Buddy

### What is Dev Buddy?

Dev Buddy is a Claude Code plugin for multi-AI pipeline orchestration. It coordinates multiple AI agents through structured pipelines for feature development and bug fixing, with task-based enforcement that prevents phase skipping.

### How does Dev Buddy relate to VCP?

They are independent plugins in the same marketplace. VCP enforces code standards (scanning, security gate). Dev Buddy orchestrates development workflows (requirements, planning, reviews, implementation). You can use either or both.

### What AI providers does Dev Buddy support?

Three types:
- **Subscription** — Your existing Claude Code subscription (default, no API key needed)
- **API** — Any Claude API-compatible endpoint (requires API key)
- **CLI** — External CLI tools like Codex CLI (requires the tool to be installed)

See [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets]] for details.

### Can I use Dev Buddy without a paid API key?

Yes. The default configuration uses only `anthropic-subscription` (your Claude Code subscription). No additional API keys are required. API and CLI presets are optional for adding third-party reviewers.

### How do I add Codex as a reviewer?

1. Install the CLI tool from your provider (e.g., `npm install -g @openai/codex` for OpenAI Codex — check your provider's documentation for the correct package and installation method).
2. Add a CLI preset via the web portal or CLI:
   ```
   /dev-buddy-manage-presets
   ```
   Add a preset with type `cli`, the command name, and an args template with `{model}`, `{prompt}`, `{output_file}`, and `{schema_path}` placeholders.
3. Update your pipeline config to reference the preset in plan-review or code-review stages.

### What are the `.vcp/task/` files?

Dev Buddy creates a `.vcp/task/` directory in your project root during pipeline execution. It contains:
- `pipeline-tasks.json` — Pipeline state and configuration snapshot
- `user-story/` — Requirements and acceptance criteria (multi-file directory)
- `plan/` — Implementation plan (multi-file directory)
- `rca-{provider}-{model}-{N}-v{V}.json` — Root cause analysis outputs (bug-fix only)
- `plan-review-{provider}-{model}-{N}-v{V}.json` — Plan review results
- `impl-result.json` — Implementation results
- `code-review-{provider}-{model}-{N}-v{V}.json` — Code review results
- `analysis-*.json` — Specialist analysis files (feature only)

These files are cleaned up when the pipeline resets. Consider adding `.vcp/task/` to your `.gitignore`.

### How do I reset a stuck pipeline?

If a pipeline gets stuck:
1. Check task state with `TaskList()` (requires an active pipeline team)
2. Check artifact files in `.vcp/task/`
3. Reset the pipeline:
   ```bash
   bun "${CLAUDE_PLUGIN_ROOT}/scripts/orchestrator.ts" reset
   ```
   Then start a new pipeline run.

### Can I customize the pipeline stages?

Yes. Edit `~/.vcp/dev-buddy.json` or use the web portal (`/dev-buddy-config`) to:
- Add or remove review stages
- Change which AI model each stage uses
- Swap providers (e.g., use Codex for final gates)
- Adjust `max_iterations` for the fix/re-review cycle limit

See [[Dev Buddy Configuration|Dev-Buddy-Configuration]] for the full schema.
