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

While specialists explore:
1. The orchestrator receives specialist messages (auto-delivered)
2. Uses findings to ask the user informed questions via `AskUserQuestion`
3. Sends user answers back to relevant specialists

After all analysis files are written, a **requirements-gatherer** agent runs in synthesis mode — it reads all analysis files, validates scope with the user, and writes `user-story.json`.

Specialists are then shut down (the pipeline team persists for the remaining phases).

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
