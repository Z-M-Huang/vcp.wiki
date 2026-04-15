# Stage Skills Guide

Dev Buddy uses the **Ralph loop architecture** — 6 stages with two nested loops (build inner, UAT outer) that chain discovery through acceptance testing. State lives in **plan files on disk**: a master plan plus per-unit plans.

## Available Skills

| Skill | Command | Purpose |
|-------|---------|---------|
| **Ralph Orchestrator** | `/dev-buddy-ralph <description>` | Full feature development — chains all 6 stages with loop logic |
| **Discover** | `/dev-buddy-discover` | Explore codebase and running app before any changes |
| **Requirements** | `/dev-buddy-requirements` | Define acceptance criteria + design UAT scenarios |
| **Decompose** | `/dev-buddy-decompose` | Break feature into small, independently testable units |
| **Build** | `/dev-buddy-build` | Implement units with fresh context and mechanical backpressure |
| **Code Review** | `/dev-buddy-code-review` | Multi-AI semantic drift detection with AC tracing |
| **UAT** | `/dev-buddy-uat` | Execute UAT tests and full backpressure against the running app |
| **Once** | `/dev-buddy-once` | Single task with any AI provider |
| **Chatroom** | `/dev-buddy-chatroom` | Multi-AI competitive debate |
| **Config** | `/dev-buddy-config` | Web configuration portal |

## Ralph Loop Architecture

```mermaid
---
config:
  flowchart:
    curve: linear
---
flowchart TD
    START(["/dev-buddy-ralph"]) --> INIT["Create plan file + stage tasks"]
    INIT --> Q1

    Q1[["CC → Bash: ralph-state-machine.ts --action next<br/>⬇ JSON: next action + state"]]

    Q1 -->|"invoke_skill: discover"| D
    D["DISCOVER — multi-AI executors<br/>🔧 CC → Bash: stage-runner.ts"]
    D --> D_VAL{"Adversarial<br/>validation<br/>🔧 CC validates<br/>synthesis"}
    D_VAL -->|fail, retries left| D
    D_VAL -->|pass / exhausted| D_UC{"User<br/>Checkpoint<br/>🔧 CC → AskUser"}
    D_UC -->|Approve| Q1
    D_UC -->|Reject / Context| D

    Q1 -->|"invoke_skill: requirements"| R
    R["REQUIREMENTS + UAT — multi-AI executors<br/>🔧 CC → Bash: stage-runner.ts"]
    R --> R_VAL{"Adversarial<br/>validation<br/>6 backpressure gates"}
    R_VAL -->|fail, retries left| R
    R_VAL -->|pass / exhausted| R_UC{"User<br/>Checkpoint"}
    R_UC -->|Approve| Q1
    R_UC -->|Reject / Context| R

    Q1 -->|"invoke_skill: decompose"| DC
    DC["DECOMPOSE — multi-AI executors<br/>🔧 CC → Bash: stage-runner.ts"]
    DC --> DC_VAL{"Adversarial<br/>validation<br/>+ section check"}
    DC_VAL -->|fail, retries left| DC
    DC_VAL -->|pass / exhausted| DC_UC{"User<br/>Checkpoint"}
    DC_UC -->|Approve| Q1
    DC_UC -->|Reject / Context| DC

    Q1 -->|"invoke_skill: ralph-build<br/>(per unit)"| BUILD_ENTRY

    subgraph BUILD_MECHANICAL["build-loop-runner.ts --unit N — retry loop per unit"]
        BUILD_ENTRY["CC → Bash: build-loop-runner.ts --unit N"]
        B_DISPATCH["subprocess: stage-runner.ts<br/>⟶ configured executor"]
        B_BP{"spawnSync: backpressure<br/>test, typecheck, lint"}
        B_REVIEW{"unit-review<br/>configured?"}
        B_WRITE_PASS["Write Status: done"]
        B_RETRY["Write Status: pending<br/>(retry)"]
        B_FAILED["Write Status: failed"]

        BUILD_ENTRY --> B_DISPATCH
        B_DISPATCH --> B_BP
        B_BP -->|pass| B_REVIEW
        B_REVIEW -->|"skip / PASS"| B_WRITE_PASS
        B_REVIEW -->|"NEEDS_CHANGES,<br/>attempts left"| B_RETRY
        B_REVIEW -->|"NEEDS_CHANGES,<br/>exhausted"| B_FAILED
        B_BP -->|fail, attempts left| B_RETRY
        B_RETRY --> B_DISPATCH
        B_BP -->|fail, exhausted| B_FAILED
    end

    B_WRITE_PASS -->|"JSON: unit_done"| Q1
    B_FAILED -->|"JSON: unit_failed"| Q1

    Q1 -->|"invoke_skill: review"| CR
    CR["CODE REVIEW — multi-AI flow tracing<br/>🔧 CC → Bash: stage-runner.ts"]
    CR -->|approved| Q1
    CR -->|needs_changes| Q1
    CR -->|rejected| STOP([Escalate to User])

    Q1 -->|"invoke_skill: uat"| UAT
    UAT["UAT — Playwright + full backpressure<br/>🔧 CC → Bash: stage-runner.ts"]
    UAT -->|all pass| DONE([Done])
    UAT -->|any fail| Q1
```

