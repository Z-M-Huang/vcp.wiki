# Feature Pipeline

## Overview

The feature development pipeline (`/dev-buddy-feature-implement`) orchestrates multiple AI agents through a structured sequence of requirements, planning, reviews, implementation, and code reviews.

```
Requirements (team-based)
    |
    v
Planning
    |
    v
Plan Reviews (sequential, configurable count)
    |
    v
Implementation
    |
    v
Code Reviews (sequential, configurable count)
    |
    v
Complete
```

## Task-Based Enforcement

The pipeline uses Claude Code's `TaskCreate`/`TaskUpdate`/`TaskList` tools for **structural enforcement** via explicit task dependencies.

| Aspect | How It Works |
|--------|-------------|
| **Ordering** | Each task has `blockedBy` pointing to the previous task — a data constraint, not an instruction |
| **Visibility** | Users see real-time task progress |
| **Audit trail** | Complete task history with metadata |
| **Dynamic tasks** | Fix + re-review tasks are created when reviews return `needs_changes` |

The orchestrator calls `TaskList()` to find the next unblocked task, reads its description via `TaskGet()`, then spawns the appropriate agent.

## Orchestrator Execution Model

The requirements gathering phase enforces **strict sequential execution** to prevent the AI from parallelizing steps that must run in order.

### Execution Rules

1. **ONE tool call per step** — each numbered step produces exactly one tool call unless explicitly marked otherwise
2. **WAIT for return** — after each tool call, wait for the result before proceeding
3. **VERIFY before proceeding** — check each result; if it failed, follow the error handling for that step
4. **NEVER auto-recover** — if any operation fails, escalate to the user via `AskUserQuestion` (the user decides recovery strategy)
5. **User interruption means FULL STOP** — if the user sends a message mid-pipeline, stop and respond before continuing

### Execution Markers

| Marker | Meaning |
|--------|---------|
| `[PARALLEL OK]` | Multiple independent tool calls may be issued in a single response |
| `[INTERACTIVE LOOP]` | Sequential message relay loop — receive, ask, wait, send — no parallel calls within each iteration |
| *(no marker)* | Strictly one tool call, wait, verify, then next step |

---

## Phase-by-Phase Walkthrough

### Phase 1: Requirements Gathering (Team-Based)

Five specialist teammates are spawned into the pipeline team to explore the codebase in parallel:

| Specialist | Focus | Output File |
|-----------|-------|-------------|
| **Technical Analyst** | Existing code, patterns, constraints, dependencies | `.vcp/task/analysis-technical.json` |
| **UX/Domain Analyst** | User workflows, edge cases, industry patterns, accessibility | `.vcp/task/analysis-ux-domain.json` |
| **Security Analyst** | OWASP relevance, threat model, non-functional requirements | `.vcp/task/analysis-security.json` |
| **Performance Analyst** | Load impact, scalability, resource usage, bottlenecks | `.vcp/task/analysis-performance.json` |
| **Architecture Analyst** | Design patterns, SOLID principles, code organization | `.vcp/task/analysis-architecture.json` |

#### Step 2: Spawn Specialists [PARALLEL OK]

All 5 specialists are spawned in parallel (the only parallel point in requirements gathering).

#### Step 2.1: Spawn Verification Gate

After all spawn calls return, the orchestrator verifies results:
- Builds a `spawned_specialists` list (successful) and `failed_specialists` list (errors/timeouts)
- **If all succeeded:** proceed to the interactive loop
- **If any failed:** escalate to the user with options to retry, continue without the failed specialists, or abort

The `approved_specialists` list carries forward to determine which analysis files are expected later.

#### Step 3: Interactive Loop [INTERACTIVE LOOP]

Each iteration follows a strict sequential order:
1. Receive incoming messages from specialists
2. Summarize specialist questions → `AskUserQuestion`
3. Wait for the user's answer
4. `SendMessage` to relay the answer to relevant specialists

No agent spawning, synthesis, or file checks during this loop.

#### Step 4: Validate Analysis Files

When the interactive loop winds down, the orchestrator validates analysis files by checking both existence AND JSON shape (specialist field, findings array with area fields).

