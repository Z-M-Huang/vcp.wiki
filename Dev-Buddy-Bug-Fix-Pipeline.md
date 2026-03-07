# Bug Fix Pipeline

## Overview

The bug-fix pipeline (`/dev-buddy-bug-fix`) diagnoses and fixes bugs through a structured sequence of root cause analysis, consolidation, validation, implementation, and code reviews.

```
RCA Stages (sequential, configurable count)
    |
    v
Orchestrator Consolidation (inline, not a task)
    |
    v
Plan Review (optional validation)
    |
    v
Implementation (minimal fix)
    |
    v
Code Reviews (sequential, configurable count)
    |
    v
Complete
```

## Key Differences from Feature Pipeline

| Aspect | Feature Pipeline | Bug-Fix Pipeline |
|--------|-----------------|-----------------|
| **Early phases** | Requirements gathering + planning | RCA stages + inline consolidation |
| **Agents** | requirements-gatherer, planner | root-cause-analyst (no requirements/planner agents) |
| **Consolidation** | N/A | Inline orchestrator action (not a task) |
| **Fix scope** | Full feature implementation | Smallest possible change |
| **Execution** | All stages sequential | All stages sequential |
| **Acceptance criteria** | From user story | Fixed: bug resolved, regression test, no broken tests, root cause addressed |

## Phase-by-Phase Walkthrough

### Phase 1: Root Cause Analysis (Sequential)

Multiple RCA agents run **sequentially** (not in parallel), each independently diagnosing the bug. The default pipeline uses 2 RCA stages (Sonnet → Opus), but this is configurable.

Each root-cause-analyst:
- Is **autonomous** — no user interaction, no `AskUserQuestion`
- Is **read-only** — cannot edit source files (no Edit tool), only writes diagnostic output
- Follows a 5-phase process: Understand → Reproduce → Localize → Root Cause → Document
- Writes structured output to `rca-{provider}-{model}-{N}-v{V}.json` with:
  - `root_cause.summary` — one-sentence diagnosis
  - `root_cause.root_file` — file where bug originates
  - `root_cause.confidence` — high / medium / low
  - `root_cause.category` — bug classification (logic_error, race_condition, missing_validation, etc.)
  - `impact_analysis` — affected files, blast radius, regression risk
  - `fix_constraints` — what must/must not change
  - `recommended_approach` — suggested fix direction

### Phase 2: Orchestrator Consolidation (Inline)

After the last RCA stage completes, the orchestrator consolidates findings **inline** (this is NOT a task and NOT delegated to an agent).

**If all RCAs agree** (same root file, same general diagnosis):
- Uses the shared diagnosis with high confidence
- Takes the most detailed explanation
- Merges affected files, fix constraints, and impact analysis

**If RCAs disagree** (different root files or categories):
- Presents both diagnoses to the user via `AskUserQuestion`
- User selects which diagnosis is correct, or chooses "all may be contributing factors"

The orchestrator then writes two multi-file directories:

- **`user-story/`** — Bug-fix user story with 4 fixed acceptance criteria:
  1. Bug is resolved — expected behavior is restored
  2. Regression test covers the exact bug scenario
  3. No existing tests are broken by the fix
  4. Root cause is addressed, not just symptoms patched

- **`plan/`** — Minimal fix plan emphasizing the smallest possible change

### Phase 3: Plan Review (Optional Validation)

If plan-review stages are configured, reviewers validate the RCA diagnosis and fix plan. For CLI-based reviewers (e.g., Codex), a rejection asks the user to provide more context or re-examine the bug.

### Phase 4: Implementation

An implementer agent applies the **smallest possible fix** addressing the root cause. No refactoring, no cleanup beyond the fix itself. Writes output to `impl-result.json`.

#### Phased Reviews (Optional)

When `phased_reviews` is configured on the implementation stage, the orchestrator switches to **per-step execution** — each plan step is implemented individually, with reviews triggered after every `review_interval` steps (default 1). This applies the same incremental verification as the feature pipeline, with bug-fix-specific wording (minimal fix targeting root cause).

See [[Phased Reviews|Dev-Buddy-Phased-Reviews]] for configuration details.

### Phase 5: Code Reviews (Sequential)

Code reviewers verify the fix against the 4 acceptance criteria. Same review process as the feature pipeline — sequential by default (parallel groups where configured), with dynamic fix tasks on `needs_changes`.

### Phase 6: Completion

Same as feature pipeline — report results and clean up the pipeline team.

## RCA Consolidation Trigger

The consolidation trigger fires after the **last consecutive RCA stage** completes. The detection logic:

```
After completing a task:
  1. Check if the completed task is type 'rca'
  2. Check if the next task in the pipeline is NOT type 'rca' (or there is no next task)
  3. If both true → run consolidation immediately
```

This correctly handles any number of consecutive RCA stages (not just 2).

## Terminal States

| State | Meaning | Action |
|-------|---------|--------|
| `complete` | All reviews approved | Report success |
| `max_iterations_reached` | Exceeded max re-review cycles | Escalate to user |
| `code_rejected` | CLI reviewer rejected code | User decision needed |
| `implementation_failed` | Implementation blocked | User decision needed |

## Output Artifacts

| File | Created By | Contents |
|------|-----------|----------|
| `pipeline-tasks.json` | Orchestrator | Team name, resolved config, stage mapping |
| `rca-{provider}-{model}-{N}-v{V}.json` | Root-cause-analyst | Root cause, confidence, impact analysis, fix constraints |
| `user-story/` | Orchestrator (consolidation) | Bug-fix user story with 4 fixed ACs (multi-file directory) |
| `plan/` | Orchestrator (consolidation) | Minimal fix plan (multi-file directory) |
| `plan-review-{provider}-{model}-{N}-v{V}.json` | Plan reviewers | Status, validation of RCA + plan |
| `impl-result.json` | Implementer | Status, changed files, test results |
| `impl-steps/impl-step-{N}-v{V}.json` | Implementer (phased) | Per-step implementation result |
| `phased-reviews/phased-review-{provider}-{model}-step-{N}-v{V}.json` | Phased reviewer | Per-batch review verdict |
| `code-review-{provider}-{model}-{N}-v{V}.json` | Code reviewers | Status, checklist, AC verification |