**Script enforcement boundaries:**
- **ralph-state-machine.ts** (passive) — Computes next action when queried. CC calls it via Bash before every stage transition. Reads plan + unit files, returns JSON with the next action. Never drives execution.
- **stage-runner.ts** (dispatch) — Multi-executor dispatcher. CC calls it via Bash for all stages. Loads config, resolves system prompts, spawns executors (subscription/API/CLI), synthesizes outputs.
- **build-loop-runner.ts** (single-unit executor) — Owns single-unit execution with internal retries. CC calls it per unit via Bash with `--unit N`; it retries internally: dispatches executor (subprocess to stage-runner), runs backpressure (spawnSync), optional semantic review (subprocess to stage-runner with unit-review), writes unit status (fs). Returns JSON when the unit is done or failed.
- **CC Main Process** (LLM) — Drives the pipeline: queries SM, invokes scripts, validates synthesis, presents user checkpoints, updates tasks. Drives unit-to-unit build progression via state machine queries and task management.

### Inner Loop (BUILD -> CODE REVIEW)

Per-unit retry loop is fully mechanical via `build-loop-runner.ts --unit N`. Unit-to-unit progression is driven by the CC orchestrator via state machine queries:

1. CC queries the state machine for the next unit (`--action next`)
2. CC calls `build-loop-runner.ts --unit N` for that unit
3. The runner dispatches the unit to the configured executor via `stage-runner.ts` (subprocess). The dispatch prompt is assembled in priority order: static plan → `PRIOR MECHANICAL FAILURE` block (if the last attempt failed mechanically, carried in-memory from the previous attempt) → `PRIOR REVIEW FEEDBACK` → instruction.
4. Runs backpressure mechanically (spawnSync: tests, types, lint)
5. Optionally runs per-unit semantic review (if `unit-review` stage has executors)
6. Writes unit status (status, attempts, review feedback, latest-attempt summary) into the unit file's runner tail (a fenced region delimited by `<!-- RUNNER_TAIL_START -->`).
7. Returns `unit_done` or `unit_failed` JSON to the orchestrator
8. CC updates the unit task status and re-queries the state machine for the next action

### Review Gate (CODE REVIEW)

Multi-executor dispatch:
- Each reviewer traces ACs at three levels: point check (file:line), flow check (hop-by-hop data path verification), intent check (authoritative source constraints)
- Stub/orphan detection classifies new functions as connected, stub, or orphan
- Orchestrator synthesizes findings and runs post-review source verification against binding constraints from ADRs/wiki
- Verdict: **approved** -> UAT, **needs_changes** -> back to BUILD, **rejected** -> user

