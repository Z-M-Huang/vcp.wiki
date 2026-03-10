# Running Your First Pipeline

What happens at each stage of a Dev Buddy pipeline, and how to interact with it.

## Before You Start

Make sure you're in your project directory (the one with your source code). Dev Buddy creates a `.vcp/task/` directory here during pipeline execution to store artifacts.

**Recommended:** Set the environment variable for team-based requirements:

```bash
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```

## Starting a Feature Pipeline

```
/dev-buddy-feature-implement Add user authentication with email/password login and JWT tokens
```

Describe what you want in plain language. More detail up front means fewer clarifying questions later.

---

## What You'll See: Stage by Stage

### Stage 1: Pipeline Initialization

The orchestrator runs automatically before any agent work:

1. **Checks for existing pipeline** — If a previous pipeline run exists (`.vcp/task/pipeline-tasks.json`), it detects whether to resume or start fresh
2. **Cleans up** — Removes old `.vcp/task/` artifacts if starting fresh
3. **Loads config** — Reads `~/.vcp/dev-buddy.json` for stage definitions
4. **Creates the pipeline team** — Sets up a named team for task tracking
5. **Creates tasks** — One task per stage, with `blockedBy` dependencies

You'll see task creation progress in the output. This takes a few seconds.

### Stage 2: Requirements Gathering (Feature Pipeline)

