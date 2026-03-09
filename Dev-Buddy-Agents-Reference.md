# Agents Reference

Dev Buddy uses 8 specialized agent types across its pipelines. Model selection is controlled by the orchestrator via the Task tool, not hardcoded in agent definitions.

## Summary

| Agent | Role | Models | Used In |
|-------|------|--------|---------|
| **requirements-gatherer** | Business Analyst + Product Manager hybrid | opus | Feature pipeline |
| **planner** | Architect + Fullstack Developer hybrid | opus | Feature pipeline |
| **plan-reviewer** | Architect + Security + QA hybrid | sonnet, opus | Feature, Bug-fix |
| **implementer** | Fullstack + TDD + Quality hybrid | sonnet | Feature, Bug-fix |
| **code-reviewer** | Security + Performance + QA hybrid | sonnet, opus | Feature, Bug-fix |
| **phased-reviewer** | Lightweight per-step reviewer | sonnet | Feature, Bug-fix (phased) |
| **root-cause-analyst** | Debugging + fault isolation | sonnet, opus | Bug-fix only |
| **cli-executor** | CLI tool wrapper | external | Feature, Bug-fix |

---

## requirements-gatherer

**Purpose:** Gathers and synthesizes requirements into a structured user story.

**Tools:** Read, Write, Glob, Grep, Bash, LSP, AskUserQuestion

**Used in:** Feature pipeline (requirements phase)

**Key behaviors:**
- Operates in **synthesis mode** — reads analysis files from specialist teammates (`.vcp/task/analysis-*.json`)
- **Synthesis prompt context:** Receives the user's feature description (`FEATURE REQUEST:`), the approved specialists list, and a Q&A transcript of questions already answered during specialist exploration (so it can avoid re-asking)
- **Synthesis pre-check (defense-in-depth):** Before reading files, verifies the orchestrator's `APPROVED SPECIALISTS` list is present in its prompt, checks that each approved specialist has a corresponding valid analysis file, and stops if any expected file is missing without approved partial data
- Validates scope with the user via `AskUserQuestion`
- Gets explicit user approval before writing the final user story
- Produces `user-story/` multi-file directory (`manifest.json`, `meta.json`, `requirements.json`, `acceptance-criteria.json`, `scope.json`, `test-criteria.json`)

---

## planner

**Purpose:** Creates detailed implementation plans from user stories.

**Tools:** Read, Write, Edit, Glob, Grep, LSP

**Used in:** Feature pipeline (planning phase)

**Key behaviors:**
- Reads `user-story/` directory and explores the codebase
- Produces `plan/` multi-file directory (`manifest.json`, `meta.json`, `steps/`, `test-plan.json`, `risk-assessment.json`, `dependencies.json`, `files.json`)
- Includes a completion promise (`<promise>IMPLEMENTATION_COMPLETE</promise>`)
- Maps each acceptance criterion to specific implementation steps

---

## plan-reviewer

**Purpose:** Reviews plans for completeness, feasibility, security, and over-engineering.

**Tools:** Read, Write, Glob, Grep, LSP

**Used in:** Feature pipeline (plan review), Bug-fix pipeline (RCA + plan validation)

**Review criteria:**
- Completeness — are all requirements covered?
- Feasibility — can this be implemented as described?
- Technical approach — is the approach sound?
- Security — are OWASP Top 10 considerations addressed?
- Over-engineering — is the approach too complex for the problem?

**Decision rules:**
- Any `error` concern → `needs_changes`
- 2+ `warning` concerns → `needs_changes`
- Only `suggestion` concerns → `approved`

**Output format:** `plan-review-{provider}-{model}-{N}-v{V}.json` with status, summary, concerns, and requirements coverage mapping.

---

## implementer

**Purpose:** Implements features or bug fixes based on the approved plan.

**Tools:** Read, Write, Edit, Glob, Grep, Bash, LSP, TaskCreate, TaskUpdate, TaskList

**Used in:** Feature pipeline (implementation), Bug-fix pipeline (implementation)