### Outer Loop (UAT)

1. Run Playwright UAT tests designed in requirements stage
2. Run all mechanical backpressure
3. If all pass: done
4. If fail: identify affected units, loop back to BUILD -> CODE REVIEW -> UAT (up to `max_outer_iterations`)

## Plan File Layout

State lives in project-local `.vcp/plan/` directory:

```
{PROJECT}/.vcp/plan/
  ralph-{slug}.md              <- Master plan (status, discovery, requirements, units table, UAT results)
  ralph/{slug}/
    unit-1.md                  <- Per-unit implementation spec + runner tail (status, attempts, review feedback, latest build attempt)
    unit-2.md
    ...
```

### Unit File Runner Tail

Each unit file ends with a fenced runner-tail region that the build-loop-runner overwrites on every write. The LLM-authored spec above the marker is static; the tail below is owned by the runner:

```markdown
# Unit 1: Implement foo
**Status:** pending
**Attempts:** 2

### Entropy / ### Acceptance Criteria / ### Interface Contract / ...
(LLM-authored static spec)

<!-- RUNNER_TAIL_START -->

## Review Feedback
AC-1 violated: missing null check at src/foo.ts:42

## Latest Build Attempt
Attempt 2 backpressure: bun test failed (exit 1)
```

**Mechanical excerpts are in-memory only.** On a non-zero exit from dispatch or backpressure, stdout+stderr head+tail excerpts (≤1000 chars each, verbatim) are carried forward as a local variable in the `runSingleUnit` retry loop and injected into the next attempt's `--- PRIOR MECHANICAL FAILURE ---` block. They are not persisted — a mid-unit process restart loses the excerpt. Review feedback, which does persist via the unit-file tail, survives.

### Master Plan Structure

```markdown
# Ralph: {Feature Title}

**Status:** discover
**Created:** {date}

---

## Discovery
(findings from discover stage)

## Requirements
(acceptance criteria, UAT scenarios, risk registry)

## Units of Work
| Unit | Title | Status | Attempts |
|------|-------|--------|----------|
| 1 | ... | pending | 0 |
| 2 | ... | pending | 0 |

## Code Review
(pending)

## UAT Results
(pass/fail per scenario)
```

### Status Transitions

The master plan's **Status:** field tracks the current stage:

| Status | Current Stage | Next Action |
|--------|--------------|-------------|
| `discover` | Discovery | `invoke_skill` → `dev-buddy-discover` |
| `discover-review` | User approval gate | `user_checkpoint` → approve → `requirements` / reject → `discover` |
| `requirements` | Requirements + UAT | `invoke_skill` → `dev-buddy-requirements` |
| `requirements-review` | User approval gate | `user_checkpoint` → approve → `decompose` / reject → `requirements` |
| `decompose` | Decomposition | `invoke_skill` → `dev-buddy-decompose` |
| `decompose-review` | User approval gate | `user_checkpoint` → approve → `build` / reject → `decompose` |
| `build` | Build | `invoke_skill` → `dev-buddy-build` |
| `review` | Code Review | `invoke_skill` → `dev-buddy-code-review` |
| `uat` | UAT | `invoke_skill` → `dev-buddy-uat` |
| `done` | Complete | `done` |

Skills always allowed regardless of status: `dev-buddy-ralph`, `dev-buddy-chatroom`, `dev-buddy-once`, `dev-buddy-config`.

## User Checkpoints

The Ralph loop pauses for user approval at three points via review-gated statuses:

- **`discover-review`** — After discovery, findings are presented. User approves (→ `requirements`) or requests changes (→ `discover` with `## Feedback` section).
- **`requirements-review`** — After requirements, ACs and UAT scenarios are presented. User approves (→ `decompose`) or requests changes (→ `requirements` with `## Feedback` section).
- **`decompose-review`** — After decomposition, unit breakdown is presented. User approves (→ `build`) or requests changes (→ `decompose` with `## Feedback` section).