#### Step 4.1: Completion Verification Gate

Compares validated files against the `approved_specialists` list:
- **If all approved specialists have valid files:** proceed to synthesis
- **If any are missing or invalid:** escalate to user with options to wait, proceed with partial data, or abort

#### Step 5: Synthesis

A **requirements-gatherer** agent runs in synthesis mode with the validation output and approved specialists list included in its prompt. It reads all analysis files, validates scope with the user, and writes `user-story.json`.

The requirements-gatherer also performs its own defense-in-depth pre-check — verifying the approved specialists list is present in its prompt and that expected files exist before proceeding.

#### Step 6: Shutdown

After verifying `user-story.json` exists and is valid, specialists are shut down and the requirements task is marked completed. Control returns to the main loop (the orchestrator does not manually start the next stage).

### Phase 2: Planning

A **planner** agent (Architect + Fullstack Developer hybrid) reads `user-story.json` and produces `plan-refined.json` containing:
- Technical approach and steps
- Test plan
- Risk assessment
- Completion promise

### Phase 3: Plan Reviews (Sequential)

Each plan-review stage in the pipeline config runs sequentially. The default pipeline has 3 plan reviews (Sonnet → Opus → Sonnet), but this is configurable.

Each reviewer reads `user-story.json` and `plan-refined.json`, then writes a review to `plan-review-{N}.json` with:
- `status`: `approved`, `needs_changes`, `needs_clarification`, or `rejected`
- `requirements_coverage`: mapping of acceptance criteria to plan steps

If a reviewer returns `needs_changes`, the orchestrator creates a fix task + re-review task for the **same stage index** (not the next reviewer).

### Phase 4: Implementation

An **implementer** agent reads the user story and plan, then writes code. Output goes to `impl-result.json`.

The implementer can be resumed with preserved context for iterative fixes.

### Phase 5: Code Reviews (Sequential)

Each code-review stage runs sequentially. The default has 3 code reviews (Sonnet → Opus → Sonnet), configurable.

Each reviewer checks:
- OWASP Top 10 security checklist
- Error handling, resource management, configuration
- Code quality, concurrency, logging
- Acceptance criteria verification (every AC from `user-story.json` must be verified)

### Phase 6: Completion

When all reviews approve:
1. Results are reported to the user
2. The pipeline team is deleted (cleans up task state)
3. Session managers are shut down

## Dynamic Fix Tasks and Re-Review

When a review returns `needs_changes`:

1. A **fix task** is created, blocked by the current review
2. A **re-review task** is created for the **same stage index**, blocked by the fix
3. The next stage in the pipeline is blocked by the re-review

The re-review overwrites the same output file (e.g., `code-review-2.json`). The next reviewer cannot start until the current reviewer approves.

After `max_iterations` total re-reviews across all stages, the pipeline escalates to the user.

## Progressive Enrichment

Before marking each task completed, the orchestrator extracts key context (max 500 chars) from the output file and appends it to the next task's description. This gives each agent relevant context from the previous phase without re-reading full artifacts.

## Terminal States

| State | Meaning | Action |
|-------|---------|--------|
| `complete` | All reviews approved | Report success |
| `max_iterations_reached` | Exceeded max re-review cycles | Escalate to user |
| `plan_rejected` | CLI reviewer rejected plan | User decision needed |
| `code_rejected` | CLI reviewer rejected code | User decision needed |
| `implementation_failed` | Implementation blocked | User decision needed |

## Output Artifacts

| File | Created By | Contents |
|------|-----------|----------|
| `pipeline-tasks.json` | Orchestrator | Team name, resolved config snapshot, stage-to-task mapping |
| `user-story.json` | Requirements gatherer | Title, requirements, acceptance criteria, scope |
| `plan-refined.json` | Planner | Technical approach, steps, test plan, risk assessment |
| `plan-review-{N}.json` | Plan reviewers | Status, summary, requirements coverage |
| `impl-result.json` | Implementer | Status, changed files, test results |
| `code-review-{N}.json` | Code reviewers | Status, checklist, issues, AC verification |
| `analysis-*.json` | Specialist teammates | Domain-specific analysis findings |
