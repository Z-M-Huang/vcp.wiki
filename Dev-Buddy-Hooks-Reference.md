# Dev Buddy Hooks Reference

Dev Buddy uses two hooks for pipeline enforcement. Unlike VCP's security gate (which blocks dangerous code patterns), these hooks provide pipeline-specific guidance and review validation.

## guidance-hook.ts

| Property | Value |
|----------|-------|
| **File** | `hooks/guidance-hook.ts` |
| **Event** | `UserPromptSubmit` |
| **Behavior** | Advisory (never blocks) |
| **Exit code** | Always 0 |

### Purpose

Detects the current pipeline phase by reading artifact files from `.vcp/task/` and injects advisory guidance into the AI's context. This helps the orchestrator stay on track without requiring it to memorize phase-specific instructions.

### Phase Detection

The hook determines the current phase by checking which `.vcp/task/*.json` files exist:

- No `pipeline-tasks.json` → no pipeline active, no guidance
- Has `pipeline-tasks.json` → reads `resolved_config` to determine stage types and count
- Checks which output files exist to determine which phases are complete
- For bug-fix pipelines: detects RCA progress by checking how many `rca-*.json` files exist

### Guidance Output

Emits system messages via JSON to stdout. Guidance includes:
- Current phase name and description
- Acceptance criteria count reminders (when `user-story/` directory exists)
- Phase-specific reminders (e.g., "don't skip plan review", "verify all ACs")

### Key Design Choices

- **No state tracking** — phase is implicit from which artifact files exist (stateless)
- **Fails open** — always exits 0, never blocks the pipeline
- **Reads `resolved_config`** — derives phase information from the pipeline-tasks.json snapshot, not from `~/.vcp/dev-buddy.json`

---

## review-validator.ts

| Property | Value |
|----------|-------|
| **File** | `hooks/review-validator.ts` |
| **Event** | `SubagentStop` |
| **Behavior** | Enforcement (can block) |
| **Exit code** | 0 (allow) or returns `{"decision": "block", "reason": "..."}` |

### Purpose

Validates reviewer outputs when agents finish their tasks. Ensures reviews are thorough and actually verify all acceptance criteria before approving.

### What It Validates

The hook runs when any of these agent types complete: `plan-reviewer`, `code-reviewer`, `phased-reviewer`, `cli-executor`.

**For plan reviews (`plan-review-{provider}-{model}-{N}-v{V}.json`):**
- Review must contain a `status` field
- Review must contain `requirements_coverage` mapping
- If status is `approved`, the requirements coverage must not have missing items

**For code reviews (`code-review-{provider}-{model}-{N}-v{V}.json`):**
- Review must contain a `status` field
- Review must contain `acceptance_criteria_verification`
- All acceptance criteria from `user-story/acceptance-criteria.json` must be verified
- If status is `approved`, no ACs can be missing or marked as unimplemented
- Blocks reviews that approve with unverified acceptance criteria

**For phased reviews (`phased-review-{provider}-{model}-step-{N}-v{V}.json`):**
- Review must be valid JSON with a `status` field and `issues` array
- Missing phased-review output files are blocked
- Does NOT require acceptance criteria verification (lighter validation than full code reviews)

**For CLI executor reviews:**
- Verifies the CLI script was actually executed (transcript inspection)
- Validates the output file was written with expected fields

### Blocking Rules

Returns `{"decision": "block", "reason": "..."}` when:
- A review approves but has unverified acceptance criteria
- A review is missing required fields (status, coverage/verification)
- A CLI review output file is missing or malformed

### Derived File Lists

The hook derives the list of expected review files **dynamically** from `resolved_config` in `pipeline-tasks.json`. It reads the stage types and indices to know which `plan-review-{provider}-{model}-{N}-v{V}.json` and `code-review-{provider}-{model}-{N}-v{V}.json` files to expect.

### Re-Review Limit

Maximum 10 re-reviews per reviewer before escalating to the user. This prevents infinite review loops when a reviewer consistently requests changes.
