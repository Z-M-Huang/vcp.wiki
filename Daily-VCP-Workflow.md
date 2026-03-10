# Daily VCP Workflow

When to use each VCP skill during normal development.

## The Short Version

```
Session start     →  (automatic) context injection
While coding      →  (automatic) security gate blocks dangerous patterns
While coding      →  (automatic) test quality warnings on mock-heavy tests
Long session      →  /vcp-context to refresh rules
Before commit     →  /vcp-pre-commit-review for PASS/BLOCK verdict
Periodic review   →  /vcp-audit src/ for comprehensive scan
Test quality      →  /vcp-review-tests + /vcp-coverage-gaps
Bug fixing        →  /vcp-root-cause-check before patching
New dependencies  →  /vcp-dependency-check
```

---

## Session Start: Automatic Context Injection

When you start a new Claude Code session in a project with VCP installed, the `SessionStart` hook (`security-context.ts`) automatically injects VCP rule summaries into the AI's context. This makes the AI aware of security, architecture, and quality rules **while it writes code** — not just during scanning.

**You don't need to do anything.** The injection is automatic. Note: if VCP is installed but not yet initialized (no `.vcp/config.json`), the hook outputs a reminder to run `/vcp-init` instead of full project rules.

**If it doesn't work** (due to known upstream bugs — see [[Known Limitations]]):
```
/vcp-context
```

This injects the same rules manually. Use it when you notice the AI ignoring VCP patterns.

---

## While Coding: Security Gate

The security gate runs automatically on **every** Write, Edit, and Bash call. It checks for 21 dangerous patterns across 9 CWE categories:

| CWE | What it catches |
|-----|----------------|
| CWE-798 | Hardcoded secrets (API keys, passwords in code) |
| CWE-89 | SQL injection (string concatenation in queries) |
| CWE-95 | Code injection (eval with variables) |
| CWE-79 | XSS (innerHTML with dynamic content) |
| CWE-643 | XPath injection |
| CWE-1321 | Prototype pollution |
| CWE-1336 | Server-side template injection (SSTI) |
| CWE-502 | Insecure deserialization |
| CWE-116 | Obfuscated shell execution |

**When the gate blocks something,** you'll see:
- Which CWE was triggered
- What the pattern detected
- What to do instead

The gate blocks the tool call entirely. Fix the code pattern and retry. If a pattern is genuinely not applicable to your project, you can suppress specific CWEs via `/vcp-config ignore CWE-798` (global and project ignore lists are merged). Documentation files (`.md`, `.mdx`, `.txt`, `.rst`) are automatically skipped.

### Test Quality Warnings

The `test-quality-warning.ts` hook (`PostToolUse`) fires after Write/Edit calls on test files. It warns about mock-abuse patterns (excessive mocking, mock-only assertions, tautological tests). Unlike the security gate, it warns but does not block.

---

## During a Long Session: Refresh Context

After working for a while, Claude Code may compact earlier conversation context. When this happens, the VCP rules injected at session start may be lost.

**Signs the context was compacted:**
- The AI starts writing code that ignores VCP patterns you saw it following earlier
- You see a message about conversation compression

**Fix:**
```
/vcp-context
```

This re-injects the full rule set. Run it proactively if you're switching to a different coding task within the same session.

---

## Before Every Commit: Pre-Commit Review

Run this **before every commit** as your final quality gate:

```
/vcp-pre-commit-review
```

Scans all staged and changed files against VCP standards. Two possible outcomes:

- **PASS** — Zero findings at or above your severity threshold. Safe to commit.
- **BLOCK** — One or more findings. Lists each issue with file, line, rule, and severity.

**Workflow tip:** Run `/vcp-pre-commit-review` → fix any blocking issues → run it again → commit when it passes.

---

## Periodic: Full Audit

Run a full audit weekly, before releases, or when picking up a new codebase:

```
/vcp-audit src/
```

Goes deeper than pre-commit review:
- Scans the **entire specified directory** (not just changed files)
- Uses **team mode** to parallelize scanning across domains
- **Validates each finding** to eliminate false positives (Confirmed / Likely / False Positive)
- Reports findings grouped by standard with severity

### Quick Release Check

For a quick pre-release check:

```
/vcp-audit quick
```

Checks only critical and high severity rules. Gives a READY/NOT READY verdict.

### Compliance Audit

If your project has compliance requirements:

```
/vcp-audit compliance gdpr
```

Runs the compliance-specific standard plus all security-tagged standards.

---

## Test Quality: Review and Plan

### Review Existing Tests

