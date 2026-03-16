# How Configuration Works

What each configuration field does, and how it changes the behavior of scans and pipelines.

## VCP Configuration Flow

```
.vcp/config.json
    |
    +-- scopes ──────────> Which standards are loaded
    +-- compliance ──────> Additional compliance standards
    +-- severity ────────> Which findings are reported
    +-- ignore ──────────> What gets suppressed (3 levels)
    +-- exclude ─────────> Which file paths are skipped
    +-- frameworks ──────> Package ecosystem for dependency checks
    +-- pluginRoot ──────> Where shared TypeScript modules live
```

### Scopes: What Gets Checked

Scopes control which standards are loaded when skills run.

```
scopes.web-backend = true
    → loads: web-backend-security, web-backend-structure,
             web-backend-data-access, web-backend-api-design,
             web-backend-realtime, web-backend-caching
    → adds: ~35 additional rules to every scan
```

**Core standards are always loaded regardless of scopes.** These include security, architecture, code quality, error handling, testing, dependency management, and root cause analysis (~50 rules).

| Scopes enabled | Approximate rules checked |
|---------------|--------------------------|
| None (core only) | ~50 rules |
| + web-backend | ~85 rules |
| + web-frontend | ~70 rules (core + frontend) |
| + web-backend + web-frontend | ~105 rules |
| All scopes + all compliance | ~150+ rules |

More rules means more findings. Start with only the scopes that apply to your project.

### Severity: What Gets Reported

The severity threshold is a filter on scan results. Findings below the threshold are dropped.

```
severity: "high"
    → /vcp-audit reports: critical + high findings
    → /vcp-pre-commit-review: only blocks on critical + high
    → /vcp-audit quick: only checks critical + high rules
    → medium and low findings: silently excluded
```

| Threshold | Findings shown | Best for |
|-----------|---------------|----------|
| `critical` | Only critical | Legacy codebases — focus on the worst issues first |
| `high` | Critical + high | Established projects — catch important issues without noise |
| `medium` (default) | Critical + high + medium | Most projects — good balance |
| `low` | Everything | New projects — maximum coverage from the start |

**The security gate (real-time blocking) ignores severity.** It always blocks all matched patterns regardless of your threshold. Severity only affects skill-based scanning.

### Compliance: Additional Standards

Each compliance framework adds one standard with regulation-specific rules.

```
compliance: ["gdpr"]
    → loads: compliance-gdpr standard
    → adds: data deletion, retention, consent, PII handling rules
    → /vcp-audit compliance gdpr: runs targeted compliance audit
```

| Framework | Standard added | Rule focus |
|-----------|---------------|------------|
| `gdpr` | compliance-gdpr | Data deletion, retention periods, consent management, PII handling |
| `pci-dss` | compliance-pci-dss | Card tokenization, masking, CDE isolation, encryption |
| `hipaa` | compliance-hipaa | PHI encryption, audit logging, minimum necessary principle |

Only add compliance frameworks that legally apply to your project. They add a lot of rules and will produce irrelevant findings if the regulation doesn't apply.

### Ignore: What Gets Suppressed

The ignore array works at three levels, depending on the entry format:

```
ignore: ["core-architecture"]
    → Level 1 (standard-level): Entire standard removed from applicable list
    → Effect: Zero rules from core-architecture are ever loaded
    → Where: resolve-config.ts, before any skill fetches standards

ignore: ["core-security/rule-3"]
    → Level 2 (rule-level): Specific rule filtered after standard loads
    → Effect: core-security loads, but rule 3 is excluded from results
    → Where: Skills and vcp-context-core.ts, after rules are extracted

ignore: ["CWE-798"]
    → Level 3 (CWE-level): Security gate pattern disabled
    → Effect: Real-time blocking for hardcoded secrets is turned off
    → Where: security-gate.ts, at pattern matching time
```

**Global + project ignore lists are merged (union).** If the global config ignores `CWE-117` and the project ignores `core-architecture`, both are suppressed.

**Security warning:** Ignoring security-tagged standards or CWEs triggers a warning in skills:
> WARNING: Critical security findings suppressed by ignore config.

### Exclude: Path Filtering

Exclude patterns tell skills which files to skip.

