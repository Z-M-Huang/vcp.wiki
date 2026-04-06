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
    INIT --> D

    D["DISCOVER — multi-AI executors"]
    D --> D_VAL{"Adversarial<br/>validation"}
    D_VAL -->|fail, retries left| D
    D_VAL -->|pass / exhausted| D_UC{"User<br/>Checkpoint"}
    D_UC -->|Approve| R
    D_UC -->|Reject / Context| D

    R["REQUIREMENTS + UAT — multi-AI executors"]
    R --> R_VAL{"Adversarial<br/>validation<br/>6 backpressure gates"}
    R_VAL -->|fail, retries left| R
    R_VAL -->|pass / exhausted| R_UC{"User<br/>Checkpoint"}
    R_UC -->|Approve| DC
    R_UC -->|Reject / Context| R

    DC["DECOMPOSE — multi-AI executors"]
    DC --> DC_VAL{"Adversarial<br/>validation"}
    DC_VAL -->|fail, retries left| DC
    DC_VAL -->|pass / exhausted| DC_UC{"User<br/>Checkpoint"}
    DC_UC -->|Approve| BUILD
    DC_UC -->|Reject / Context| DC

    BUILD["BUILD — per-unit fresh context + implement"]
    BUILD --> BP{"Backpressure<br/>test, typecheck, lint"}
    BP -->|fail, attempts left| BUILD
    BP -->|pass| MORE{"More<br/>units?"}
    MORE -->|yes| BUILD
    MORE -->|all done| CR

    CR["CODE REVIEW — multi-AI AC tracing"]
    CR -->|approved| UAT
    CR -->|needs_changes| BUILD
    CR -->|rejected| STOP([Escalate to User])

    UAT["UAT — Playwright + full backpressure"]
    UAT -->|all pass| DONE([Done])
    UAT -->|any fail| BUILD
```

### Inner Loop (BUILD -> CODE REVIEW)

Per unit of work:
1. Read unit plan file from disk (fresh context)
2. Dispatch single implementer executor
3. Orchestrator independently runs backpressure (tests, types, lint)
4. If pass: mark done, next unit
5. If fail: append failure details, retry with fresh context (up to `max_build_attempts`)

### Review Gate (CODE REVIEW)

Multi-executor dispatch:
- Each reviewer independently traces ACs to code (file:line evidence)
- Orchestrator synthesizes findings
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

| Status | Current Stage | Allowed Skill | Allowed `--stage-type` |
|--------|--------------|---------------|----------------------|
| `discover` | Discovery | `dev-buddy-discover` | `discovery` |
| `requirements` | Requirements + UAT | `dev-buddy-requirements` | `ralph-requirements` |
| `decompose` | Decomposition | `dev-buddy-decompose` | `decomposition` |
| `build` | Build | `dev-buddy-build` | `ralph-build` |
| `review` | Code Review | `dev-buddy-code-review` | `ralph-code-review` |
| `uat` | UAT | `dev-buddy-uat` | `ralph-uat` |
| `done` | Complete | (none — stage skills blocked) | (none) |

Skills always allowed regardless of status: `dev-buddy-ralph`, `dev-buddy-chatroom`, `dev-buddy-once`, `dev-buddy-config`.

## User Checkpoints

The Ralph loop pauses for user approval at three points:

- **After discovery** — Findings are printed into the session. User approves, rejects, or provides additional context.
- **After requirements** — All ACs and UAT scenarios are printed into the session. User approves, rejects, or provides additional context. If rejected, the stage re-runs with feedback and re-presents the complete revised set.
- **After decompose** — User reviews the unit breakdown and approves before implementation begins.

Each user checkpoint offers three options: **Approve**, **Reject**, or **I have additional context**.

The orchestrator also escalates to the user when:
- `max_build_attempts` or `max_outer_iterations` is exhausted
- Code review verdict is **rejected**

## Enforcement Stack

| Layer | Catches | Mechanism |
|-------|---------|-----------|
| Unit plan prompt | Intent drift | Implementer reads from disk, follows exactly |
| Mechanical backpressure | Compilation, type, lint errors | Orchestrator runs tests/typecheck/lint after each unit |
| Orchestrator verify | Subagent false self-reports | Orchestrator independently confirms backpressure results |
| Code review (multi-AI) | Semantic drift, integration gaps | Multiple reviewers trace ACs to file:line evidence |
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

### 1. Load Config

Each skill reads `~/.vcp/dev-buddy.json` (v5 format) to determine which executors to use for its stage.

### 2. Resolve Executors

Each executor is a combination of role prompt + AI preset + model. The stage definition is composed with the role prompt at dispatch time.

### 3. Dispatch

- **Subscription:** `Task(subagent_type: "general-purpose", model, prompt)` with stage definition + role prompt composed
- **API:** `api-task-runner.ts` subprocess with `--stage-type`, `--system-prompt <role-name>`, `--allowed-tools`
- **CLI:** `one-shot-runner.ts` subprocess with CLI tool command

### 4. Stage Gate Enforcement

Three hooks enforce pipeline integrity:
- **`ralph-stage-gate.ts`** (PreToolUse on Skill|Bash) — blocks out-of-sequence stage invocations by checking the master plan's **Status:** field. Also runs precondition checks (e.g., decompose requires ACs and UATs to exist).
- **`dispatch-gate.ts`** (PreToolUse on Edit|Write) — blocks modifications to checkpoint-stage plan files unless executor dispatch proof exists.
- **`uat-completion-gate.ts`** (PreToolUse on Edit|Write) — blocks `uat→done` status transitions unless all UAT scenarios show PASS.

See [[Hooks Reference]] for details.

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
