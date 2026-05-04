# System Prompts Reference

Dev Buddy separates **stage definitions** (what happens at each pipeline phase) from **role prompts** (reusable agent role definitions that power executors). v0.6.0 has 8 stage definition files: the 6 Ralph pipeline stages, `plan-lint`, and optional `unit-review`. It has 7 built-in role prompts. Role prompts define the AI agent's role, capabilities, and output format — they are assigned to executors alongside a preset and model.

## Built-in Role Prompts

Located in `plugins/dev-buddy/system-prompts/built-in/`. These are read-only — users cannot edit them.

| Name | Description | Used by Stage |
|------|-------------|---------------|
| `discoverer` | Codebase and application explorer — code archaeology + runtime analysis | discovery |
| `ralph-requirements-analyst` | Requirements and UAT analyst — AC design + executable test scenario authoring | ralph-requirements |
| `decomposer` | Task decomposition specialist — breaks features into small independently testable units | decomposition |
| `unit-builder` | Focused unit implementer — reads plan file, implements exactly what it specifies | ralph-build |
| `ralph-code-reviewer` | Semantic drift detector — AC tracing + intent verification + integration analysis | ralph-code-review |
| `uat-evaluator` | Pessimistic UAT executor — runs real tests, reports detailed pass/fail results | ralph-uat |
| `unit-reviewer` | Per-unit AC verifier — traces ACs, verifies contracts, detects tautological tests | unit-review (optional) |

## Stage Definitions

Located in `plugins/dev-buddy/stages/`. Each stage definition has YAML frontmatter specifying the stage type, description, and allowed tools.

| Stage Type | File | Tools | Disallowed Tools |
|------------|------|-------|-----------------|
| `discovery` | `discovery.md` | Read, Glob, Grep | — |
| `ralph-requirements` | `ralph-requirements.md` | Read, Glob, Grep | — |
| `decomposition` | `decomposition.md` | Read, Glob, Grep | — |
| `plan-lint` | `plan-lint.md` | Read, Bash, Glob, Grep | Write/Edit |
| `ralph-build` | `ralph-build.md` | Read, Write, Edit, Bash, Glob, Grep | — |
| `ralph-code-review` | `ralph-code-review.md` | Read, Glob, Grep | Edit |
| `ralph-uat` | `ralph-uat.md` | Read, Bash, Glob, Grep | Edit, Write |
| `unit-review` (optional) | `unit-review.md` | Read, Glob, Grep | Edit, Write, Bash |

The `tools` and `disallowedTools` frontmatter fields are used by `api-task-runner.ts` to structurally enforce `--allowed-tools` for API executors.

## Custom Role Prompts

Users create custom role prompts in `~/.vcp/system-prompts/`.

### Frontmatter Format

```markdown
---
name: my-custom-reviewer
description: Custom reviewer focused on performance optimization
model: inherit
---

You are a performance review specialist...
```

**Fields:**
- `name` (required) — unique identifier, lowercase with hyphens
- `description` (required) — when to use this prompt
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
Role Prompt (decomposer.md) + Preset (anthropic-subscription) + Model (opus) = Executor
```

Executors are defined inline within stages in `~/.vcp/dev-buddy.json`:

```json
{
  "stages": {
    "decomposition": {
      "executors": [{
        "system_prompt": "decomposer",
        "preset": "anthropic-subscription",
        "model": "opus"
      }]
    }
  }
}
```

At dispatch time, the stage definition (from `stages/*.md`) is composed with the role prompt to form the full system prompt.

## Key Design Principles

1. **Stage definitions define WHAT happens** — the Ralph pipeline stages plus plan-lint and optional unit-review
2. **Role prompts define the agent's persona** — role, process, output format
3. **Executors combine role prompt + preset + model** — defining WHO does it
4. **Stages assign executors to stage definitions** — defining WHEN they run
5. **Skills define HOW** — orchestration, loop logic, enforcement

Role prompts are dispatched via `general-purpose` subagent with the prompt content embedded — they are NOT registered as Claude Code agents. This prevents auto-invocation outside the executor system.
