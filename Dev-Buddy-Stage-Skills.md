# Stage Skills Guide

Dev Buddy uses modular **stage skills** instead of monolithic pipelines. Each stage runs independently, reads input artifacts from disk, and writes output artifacts.

## Available Stage Skills

| Skill | Command | Input | Output |
|-------|---------|-------|--------|
| **Requirements** | `/dev-buddy-requirements` | User's request | `user-story/manifest.json` |
| **RCA** | `/dev-buddy-rca` | Bug description | `rca-diagnosis.json` |
| **Plan** | `/dev-buddy-plan` | `user-story/` | `plan/manifest.json` + `test-plan.json` |
| **Review** | `/dev-buddy-review --plan` | `user-story/` + `plan/` | `plan-review-*.json` |
| **Implement** | `/dev-buddy-implement` | `user-story/` + `plan/` | `impl-result.json` |
| **Review** | `/dev-buddy-review --code` | `user-story/` + `plan/` + `impl-result.json` | `code-review-*.json` |

## Typical Workflows

### Feature Development

```
/dev-buddy-requirements Add user authentication with JWT
  ↓ writes user-story/manifest.json
/dev-buddy-plan
  ↓ writes plan/manifest.json + test-plan.json
/dev-buddy-review --plan
  ↓ writes plan-review-*.json (optional)
/dev-buddy-implement
  ↓ TDD loop: implement step → run tests → pass/fail → fix/escalate
  ↓ writes impl-result.json
/dev-buddy-review --code
  ↓ writes code-review-*.json
```

### Bug Fix

```
/dev-buddy-rca Login fails with 500 when email has plus sign
  ↓ writes rca-diagnosis.json
/dev-buddy-requirements
  ↓ reads rca-diagnosis.json as context, writes user-story/
/dev-buddy-plan
  ↓ writes minimal fix plan
/dev-buddy-implement
  ↓ TDD loop
/dev-buddy-review --code
```

## How Stage Skills Work

### 1. Load Config

Each skill reads `~/.vcp/dev-buddy.json` (v3 format) to determine which executors to use:

```json
{
  "stages": {
    "planning": {
      "executors": [
        { "name": "opus-planner" }
      ]
    }
  }
}
```

### 2. Resolve Executors

Each executor is a combination of role prompt + AI preset + model. The stage type is auto-resolved from the stage definition:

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

### 3. Dispatch

The skill resolves the role prompt content, embeds it in the task prompt, and dispatches via `general-purpose` subagent. When using `--stage-type`, the stage definition is auto-resolved:

- **Subscription:** `Task(subagent_type: "general-purpose", model, prompt)`
- **API:** Background process via `api-task-runner.ts`
- **CLI:** Background process via `one-shot-runner.ts`

### 4. Parallel Execution

Multiple executors in a stage can run in parallel:

```json
{
  "stages": {
    "code-review": {
      "executors": [
        { "name": "sonnet-reviewer", "parallel": true },
        { "name": "codex-reviewer", "parallel": true },
        { "name": "minimax-reviewer" }
      ]
    }
  }
}
```

Adjacent `parallel: true` executors run simultaneously. Sequential executors run one at a time after the parallel group completes.

## Synthesizer Pattern

When a stage has multiple executors, the **last executor** acts as the **synthesizer**:

1. Parallel executors dispatch simultaneously
2. Sequential executors dispatch one at a time
3. The last executor (synthesizer) runs last — it performs its own analysis AND reads all prior outputs

**Validation rules:**
- Last executor must be **non-parallel** when `executors.length > 1`
- Implementation stage is restricted to **max 1 executor**
- Stages in active pipelines must have at least 1 executor

**Behavior by stage type:**

| Stage | Synthesizer Role |
|-------|-----------------|
| Requirements | Full synthesis: own analysis + merges prior analyses into `user-story/` |
| Planning | Full synthesis: own plan + merges prior variant plans into `plan/` |
| Plan-Review | Own review + deduplication. **Deterministic aggregation preserved** (any `must_fix` = `needs_changes`) |
| Code-Review | Same as plan-review |
| RCA | Own analysis + consolidation. **User arbitration preserved** on disagreement |

The synthesizer is highlighted with a "Synthesizer" badge in the web portal's Stages tab.

## Anti-Drift Mechanisms

### TDD Loop (Implementation)

The `/dev-buddy-implement` skill runs a TDD loop:

1. For each plan step:
   - Dispatch implementer (single-step mode)
   - Run relevant tests from `plan/test-plan.json`
   - If tests pass → next step
   - If tests fail → re-dispatch with failure context
   - After 5 failures → escalate to user

2. After all steps: run full test suite

### Evidence-Bound Reviews

Review findings must include:
- `contract_reference` — which AC, plan step, or security rule
- `evidence` — specific file:line reference
- `fix_type` — `must_fix` or `advisory`

`needs_changes` requires at least one `must_fix` finding with evidence.

### Requirements Provenance

Each acceptance criterion tracks its `source`:
- `original_request` — from user's original ask
- `user_answer` — from Q&A during requirements gathering
- `specialist_suggestion` — requires explicit approval

## Output File Naming

| Stage Type | Naming Pattern |
|------------|---------------|
| Singleton (requirements, planning, implementation) | Fixed path (e.g., `plan/manifest.json`) |
| Review (plan-review, code-review) | `{stage}-{system_prompt}-{provider}-{model}-{index}.json` |
| RCA | `rca-{system_prompt}-{provider}-{model}-{index}-v{version}.json` |

All artifacts are stored in `${CLAUDE_PROJECT_DIR}/.vcp/task/` (project-local).

## Creating Custom Role Prompts

Use `/dev-buddy-create-prompt` to create custom role prompts. Role prompts define the agent's persona and expertise only — stage rules (output format, process, completion requirements) are provided automatically by stage definitions at dispatch time.

1. Choose a prompt type (reviewer, planner, analyst, custom)
2. Define name and description
3. Write the role prompt content (persona + core competencies)
4. File saved to `~/.vcp/system-prompts/{name}.md`

Then assign your custom role prompt to an executor in a stage via `/dev-buddy-config`.