Each checkpoint is enforced by the state machine (`ralph-state-machine.ts`), which emits a `user_checkpoint` action with an `approveStatus` field. The stage skill already obtains user approval via AskUserQuestion before writing the `-review` status. The orchestrator auto-advances by writing `approveStatus` to the plan — it does not re-ask the user.

The orchestrator also escalates to the user when:
- `max_build_attempts` or `max_outer_iterations` is exhausted
- Code review verdict is **rejected**

## Enforcement Stack (9 Layers)

| Layer | Catches | Mechanism |
|-------|---------|-----------|
| Unit plan + contracts | Intent drift, incomplete wiring | Data flow traces, interface contracts, authoritative sources |
| Mechanical backpressure | Compilation, type, lint errors | Runner runs tests/typecheck/lint after each unit |
| Per-unit semantic review (optional) | AC violations, contract mismatches, tautological tests | Multi-AI review after backpressure pass (`unit-review` stage) |
| Orchestrator section check | Incomplete decomposition | Mechanical grep for required sections in unit files |
| Orchestrator verify | Subagent false self-reports | Orchestrator independently confirms backpressure results |
| Code review (multi-AI) | Semantic drift, integration gaps, orphan code | Flow tracing (3-level), stub detection, cross-unit integration |
| UAT (Playwright) | Real user scenario failures | Tests designed in requirements, run in UAT stage |
| User checkpoint | Everything above missed | User approves after decompose, on exhaustion |
| TaskManagement | Process compliance (no skipping) | Task dependency chain prevents stage regression |
| Plan files on disk | State survival after compaction | Master plan + unit plans persist across context windows |

### `--allowed-tools` Structural Enforcement

API executors dispatched via `api-task-runner.ts` receive `--allowed-tools` based on the stage definition's `tools` frontmatter. This structurally restricts which tools the API executor can call.

| Stage | Allowed Tools |
|-------|--------------|
| `discovery` | Read, Glob, Grep |
| `ralph-requirements` | Read, Glob, Grep |
| `decomposition` | Read, Glob, Grep |
| `ralph-build` | Read, Write, Edit, Bash, Glob, Grep |
| `ralph-code-review` | Read, Glob, Grep |
| `ralph-uat` | Read, Bash, Glob, Grep |
| `unit-review` (optional) | Read, Glob, Grep |

The tool registry maps PascalCase names (used in `--allowed-tools`) to agentool keys:

| Name | Key |
|------|-----|
| Read | read |
| Write | write |
| Edit | edit |
| Bash | bash |
| Glob | glob |
| Grep | grep |

**Limitation:** Subscription executors (Agent tool) and CLI executors cannot be structurally restricted — they rely on prompt-level enforcement only.

## How Stage Skills Work

### 1. Run stage-runner.ts

For discovery, requirements, decomposition, code review, and UAT stages, the skill invokes `stage-runner.ts` as a background subprocess:

```bash
bun "${CLAUDE_PLUGIN_ROOT}/scripts/stage-runner.ts" \
  --stage-type <type> --plan <path> --cwd "${CLAUDE_PROJECT_DIR}" --task-stdin <<< "<feature>"
```

The script handles the full dispatch+synthesize pipeline:
1. Reads `~/.vcp/dev-buddy.json` → gets executors for the stage
2. Reads `~/.vcp/ai-presets.json` → resolves preset details
3. Composes system prompts (stage definition + role prompt)
4. Builds per-stage task input (feature description + prior stage context from plan)
5. Segments executors by `parallel` flag into ordered groups
6. Dispatches each segment:
   - **Subscription:** `claude -p` CLI (non-interactive mode)
   - **API:** `api-task-runner.ts` subprocess with `--stage-type`, `--system-prompt`, `--allowed-tools`
   - **CLI:** `one-shot-runner.ts --output-id` subprocess
7. Passes collected outputs to the synthesizer (last non-parallel executor)
8. Returns structured JSON on stdout