**With team mode enabled** (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`):

Five specialist teammates are spawned in parallel:

| Specialist | What they explore |
|-----------|------------------|
| Technical Analyst | Existing code patterns, constraints, dependencies |
| UX/Domain Analyst | User workflows, edge cases, accessibility |
| Security Analyst | Threat model, OWASP relevance, VCP standards (if VCP installed) |
| Performance Analyst | Load impact, scalability, bottlenecks |
| Architecture Analyst | Design patterns, SOLID principles, code organization |

**What you'll see:** Specialists explore your codebase silently. If they have questions, you'll be asked:

> [Security Analyst asks] What authentication framework are you currently using, if any?

Answer questions as they come. Your answers are relayed back to the specialist and recorded in a Q&A transcript.

**When specialists finish:** A requirements-gatherer synthesizes all analysis files into a `user-story/` directory with:
- `manifest.json` — Index of all sections
- `requirements.json` — Functional and non-functional requirements
- `acceptance-criteria.json` — Specific, testable acceptance criteria
- `scope.json` — What's in and out of scope

**Without team mode:** A single requirements-gatherer agent handles everything directly. Still interactive — it asks you clarifying questions.

### Stage 3: Planning (Feature Pipeline)

A planner agent reads the user story and produces a detailed implementation plan:
- Step-by-step instructions (one file per step in `plan/steps/`)
- Test plan
- Risk assessment
- File dependency analysis

**This stage is semi-interactive.** The planner may ask you about technical preferences (e.g., "Should we use bcrypt or argon2 for password hashing?").

**If `review_gate: true` is set:** The pipeline pauses here and presents the plan for your approval. You can approve or reject. Rejection stops the pipeline.

### Stage 4: Plan Reviews

Plan reviewers verify the plan against the user story's acceptance criteria. Each reviewer reads the full plan and produces a verdict:

| Verdict | What happens next |
|---------|------------------|
| `approved` | Next reviewer runs (or implementation begins if last reviewer) |
| `needs_changes` | Fix task created → planner revises → same reviewer re-reviews |
| `needs_clarification` | Pipeline asks you the reviewer's question |
| `rejected` | Pipeline stops and asks you to decide |

**Parallel reviews:** If stages are marked `parallel: true`, adjacent parallel reviewers run simultaneously. The next non-parallel stage waits for all to finish.

**Fix cycles:** If a reviewer requests changes, you'll see the orchestrator create a fix task. The planner revises the plan, then the same reviewer (not the next one) re-reviews. After `max_iterations` total re-reviews, the pipeline escalates to you.

### Stage 5: Implementation

An implementer agent writes the actual code based on the approved plan.

**Without phased reviews:** The implementer works through all plan steps and produces `impl-result.json`.

**With phased reviews:** The implementer works step by step:
1. Implements step 1
2. Phased reviewer(s) check step 1
3. If approved → implements step 2
4. If needs_changes → fixes step 1 → re-review → then step 2
5. Continues until all steps are done

You'll see progress updates as each step completes.

### Stage 6: Code Reviews

Code reviewers verify the implementation against the user story's acceptance criteria. Each reviewer checks:

- OWASP Top 10 security checklist
- Error handling and resource management
- Code quality and concurrency safety
- Every acceptance criterion from the user story

**Verdicts work the same as plan reviews.** `approved` proceeds to the next reviewer. `needs_changes` creates a fix + re-review cycle.

### Stage 7: Completion

When all reviews approve:
1. The orchestrator reports results to you
2. The pipeline team is deleted (cleans up task state)
3. Artifacts remain in `.vcp/task/` for reference

---

## Starting a Bug-Fix Pipeline

```
/dev-buddy-bug-fix Login fails with 500 error when email contains a plus sign
```

Describe expected vs. actual behavior. Include repro steps if you have them.

### Bug-Fix Stages

| Stage | What happens |
|-------|-------------|
| **RCA (1-N)** | Root-cause-analyst agents independently diagnose the bug. Each is autonomous (no user interaction) and read-only (can't modify source files). |
| **Consolidation** | The orchestrator compares RCA results. If they agree, it uses the shared diagnosis. **If they disagree, it asks you** which diagnosis is correct. |
| **Plan Review** | Optional validation of the diagnosis and fix plan. |
| **Implementation** | Implementer applies the **smallest possible fix**. No refactoring, no cleanup. |
| **Code Reviews** | Reviewers verify the fix against 4 fixed acceptance criteria: bug resolved, regression test added, no broken tests, root cause addressed. |

**If `rca_review_gate: true`:** The pipeline pauses after consolidation for you to approve the diagnosis before the fix begins.

---

## Interacting with the Pipeline

### When the Pipeline Asks a Question

Questions come via `AskUserQuestion`. Answer directly in the conversation and the pipeline resumes.

Common questions:
- Specialist clarifications ("What auth library do you use?")
- RCA disagreements ("Analyst 1 says X, Analyst 2 says Y — which is correct?")
- Scope decisions ("Should the login page also handle OAuth?")

### When a Review Fails

When a reviewer returns `needs_changes`, the pipeline automatically:
1. Creates a fix task
2. The implementer/planner addresses the issues
3. The same reviewer re-reviews

You don't need to do anything unless `max_iterations` is reached, at which point the pipeline asks you to intervene.

### When the Pipeline Escalates

The pipeline escalates to you when:
- `max_iterations` re-reviews are exhausted
- A CLI reviewer (e.g., Codex) rejects the code
- Implementation fails
- RCA analysts disagree (bug-fix only)

At escalation, you'll be asked what to do: fix manually, provide guidance, or abort.

### Sending a Message Mid-Pipeline

If you type a message while the pipeline is running, the pipeline stops and responds to you first. It does not auto-resume — you need to tell it to continue. User messages always take priority.

---

## Resuming an Interrupted Pipeline

If your session disconnects or you need to restart Claude Code mid-pipeline:

1. Start a new session in the same project directory
2. Run the same pipeline command:
   ```
   /dev-buddy-feature-implement Add user authentication with email/password login
   ```
3. The orchestrator detects existing `.vcp/task/pipeline-tasks.json`
4. It verifies the config hasn't changed (via `config_hash`)
5. Completed stages are skipped; the pipeline resumes from where it left off

**Config drift:** If you changed `~/.vcp/dev-buddy.json` between runs, the orchestrator detects the hash mismatch and asks whether to continue with the old config or restart fresh.

---

## Resetting a Pipeline

If a pipeline is stuck or you want to start over:

```bash
bun "${CLAUDE_PLUGIN_ROOT}/scripts/orchestrator.ts" reset --cwd "${CLAUDE_PROJECT_DIR}"
```

This clears `.vcp/task/` artifacts and pipeline team state. Then start a new pipeline run.

Or simply delete the `.vcp/task/` directory manually and run the pipeline command again.

---

## Reading Pipeline Artifacts

All pipeline artifacts live in `.vcp/task/`. You can read them to understand pipeline state:

| File | What it tells you |
|------|------------------|
| `pipeline-tasks.json` | Pipeline type, team name, config snapshot, task IDs, step progress |
| `user-story/manifest.json` | Requirements complete? Check `ac_count` and `approved_by` |
| `plan/manifest.json` | Plan complete? Check `step_count` and `completion_promise` |
| `plan-review-*-v{V}.json` | Review verdict — `status` field: approved/needs_changes/rejected |
| `impl-result.json` | Implementation status, changed files, test results |
| `code-review-*-v{V}.json` | Review verdict, checklist results, AC verification |
| `rca-*-v{V}.json` | Root cause analysis: `root_cause.summary`, `confidence`, `root_file` |

**Version numbers:** `v1` is the first attempt, `v2` is after a fix cycle, etc. All versions are preserved (append-only).

---

## Tips

1. **Be specific in your description** — "Add login page" is vague. "Add login page with email/password, JWT tokens, and rate limiting after 5 failed attempts" gives specialists much more to work with.

2. **Answer specialist questions promptly** — They're exploring your codebase and need context you have but the code doesn't show.

3. **Use `review_gate: true`** on planning for large features — Catch architectural issues before the pipeline invests in implementation.

4. **Check `.vcp/task/` if confused** — The artifact files are the source of truth for pipeline state.

5. **Add `.vcp/task/` to `.gitignore`** — Pipeline artifacts are ephemeral and shouldn't be committed.

---

## See Also

- [[Dev Buddy Quick Start|Dev-Buddy-Quick-Start]] — Installation and overview
- [[Feature Pipeline|Dev-Buddy-Feature-Pipeline]] — Detailed feature pipeline mechanics
- [[Bug Fix Pipeline|Dev-Buddy-Bug-Fix-Pipeline]] — Detailed bug-fix pipeline mechanics
- [[Troubleshooting]] — Common errors and fixes
