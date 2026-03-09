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

Five specialist teammates are spawned into the pipeline team to explore the codebase in parallel. The user's feature description is transported to the driver via `--description-file` (safe from shell injection) and included in every specialist's prompt.

#### Specialist Mission Briefs

Each specialist receives a rich **Mission Brief** prompt containing:

| Section | Contents |
|---------|----------|
| **Role** | Specialist's domain focus and expertise |
| **Mission** | The user's feature description and analysis goals |
| **Scope** | Domain-specific focus areas and analysis boundaries |
| **Output Schema** | Expected JSON structure (`findings`, `questions_for_user`, `out_of_scope`, `assumptions`) |
| **Team** | Names of sibling specialists (for awareness, not coordination) |
| **Q&A Protocol** | How to ask the user clarifying questions during analysis |
| **Completion Protocol** | How to signal analysis is complete |

Security specialists additionally receive VCP-specific output fields (`vcp_active`, `vcp_standards_referenced`, `vcp_rule` per finding).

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

#### Step 3: Interactive Loop with Q&A Relay [INTERACTIVE LOOP]

The interactive loop monitors specialist messages and relays clarifying questions to the user. Specialists can ask questions by tagging their `SendMessage` summary with `[QUESTION]`.

**Q&A Relay Flow:**

```
Specialist → SendMessage(summary: "[QUESTION] What auth framework?") → Lead
     ↓
receive_messages → driver detects [QUESTION] → appends to pending_questions[]
     ↓
next() → driver pops first question → emits ask_user
     ↓
ask_user report (user answers) → driver stores answer in active_relay
     ↓
next() → driver emits send_message to specialist with answer
     ↓
send_message report → persist to qa_transcript[], clear active_relay
     ↓
If pending_questions[] has more → pop next → repeat
Else → resume receive_messages polling
```

**Key behaviors:**
- Questions are queued in a FIFO array (`pending_questions[]`) — no dropped questions
- One question is relayed at a time (one-command-per-`next()` pattern preserved)
- **Deferred completion:** If a specialist sends both a `[QUESTION]` and a completion signal in the same poll, the driver defers marking it `completed` until all its pending questions are answered
- **Two-pass message processing:** Pass 1 collects ALL questions from the poll, Pass 2 processes completions with awareness of queued questions (prevents order-dependent bugs)
- All answered Q&A pairs are persisted in `qa_transcript[]` for use during synthesis

#### Step 4: Validate Analysis Files

When the interactive loop winds down (all specialists completed/shutdown/failed and no pending questions), the orchestrator validates analysis files by checking both existence AND JSON shape (specialist field, findings array with area fields).

#### Step 4.1: Completion Verification Gate

Compares validated files against the `approved_specialists` list:
- **If all approved specialists have valid files:** proceed to synthesis
- **If any are missing or invalid:** escalate to user with options to wait, proceed with partial data, or abort

#### Step 5: Synthesis

A **requirements-gatherer** agent runs in synthesis mode. Its prompt includes:
- The user's **feature description** (`FEATURE REQUEST:`)
- The **approved specialists** list
- The **Q&A transcript** from specialist interactions (questions already answered, so the gatherer can avoid re-asking)

It reads all analysis files, validates scope with the user, and writes the `user-story/` multi-file directory (with `manifest.json` written last to signal completion).

The requirements-gatherer also performs its own defense-in-depth pre-check — verifying the approved specialists list is present in its prompt and that expected files exist before proceeding.

#### Step 6: Shutdown

After verifying `user-story/manifest.json` exists and is valid, specialists are shut down and the requirements task is marked completed. Control returns to the main loop (the orchestrator does not manually start the next stage).

### Phase 2: Planning

A **planner** agent (Architect + Fullstack Developer hybrid) reads the `user-story/` directory and produces the `plan/` multi-file directory containing:
- `meta.json` — Technical approach, implementation config
- `steps/` — Individual step files (one per step)
- `test-plan.json`, `risk-assessment.json`, `dependencies.json`, `files.json`
- `manifest.json` (written last — signals completion, includes completion promise)