**Progress tracking:** During execution, the stage runner writes a progress file to `.vcp/plan/.state/stage-progress-{stageType}-{pid}.json`. This file updates atomically as each executor transitions through `pending → running → done | failed`. You can poll this file from another terminal to monitor progress during long-running multi-executor stages:

```bash
cat .vcp/plan/.state/stage-progress-discovery-*.json | jq '{completed, failed, total, executors: [.executors[] | {index, status, duration_s}]}'
```

The file includes `finished_at` and `outcome` fields to distinguish active runs from completed ones. Stderr progress lines (`[N/TOTAL] executor IDX ... done (Xs)`) are emitted for multi-executor stages only (single-executor builds produce no extra output).

**Build stage exception:** The build stage does NOT use `stage-runner.ts` directly from the orchestrator. Instead, the orchestrator calls `build-loop-runner.ts --unit N` per unit, which handles single-unit execution with internal retries. The runner dispatches the executor via `stage-runner.ts` (subprocess), runs backpressure (spawnSync), optionally runs per-unit semantic review (if `unit-review` stage is configured), and writes unit status to disk. It returns `unit_done` or `unit_failed` JSON per unit.

### 2. Validate

The skill reads the stage-runner output and validates against stage-specific gates in the main context.

### 3. Write + Set Status

The skill writes the synthesized output to the plan file and sets the appropriate status:
- **Orchestrated** (via `/dev-buddy-ralph`): writes `*-review` status (e.g., `discover-review`)
- **Standalone** (direct skill invocation): presents to user via AskUserQuestion, writes the next status on approval

### 4. Stage Gate Enforcement

Pipeline integrity is enforced by the ralph state machine (`ralph-state-machine.ts`):
- **Status sequencing** — `computeNextAction()` returns the correct skill for the current status. Review-gated statuses (`discover-review`, `requirements-review`, `decompose-review`) emit `user_checkpoint` actions.
- **Precondition checks** — `checkPreconditions()` verifies prior stage artifacts exist before allowing progression (e.g., `## Discovery` must exist before requirements, unit files must exist before build).
- **Post-invocation verification** — The orchestrator (`dev-buddy-ralph`) verifies the stage skill wrote the correct `*-review` status and corrects it if needed.

> **Note:** The three enforcement hooks (`ralph-stage-gate.ts`, `dispatch-gate.ts`, `uat-completion-gate.ts`) were removed in v0.5.0. See [[Hooks Reference]] for migration details.

### 5. Append to Plan File

After executors complete, the **skill** (not the executor) reads executor output and updates the master plan or unit plan files. Executor outputs go to temp files, not plan files directly.

## Key Design Principles

### 1. Fresh Context Per Attempt

Each build attempt reads the unit plan from disk in a fresh context. This prevents accumulated context from drifting the implementation. Failed attempts append failure details to the unit plan so the next attempt learns from them.

### 2. Unit-Based Decomposition

Features are broken into ~50 LOC units, each independently testable with specific backpressure commands. Units form a dependency DAG — no cycles allowed. The first unit writes UAT test scaffolding (TDD-style).

### 3. Mechanical Backpressure

The orchestrator independently verifies build results by running test/typecheck/lint commands. This catches subagent false self-reports ("tests pass" when they don't).

### 4. Multi-AI Diversity

Multiple executors can be assigned to review and analysis stages. Different AI models catch different issues — the orchestrator synthesizes findings from all reviewers.

### 5. TaskManagement Progress Tracking

- Orchestrator creates one task per stage with `blockedBy` chaining
- Build creates one task per unit
- `TaskList()` enables resume after context compaction

### 6. External Truth Anchoring

Discovery audits authoritative documents (ADRs, wiki, specs) for the feature area. Contradictions between docs and code are surfaced as explicit findings. Requirements must resolve contradictions before defining ACs using source precedence (`ADR > specs > wiki > README`). Unit files carry binding constraints from external sources that code review verifies independently.
