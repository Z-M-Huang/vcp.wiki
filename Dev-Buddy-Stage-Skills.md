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

    Q1 -->|"invoke_skill: ralph-build"| BUILD_ENTRY

    subgraph BUILD_MECHANICAL["build-loop-runner.ts — no orchestrator LLM in control loop"]
        BUILD_ENTRY["CC → Bash: build-loop-runner.ts<br/>(single call, owns entire build loop)"]
        B_SM["import: state-machine main ⟶ next unit"]
        B_DISPATCH["subprocess: stage-runner.ts<br/>⟶ configured executor"]
        B_BP{"spawnSync: backpressure<br/>test, typecheck, lint"}
        B_WRITE_PASS["Write Status: done<br/>+ Attempts to unit file"]
        B_WRITE_FAIL["Write Status: pending/failed<br/>+ Attempts to unit file"]
        B_MORE{"More<br/>units?"}

        BUILD_ENTRY --> B_SM
        B_SM --> B_DISPATCH
        B_DISPATCH --> B_BP
        B_BP -->|fail, attempts left| B_WRITE_FAIL
        B_WRITE_FAIL --> B_SM
        B_BP -->|pass| B_WRITE_PASS
        B_WRITE_PASS --> B_MORE
        B_MORE -->|yes| B_SM
    end

    B_MORE -->|"all done ⟶ JSON: build_loop_complete"| Q1

    Q1 -->|"invoke_skill: review"| CR
    CR["CODE REVIEW — multi-AI flow tracing<br/>🔧 CC → Bash: stage-runner.ts"]
    CR -->|approved| Q1
    CR -->|needs_changes| BUILD_ENTRY
    CR -->|rejected| STOP([Escalate to User])

    Q1 -->|"invoke_skill: uat"| UAT
    UAT["UAT — Playwright + full backpressure<br/>🔧 CC → Bash: stage-runner.ts"]
    UAT -->|all pass| DONE([Done])
    UAT -->|any fail| BUILD_ENTRY
```

**Script enforcement boundaries:**
- **ralph-state-machine.ts** (passive) — Computes next action when queried. CC calls it via Bash before every stage transition. Reads plan + unit files, returns JSON with the next action. Never drives execution.
- **stage-runner.ts** (dispatch) — Multi-executor dispatcher. CC calls it via Bash for all 6 stages. Loads config, resolves system prompts, spawns executors (subscription/API/CLI), synthesizes outputs.
- **build-loop-runner.ts** (mechanical loop) — Owns the entire build inner loop. CC calls it once via Bash; it loops internally: queries SM (import), dispatches executor (subprocess to stage-runner), runs backpressure (spawnSync), writes unit status (fs). Returns one JSON blob when done.
- **CC Main Process** (LLM) — Drives the outer pipeline: queries SM, invokes scripts, validates synthesis, presents user checkpoints, replays task operations. Does NOT execute the build inner loop.

### Inner Loop (BUILD -> CODE REVIEW)

The build inner loop is fully mechanical via `build-loop-runner.ts` — no orchestrator LLM in the control loop:

1. CC calls `build-loop-runner.ts` once via Bash
2. The runner queries the state machine (import) for the next unit
3. Dispatches the unit to the configured executor via `stage-runner.ts` (subprocess)
4. Runs backpressure mechanically (spawnSync: tests, types, lint)
5. Writes unit status to disk (`done`, `pending` for retry, or `failed`)
6. Repeats until all units are done or blocked
7. Returns a single JSON result to the orchestrator with task operations to replay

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
    unit-1.md                  <- Per-unit implementation spec, attempts, backpressure
    unit-2.md
    ...
```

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

## Enforcement Stack

| Layer | Catches | Mechanism |
|-------|---------|-----------|
| Unit plan + contracts | Intent drift, incomplete wiring | Data flow traces, interface contracts, authoritative sources |
| Mechanical backpressure | Compilation, type, lint errors | Orchestrator runs tests/typecheck/lint after each unit |
| Orchestrator section check | Incomplete decomposition | Mechanical grep for required sections in unit files |
| Orchestrator verify | Subagent false self-reports | Orchestrator independently confirms backpressure results |
| Orchestrator source probe | External truth violations | Post-review binding constraint verification |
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

The tool registry maps between Anthropic and OpenAI tool name conventions:

| Anthropic | OpenAI |
|-----------|--------|
| Read | read_file |
| Write | write_file |
| Edit | edit_file |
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

**Build stage exception:** The build stage does NOT use `stage-runner.ts` directly from the orchestrator. Instead, the orchestrator calls `build-loop-runner.ts`, which owns the entire build inner loop mechanically. The runner queries the state machine (import), dispatches each unit to the configured executor via `stage-runner.ts` (subprocess), runs backpressure (spawnSync), and writes unit status to disk. It returns a single JSON result when all units are done (or blocked/failed).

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