### Phase 3: Plan Reviews (Sequential or Parallel)

Plan-review stages run sequentially by default. Stages configured with `parallel: true` form parallel groups — stages in the same group run concurrently, and the next stage waits for all group members to complete. The default pipeline has 3 plan reviews (Sonnet → Opus → Sonnet).

Each reviewer reads `user-story/acceptance-criteria.json` and `plan/manifest.json` (with step files), then writes a review to `plan-review-{provider}-{model}-{N}-v{V}.json` with:
- `status`: `approved`, `needs_changes`, `needs_clarification`, or `rejected`
- `requirements_coverage`: mapping of acceptance criteria to plan steps

> **Status normalization:** API models may return synonym values (e.g., `passed`, `pass`, `completed`, `done`, `changes_needed`). The pipeline normalizes these automatically to the standard values above. Status matching is case-insensitive. If the top-level `status` field is missing, the pipeline also checks `review.status` as a fallback.

If a reviewer returns `needs_changes`, the orchestrator creates a fix task + re-review task for the **same stage index** (not the next reviewer).

### Phase 4: Implementation

An **implementer** agent reads the user story and plan, then writes code. Output goes to `impl-result.json`.

The implementer can be resumed with preserved context for iterative fixes.

#### Phased Reviews (Optional)

When `phased_reviews` is configured on the implementation stage, the orchestrator switches to **per-step execution**: each plan step is implemented individually, with reviews triggered after every `review_interval` steps (default 1). This catches defects close to where they are introduced.

See [[Phased Reviews|Dev-Buddy-Phased-Reviews]] for configuration details, workflow, and artifact structure.

### Phase 5: Code Reviews (Sequential or Parallel)

Code-review stages run sequentially by default. Stages configured with `parallel: true` form parallel groups — stages in the same group run concurrently, and the next stage waits for all group members. The default has 3 code reviews (Sonnet → Opus → Sonnet), configurable.

Each reviewer checks:
- OWASP Top 10 security checklist
- Error handling, resource management, configuration
- Code quality, concurrency, logging
- Acceptance criteria verification (every AC from `user-story/acceptance-criteria.json` must be verified)

### Phase 6: Completion

When all reviews approve:
1. Results are reported to the user
2. The pipeline team is deleted (cleans up task state)

## Dynamic Fix Tasks and Re-Review

When a review returns `needs_changes`:

1. A **fix task** is created, blocked by the current review
2. A **re-review task** is created for the **same stage index**, blocked by the fix
3. The next stage in the pipeline is blocked by the re-review

Re-reviews create new files with an incremented version (e.g., `code-review-anthropic-subscription-sonnet-2-v1.json` → `...-v2.json`). Previous versions are preserved (append-only). The next reviewer cannot start until the current reviewer approves.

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
| `user-story/` | Requirements gatherer | Multi-file directory: `manifest.json`, `meta.json`, `requirements.json`, `acceptance-criteria.json`, `scope.json`, `test-criteria.json` |
| `plan/` | Planner | Multi-file directory: `manifest.json`, `meta.json`, `steps/`, `test-plan.json`, `risk-assessment.json`, `dependencies.json`, `files.json` |
| `plan-review-{provider}-{model}-{N}-v{V}.json` | Plan reviewers | Status, summary, requirements coverage |
| `impl-result.json` | Implementer | Status, changed files, test results |
| `impl-steps/impl-step-{N}-v{V}.json` | Implementer (phased) | Per-step implementation result |
| `phased-reviews/phased-review-{provider}-{model}-step-{N}-v{V}.json` | Phased reviewer | Per-batch review verdict |
| `code-review-{provider}-{model}-{N}-v{V}.json` | Code reviewers | Status, checklist, issues, AC verification |
| `analysis-*.json` | Specialist teammates | Domain-specific analysis findings |
