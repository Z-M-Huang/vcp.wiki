# System Prompts Reference

System prompts are reusable agent definitions that power Dev Buddy executors. They define the AI agent's role, capabilities, tools, and output format.

## Built-in System Prompts

Located in `plugins/dev-buddy/system-prompts/built-in/`. These are read-only — users cannot edit them.

| Name | Description | Tools | Used by Stage |
|------|-------------|-------|---------------|
| `requirements-gatherer` | Business Analyst + PM hybrid for requirements elicitation | Read, Write, Glob, Grep, AskUserQuestion, WebSearch | requirements |
| `planner` | Senior architect for implementation planning with TDD test generation | Read, Write, Edit, Glob, Grep, LSP | planning |
| `plan-reviewer` | Architecture + security + QA validation | Read, Write, Glob, Grep, LSP | plan-review |
| `code-reviewer` | Security + performance + quality review | Read, Write, Glob, Grep, Bash, LSP | code-review |
| `implementer` | Fullstack developer with TDD discipline | Read, Write, Edit, Glob, Grep, Bash, LSP | implementation |
| `root-cause-analyst` | Autonomous bug diagnosis (no fixing) | Read, Write, Glob, Grep, Bash, LSP | rca |

## Custom System Prompts

Users create custom prompts in `~/.vcp/system-prompts/`. Use `/dev-buddy-create-prompt` for guided creation.

### Frontmatter Format

```markdown
---
name: my-custom-reviewer
description: Custom reviewer focused on performance optimization
tools: Read, Glob, Grep, LSP
model: inherit
---

You are a performance review specialist...
```

**Fields:**
- `name` (required) — unique identifier, lowercase with hyphens
- `description` (required) — when to use this prompt
- `tools` (required) — comma-separated list of allowed tools
- `model` — set to `inherit` (uses the executor's model setting)

### Name Collision

Custom prompt names must not match built-in names. The system will reject collisions.

### Discovery

```bash
bun system-prompts.ts list    # List all prompts (built-in + custom)
bun system-prompts.ts discover # Full details
```

## How System Prompts Connect to Executors

```
System Prompt (planner.md) + Preset (anthropic-subscription) + Model (opus) = Executor (opus-planner)
```

Executors are defined in `~/.vcp/dev-buddy.json`:

```json
{
  "executors": {
    "opus-planner": {
      "system_prompt": "planner",
      "preset": "anthropic-subscription",
      "model": "opus"
    }
  }
}
```

Executors are then assigned to stages, which are invoked by stage skills.

## Key Design Principles

1. **System prompts define WHAT the agent does** — role, process, output format
2. **Executors define WHO does it** — which AI provider and model
3. **Stages define WHEN** — which executors run for each pipeline phase
4. **Skills define HOW** — orchestration, TDD loop, anti-drift enforcement

System prompts are dispatched via `general-purpose` subagent with the prompt content embedded — they are NOT registered as Claude Code agents. This prevents auto-invocation outside the executor system.
