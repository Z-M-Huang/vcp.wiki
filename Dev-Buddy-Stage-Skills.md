# Stage Skills Guide

Dev Buddy uses modular **stage skills** that each read from and append to a **single plan file**. No scattered artifact files — all phases build on the same document.

## Available Skills

| Skill | Command | Reads From Plan File | Appends to Plan File |
|-------|---------|---------------------|---------------------|
| **Run Pipeline** | `/dev-buddy-run <pipeline>` | — | Runs all stages in the named pipeline |
| **Requirements** | `/dev-buddy-requirements` | RCA Diagnosis (if bug-fix) | Requirements + TDD Test Plan + Risk Registry |
| **RCA** | `/dev-buddy-rca` | (none — first phase) | RCA Diagnosis |
| **Plan** | `/dev-buddy-plan` | Requirements + TDD Test Plan | Implementation Steps |
| **Review** | `/dev-buddy-review --plan` | All sections | Plan Review Record (with false-positive analysis) |
| **Implement** | `/dev-buddy-implement` | Implementation Steps + TDD Test Plan | Step status updates |
| **Review** | `/dev-buddy-review --code` | All sections + git diff | Code Review Record (with false-positive analysis) + Sign-off |

## Single Plan File Architecture

All phases append to one plan file (Claude Code native plan at `~/.claude/plans/`). The file grows top-to-bottom:

```
# Plan: {title}
├── ## RCA Diagnosis (bug-fix only)
├── ## Requirements (user story, ACs, scope, impact analysis)
├── ## TDD Test Plan (unit, e2e, skill tests — BEFORE planning)
├── ## Risk Registry (severity, mitigation, user acknowledgment)
├── ## Implementation Steps (granular, AC-mapped, test-mapped)
├── ## Plan Review Record (fenced JSON — machine-parseable)
├── ## Code Review Record (fenced JSON — machine-parseable)
└── ## Sign-off (timestamps)
```

## Typical Workflows

### Feature Development

```
/dev-buddy-run feature Add user authentication with JWT
  ↓ requirements: appends Requirements + TDD Test Plan + Risk Registry
  ↓ planning: appends Implementation Steps (mapped to ACs and test IDs)
  ↓ plan-review: appends Plan Review Record (fenced JSON)
  ⏸ USER CONFIRMATION CHECKPOINT — review findings before proceeding
  ↓ implementation: TDD loop per step: run tests → implement → run tests → pass/fail
  ↓ code-review: appends Code Review Record + Sign-off
  ⏸ USER CONFIRMATION CHECKPOINT — review findings before completing
```

### Bug Fix

```
/dev-buddy-run bug-fix Login fails with 500 when email has plus sign
  ↓ rca: appends RCA Diagnosis (evidence-based, file:line citations)
  ↓ requirements: reads RCA, appends Requirements + TDD Test Plan + Risk Registry
  ↓ planning → plan-review (⏸ checkpoint) → implementation → code-review (⏸ checkpoint)
```

### Custom Pipeline

```
/dev-buddy-run hotfix Critical: payment gateway timeout
  ↓ rca → implementation → code-review (⏸ checkpoint)
```

Individual stage skills (`/dev-buddy-requirements`, `/dev-buddy-plan`, etc.) remain available for running stages independently outside of a pipeline.

## User Confirmation Checkpoints

The `plan-review` and `code-review` stages are **confirmation checkpoints**. When running a pipeline via `/dev-buddy-run`, the pipeline pauses after these stages and presents the review findings to the user:

- **Plan review checkpoint** — The user reviews plan review findings and decides whether to proceed to implementation or request changes.
- **Code review checkpoint** — The user reviews code review findings and decides whether to accept the implementation or request fixes.

If the user requests changes, the pipeline loops back (up to `max_iterations`) to re-run the relevant stages.

## Review Harness: False-Positive Analysis

Review stages (plan-review and code-review) include a **false-positive analysis** step. Each review finding is evaluated for potential misinterpretation:

- Each AC in the review record may include a `misinterpretation` field explaining how the reviewer might have misunderstood the requirement or code.
- Findings flagged as likely false positives are surfaced separately so the user can quickly dismiss them.
- This reduces noise in review output and helps users focus on genuine issues.

## Key Design Principles

### 1. TDD-First

Tests are generated in the **requirements phase**, BEFORE planning. The planner maps implementation steps to existing test IDs. The implementer runs mapped tests before and after each step.

### 2. Pessimistic-First

Every phase assumes the worst:

| Phase | Pessimistic Framing |
|-------|-------------------|
| Requirements | "What will BREAK if we implement this?" — cite file:line |
| Planning | "How could this become technical debt?" — cite searched alternatives |
| Plan Review | "What test would fail if this step has a bug?" — cite test IDs |
| Implementation | "Run tests FIRST to establish failing baseline" — TDD discipline |
| Code Review | "Trace every AC through input → processing → output" — cite file:line |

### 3. Risk Registry

Risks identified during requirements must be acknowledged by the user before implementation begins. Unacknowledged risks block the pipeline.

### 4. Granular Agile Units

Each implementation step is:
- One architectural unit (single module/function/component)
- Mapped to at least one AC and one test ID
- Has a specific rollback procedure
- Implementable without design decisions from the implementer

### 5. TaskManagement Progress Tracking

- Orchestrators create one task per pipeline phase with `blockedBy` chaining
- Implementation creates one task per step
- `TaskList()` enables resume after context compaction

## How Stage Skills Work

### 1. Load Config

Each skill reads `~/.vcp/dev-buddy.json` (v4 format) to determine which executors to use.

### 2. Resolve Executors

Each executor is a combination of role prompt + AI preset + model. The stage definition is composed with the role prompt at dispatch time.

### 3. Dispatch

- **Subscription:** `Task(subagent_type: "general-purpose", model, prompt)`
- **API:** Background process via `one-shot-runner.ts` → temp file output
- **CLI:** Background process via `one-shot-runner.ts`

### 4. Parallel Execution

Adjacent `parallel: true` executors run simultaneously. Sequential executors run one at a time after the parallel group completes.

### 5. Append to Plan File

After executors complete, the **skill** (not the executor) reads the executor output and appends it as a section to the plan file. Executor outputs go to temp files, not the plan file directly.

## Synthesizer Pattern

When a stage has multiple executors, the **last executor** acts as the **synthesizer**:

1. Parallel executors dispatch simultaneously
2. Sequential executors dispatch one at a time
3. The last executor (synthesizer) runs last — it performs its own analysis AND reads all prior outputs
4. The skill takes the synthesizer's consolidated result and appends it to the plan file

## Evidence-Bound Reviews

Review findings must include:
- `contract_reference` — which AC, plan step, or security rule
- `evidence` — specific file:line reference
- `fix_type` — `must_fix` or `advisory`

Reviews use fenced JSON blocks in the plan file for machine-parseability while keeping the overall document human-readable.

## Post-Planning Autonomy

After plan review approves:
- **Review** can ask user questions, but MUST check the plan file first — never re-ask what's been decided
- **Implementation** is fully autonomous — no user prompts (only true blockers like missing credentials)

## Creating Custom Role Prompts

Use `/dev-buddy-create-prompt` to create custom role prompts. Then assign them to executors in a stage via `/dev-buddy-config`.