```
exclude: ["dist/**", "migrations/**"]
    → /vcp-audit: skips files in dist/ and migrations/
    → /vcp-pre-commit-review: skips changed files in those dirs
    → /vcp-coverage-gaps: skips source files in those dirs
```

`node_modules/**` and `.git/**` are always excluded, even if not listed.

### Frameworks: Dependency Checks

The `frameworks` array tells `/vcp-dependency-check` which package ecosystem to inspect.

```
frameworks: ["react", "express", "postgresql"]
    → /vcp-dependency-check: looks for package.json + lockfile
    → Checks npm registry for package existence
    → Flags typosquatting candidates against npm package names
```

This field is informational for most skills — only `/vcp-dependency-check` uses it to determine which ecosystem to scan.

---

## Dev Buddy Configuration Flow

Dev Buddy uses an **executor-based architecture**: Stage Definitions + Role Prompts + Presets = Executors, assigned to Stages. Stage definitions are the 6 fixed pipeline phases; role prompts define the agent's persona. Each stage skill dispatches its executors directly — there is no central orchestrator.

```
~/.vcp/ai-presets.json          → Defines available AI providers
~/.vcp/dev-buddy.json           → Defines pipeline stage sequence
~/.vcp/dev-buddy-chatroom.json  → Defines chatroom participants
```

### Preset Type: How Stages Execute

The preset type controls how each pipeline stage runs:

```
Subscription preset ("anthropic-subscription")
    → Stage runs via: Claude Code Task tool (in-process subagent)
    → Cost: Your existing Claude Code subscription
    → Models available: sonnet, opus, haiku
    → Speed: Fast (no subprocess overhead)
    → Timeout: Managed by Claude Code itself

API preset ("openrouter")
    → Stage runs via: api-task-runner.ts (spawned subprocess)
    → Cost: API credits per token
    → Models available: Whatever the preset's models[] lists
    → Speed: Depends on provider latency
    → Timeout: Configurable via timeout_ms (default 5 min)

CLI preset ("codex-cli")
    → Stage runs via: CLI tool execution (spawned process)
    → Cost: Depends on the CLI tool (e.g., Codex uses OpenAI credits)
    → Models available: Whatever the preset's models[] lists
    → Speed: Variable (CLI overhead + model time)
    → Timeout: Configurable via timeout_ms (default 20 min)
```

### Model Selection: Quality vs Speed vs Cost

Model choice is a tradeoff between quality, speed, and cost:

| Model | Strengths | Best for |
|-------|-----------|----------|
| `opus` | Deepest analysis, best at complex reasoning | Requirements gathering, planning, final reviews |
| `sonnet` | Fast, good quality, lower cost | Implementation, early reviews, phased reviews |
| `haiku` | Fastest, lowest cost | Quick tasks, simple reviews (rarely used in pipelines) |

Use `opus` where depth matters (requirements, planning) and `sonnet` where speed matters (implementation, iterative reviews).

For API presets, the model name must exactly match what the provider expects (case-sensitive) and can only contain letters, numbers, dots, underscores, and hyphens (no slashes). For example, `claude-sonnet-4-5-20250514` or `MiniMax-M2.5`.

### Pipeline Stage Ordering: What Runs When

Stages execute in the order they appear in the config array. Each stage becomes a task with `blockedBy` pointing to the previous task.

```json
"feature_pipeline": [
  { "type": "requirements" },    ← T1: runs first
  { "type": "planning" },        ← T2: blocked by T1
  { "type": "plan-review" },     ← T3: blocked by T2
  { "type": "plan-review" },     ← T4: blocked by T3
  { "type": "implementation" },  ← T5: blocked by T4
  { "type": "code-review" },     ← T6: blocked by T5
  { "type": "code-review" }      ← T7: blocked by T6
]
```

**Adding more review stages** = more review passes = higher confidence but longer pipeline time.

**Parallel stages:** Stages marked `"parallel": true` that are adjacent form a parallel group. They run simultaneously, and the next non-parallel stage waits for all of them:

```json
{ "type": "plan-review", "parallel": true },   ← runs simultaneously
{ "type": "plan-review", "parallel": true },   ← runs simultaneously
{ "type": "plan-review" },                     ← waits for both above
```

### max_iterations: When the Pipeline Stops Retrying