**Key behaviors:**
- Reads `user-story/` and `plan/` directories (with fallback to legacy `user-story.json` / `plan-refined.json`)
- Writes actual code changes
- Can be resumed with preserved context for iterative fixes
- For bug fixes: applies the smallest possible change addressing the root cause
- Produces `impl-result.json` with status and changed files list

---

## code-reviewer

**Purpose:** Reviews code against security standards, quality checklist, and acceptance criteria.

**Tools:** Read, Write, Glob, Grep, Bash, LSP

**Used in:** Feature pipeline (code review), Bug-fix pipeline (code review)

**Review checklist (12 categories):**

| Category | Severity |
|----------|----------|
| Security (OWASP Top 10) | error |
| Error handling | error/warning |
| Resource management | error/warning |
| Configuration | error/warning |
| Code quality | warning/suggestion |
| Concurrency | error/warning |
| Logging | error/warning |
| Dependencies | warning |
| API design | warning/suggestion |
| Backward compatibility | warning |
| Testing | warning/suggestion |
| Over-engineering | warning |

**Decision rules:**
- Any `error` → `needs_changes`
- 2+ `warning` → `needs_changes`
- Only `suggestion` → `approved`

**Required:** All reviews must verify every acceptance criterion from `user-story/acceptance-criteria.json` (or legacy `user-story.json`). The `SubagentStop` hook enforces this — reviews that skip AC verification are blocked.

**Output format:** `code-review-{provider}-{model}-{N}-v{V}.json` with status, checklist results, issues, and acceptance criteria verification details.

---

## phased-reviewer

**Purpose:** Lightweight per-step code reviewer for incremental quality validation during phased implementation.

**Tools:** Read, Write, Glob, Grep, Bash

**Used in:** Feature pipeline (phased implementation), Bug-fix pipeline (phased implementation)

**Key behaviors:**
- Reviews **one or more plan steps** per batch, depending on `review_interval` (default 1 = every step)
- Reads plan step files and corresponding impl-step outputs for the batch
- Produces a verdict: `approved` or `needs_changes` with specific issues
- Runs before the next batch begins — defects are caught close to where they are introduced
- Multiple phased reviewers can run in parallel (when configured with `parallel: true`)

**Output format:** `phased-reviews/phased-review-{provider}-{model}-step-{N}-v{V}.json` with status, issues, and summary.

See [[Phased Reviews|Dev-Buddy-Phased-Reviews]] for the full workflow.

---

## root-cause-analyst

**Purpose:** Autonomously diagnoses bugs through systematic fault isolation.

**Tools:** Read, Write, Glob, Grep, Bash, LSP (no Edit — read-only)

**Used in:** Bug-fix pipeline (RCA phase)

**Key characteristics:**
- **Autonomous** — no user interaction, no `AskUserQuestion`
- **Read-only** — cannot edit source files, only writes diagnostic output
- **Evidence-based** — requires code evidence for root cause, reports confidence level
- **Dual perspective** — multiple instances (e.g., Sonnet + Opus) run sequentially for independent diagnoses

**5-phase process:**
1. **Understand** — Read bug description and related code
2. **Reproduce** — Identify reproduction steps
3. **Localize** — Narrow down to the specific code location
4. **Root Cause** — Identify the underlying cause
5. **Document** — Write structured diagnostic output

**Output format:** `rca-{provider}-{model}-{N}-v{V}.json` with root cause summary, root file/line, confidence, category, impact analysis, fix constraints, and recommended approach.

---

## cli-executor

**Purpose:** Thin wrapper that invokes external CLI tools (e.g., Codex) for reviews.

**Tools:** Read, Bash, Glob

**Used in:** Feature pipeline (CLI review stages), Bug-fix pipeline (CLI review stages)

**Key behaviors:**
- Runs `cli-executor.ts` with `--preset`, `--model`, and `--output-file` flags
- **Preset names are case-sensitive and must match exactly** — e.g., `"Codex CLI"` (not `"codex-cli"`). The script does a direct key lookup in `~/.vcp/ai-presets.json` with no normalization
- The preset's `args_template` is substituted with runtime values
- Does NOT receive the `model` parameter via the Task tool — model is passed to the CLI tool via command flags
- Has a configurable timeout (default 20 minutes)
