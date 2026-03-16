# System Prompts Reference

Dev Buddy separates **stage definitions** (what happens at each pipeline phase) from **role prompts** (reusable agent role definitions that power executors). Stage definitions are the 6 fixed types (requirements, planning, plan-review, implementation, code-review, rca). Role prompts define the AI agent's role, capabilities, tools, and output format — they are assigned to executors alongside a preset and model.

## Built-in Role Prompts

Located in `plugins/dev-buddy/system-prompts/built-in/`. These are read-only — users cannot edit them.

| Name | Description | Tools | Used by Stage |
|------|-------------|-------|---------------|
| `requirements-gatherer` | Business Analyst + PM hybrid for requirements elicitation | Read, Write, Glob, Grep, AskUserQuestion, WebSearch | requirements |
| `planner` | Senior architect for implementation planning with TDD test generation | Read, Write, Edit, Glob, Grep, LSP | planning |
| `plan-reviewer` | Architecture + security + QA validation | Read, Write, Glob, Grep, LSP | plan-review |
| `code-reviewer` | Security + performance + quality review | Read, Write, Glob, Grep, Bash, LSP | code-review |
| `implementer` | Fullstack developer with TDD discipline | Read, Write, Edit, Glob, Grep, Bash, LSP | implementation |
| `root-cause-analyst` | Autonomous bug diagnosis (no fixing) | Read, Write, Glob, Grep, Bash, LSP | rca |

## Custom Role Prompts

Users create custom role prompts in `~/.vcp/system-prompts/`. Use `/dev-buddy-create-prompt` for guided creation.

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

## How Role Prompts Connect to Executors

```
Role Prompt (planner.md) + Preset (anthropic-subscription) + Model (opus) = Executor (opus-planner)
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

1. **Stage definitions define WHAT happens** — the 6 fixed pipeline phases (requirements, planning, plan-review, implementation, code-review, rca)
2. **Role prompts define the agent's persona** — role, process, output format
3. **Executors combine role prompt + preset + model** — defining WHO does it
4. **Stages assign executors to stage definitions** — defining WHEN they run
5. **Skills define HOW** — orchestration, TDD loop, anti-drift enforcement

Role prompts are dispatched via `general-purpose` subagent with the prompt content embedded — they are NOT registered as Claude Code agents. This prevents auto-invocation outside the executor system.