When a reviewer returns `needs_changes`, the stage skill creates fix + re-review tasks. `max_iterations` caps the total re-review cycles across all stages.

```
max_iterations: 10 (default)
    → After 10 total re-reviews, the pipeline stops and asks you to intervene
    → Counter spans ALL stages (not per-stage)

max_iterations: 3
    → More aggressive — escalates to you faster
    → Good for: quick iterations where you'd rather fix manually

max_iterations: 20
    → More patient — lets the AI iterate longer
    → Good for: autonomous workflows with multiple providers
```

### phased_reviews: Granular Implementation Verification

When `phased_reviews` is set on an implementation stage, the implementer works **step by step** instead of all at once:

```
Without phased_reviews:
    Implement ALL steps → Final code review catches all issues at once

With phased_reviews:
    Implement step 1 → Review step 1 → Implement step 2 → Review step 2 → ...
    → Issues caught close to where introduced
    → Fixes only affect one step, not the whole implementation
```

### review_interval: Batching Phased Reviews

Controls how many steps are implemented before a phased review triggers:

```
review_interval: 1 (default)
    → Review after every step (maximum granularity)
    → 11-step plan = 11 review rounds
    → Best for: critical code, security-sensitive changes

review_interval: 3
    → Review after every 3 steps
    → 11-step plan = 4 review rounds (batches of 3, 3, 3, 2)
    → Best for: large plans where per-step reviews are too slow

review_interval: 5
    → Review after every 5 steps
    → Best for: straightforward implementations with lower risk
```

### review_gate: User Approval Checkpoints

When `review_gate: true` on a `requirements` or `planning` stage, the pipeline pauses after that stage and presents the output for your approval. You either approve (pipeline continues) or reject (pipeline stops).

`review_gate` is only valid on `requirements` and `planning` stages.

```
review_gate on requirements:
    → After user story is written, pipeline pauses
    → You review and approve/reject before planning starts
    → Prevents wasted effort if requirements are wrong

review_gate on planning:
    → After plan is written, pipeline pauses
    → You review and approve/reject before reviews start
    → Catch architectural issues before reviewers process the plan
```

### rca_review_gate: Bug-Fix Diagnosis Approval

When `rca_review_gate: true` (pipeline-level setting), the bug-fix pipeline pauses after all RCA stages complete and the stage skill consolidates findings. You review the diagnosis and approve before the fix begins.

### team_name_pattern: Pipeline Team Naming

Controls the team name used for task tracking. Default: `"pipeline-{BASENAME}-{HASH}"`.

- `{BASENAME}` — project directory name
- `{HASH}` — short hash for uniqueness

### Stage Constraints

Not all stage options work on every stage type:

| Option | Valid on |
|--------|---------|
| `parallel` | `plan-review`, `code-review`, `rca` |
| `review_gate` | `requirements`, `planning` |
| `phased_reviews` | `implementation` only (max 10 reviewers) |

### Chatroom: max_rounds and Participants

```
max_rounds: 3 (default)
    → Up to 3 deliberation rounds seeking consensus
    → More rounds = more chance of convergence, but slower

participants: [{ preset: "minimax", model: "MiniMax-M2.5" }]
    → Each participant receives the topic in parallel
    → Claude always participates (built-in, not in this array)
    → More participants = more diverse perspectives, but higher cost
    → CLI presets require one_shot_args_template to be configured
```

---

## How VCP + Dev Buddy Interact

When both plugins are installed:

```
VCP .vcp/config.json exists + valid pluginRoot
    → Dev Buddy's requirements gathering:
       Security Analyst receives VCP rule context
       → analysis-security.json includes vcp_standards_referenced
       → user-story/manifest.json preserves VCP traceability
    → Dev Buddy's code reviews:
       Reviewers are VCP-aware (if context was injected)
```

Without VCP, Dev Buddy falls back to generic OWASP analysis. The pipeline still works, it just won't reference VCP-specific rules.

---

## See Also

- [[Configuration]] — Full VCP config schema reference
- [[Dev Buddy Configuration|Dev-Buddy-Configuration]] — Full Dev Buddy config schema reference
- [[Configuration Recipes]] — Ready-to-use configs for common scenarios
- [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets]] — Preset type details