Check your test files for anti-patterns:

```
/vcp-review-tests tests/
```

This looks for:
- Tautological tests (assert the code does what it does)
- Over-mocking (more than 3 mock setups)
- Mock-only assertions (no value assertions)
- Missing edge cases (no null/empty/boundary tests)
- Implementation coupling (assertions on method call order)
- Missing error-path tests
- Non-deterministic tests
- Shared mutable state between tests

Each file gets a rating: **GOOD**, **NEEDS WORK**, or **REWRITE**.

### Find Coverage Gaps

Map source files to test files and find untested code:

```
/vcp-coverage-gaps src/
```

This identifies:
- Source files with no corresponding test file
- Public functions that have no test coverage
- Tested functions missing edge case coverage

Gaps are prioritized: integration boundaries > error handlers > validation > business logic > utilities.

### Generate a Test Plan

For specific code that needs tests:

```
/vcp-test-plan src/services/payment.ts
```

This produces:
- Entry points and external dependencies
- Mock guidance (what to mock, what NOT to mock)
- Unit test cases with expected outcomes
- Integration test suggestions
- Edge case checklist

---

## Bug Fixing: Root Cause Check

Before committing a bug fix, verify it addresses the root cause:

```
/vcp-root-cause-check
```

This analyzes your proposed fix (from `git diff` or specified files):
1. Traces the data flow from symptom to source
2. Applies the 5-question decision framework
3. Produces a **ROOT-CAUSE FIX** or **SYMPTOM-PATCH** verdict

If the verdict is SYMPTOM-PATCH, the skill recommends where the fix should be applied instead.

---

## New Dependencies: Verify Before Adding

After adding new packages:

```
/vcp-dependency-check
```

This verifies:
- Lockfile is committed to git
- No dangerously wide version ranges (`"*"`, unbounded `">="`)
- Every dependency exists on its official registry (catches hallucinated package names)
- No typosquatting candidates (names similar to popular packages)
- Supply chain analysis tools are configured

---

## Configuration Management

### View Current Config

```
/vcp-config show
```

Shows all settings with a `Source` column indicating where each value comes from (project, global, default, merged).

### Quick Changes

```
/vcp-config enable database scope
/vcp-config set severity to high
/vcp-config ignore core-architecture/rule-5
/vcp-config add gdpr compliance
/vcp-config exclude "migrations/**"
```

---

## Combining VCP with Dev Buddy

With both plugins installed, the typical flow looks like:

### Feature Development
```
/dev-buddy-feature-implement <description>    # Build the feature
/vcp-pre-commit-review                        # Verify before committing
```

### Bug Fixing
```
/dev-buddy-bug-fix <description>              # Diagnose and fix
/vcp-root-cause-check                         # Double-check the fix targets root cause
/vcp-pre-commit-review                        # Verify before committing
```

### Architecture Decisions
```
/dev-buddy-chatroom <question>                # Get multi-AI perspectives
/vcp-audit src/                               # Audit the current state
```

### One-Off Tasks
```
/dev-buddy-once use anthropic-subscription model opus Review this PR for security issues
/vcp-review-tests tests/                      # Check test quality
```

---

## Skill Decision Guide

| I want to... | Use |
|-------------|-----|
| Scan changed files before committing | `/vcp-pre-commit-review` |
| Comprehensive codebase audit | `/vcp-audit src/` |
| Quick release readiness check | `/vcp-audit quick` |
| Compliance-specific audit | `/vcp-audit compliance gdpr` |
| Check dependencies for issues | `/vcp-dependency-check` |
| Verify a bug fix targets root cause | `/vcp-root-cause-check` |
| Review test quality | `/vcp-review-tests` |
| Find untested code | `/vcp-coverage-gaps` |
| Generate test cases | `/vcp-test-plan src/file.ts` |
| Refresh VCP rules in context | `/vcp-context` |
| View/change VCP config | `/vcp-config` |
| Build a feature with multi-AI pipeline | `/dev-buddy-feature-implement` |
| Fix a bug with multi-AI diagnosis | `/dev-buddy-bug-fix` |
| Get multi-AI debate on a topic | `/dev-buddy-chatroom` |
| Run one task with a specific provider | `/dev-buddy-once` |
| Configure Dev Buddy visually | `/dev-buddy-config` |
| Manage presets via CLI | `/dev-buddy-manage-presets` |

---

## See Also

- [[Skills Reference]] — Detailed documentation for all VCP skills
- [[First-Time Setup Guide]] — Initial setup walk-through
- [[Configuration Recipes]] — Example configurations for different scenarios
