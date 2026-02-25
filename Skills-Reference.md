# Skills Reference

VCP provides **10 skills** — 1 for initialization, 1 for configuration management, 1 for context injection, 2 for code scanning, 2 for auditing, and 3 for test quality.

## /vcp-init

**Initialize VCP configuration for a project.**

### Usage

```
/vcp-init
```

### What It Does

1. Checks for existing configs (`~/.vcp/config.json` and `.vcp/config.json`):
   - **Both exist with `pluginRoot`** — Asks if you want to reconfigure or keep them
   - **Global exists, no project** — Skips to project setup, reuses global values
   - **No global config** — Creates `~/.vcp/config.json` first (asks about custom standards URL)
   - **No configs** — Runs full initialization
2. Scans the project to detect frameworks, languages, and tools
3. Determines applicable scopes and suggests exclude patterns
4. Asks for your confirmation before writing
5. Discovers the VCP plugin installation path
6. Writes `.vcp/config.json` to the project root (copies `pluginRoot` from global config)

### Allowed Tools

Read, Write, Glob, Grep, Bash, WebFetch, AskUserQuestion

### Notes

- Always asks for confirmation before writing the config
- Detects frameworks from dependency manifests (`package.json`, `requirements.txt`, `pyproject.toml`, `pom.xml`, `build.gradle`, `Gemfile`, `go.mod`, `Cargo.toml`)
- The `ignore` array starts empty — add entries later as needed
- Compliance frameworks are only included if you explicitly confirm them
- On first run, creates `~/.vcp/config.json` with the standards repository URL and plugin path. Subsequent project initializations reuse the existing global config.

---

## /vcp-config

**View and modify VCP configuration via natural language.**

### Usage

```
/vcp-config <natural language command>
```

### Examples

```
/vcp-config show me the current config
/vcp-config ignore core-architecture
/vcp-config stop ignoring core-architecture
/vcp-config ignore rule 3 from core-security
/vcp-config remove the ignore for CWE-798
/vcp-config enable database scope
/vcp-config disable web-frontend
/vcp-config add gdpr compliance
/vcp-config remove pci-dss compliance
/vcp-config set severity to high
/vcp-config exclude "migrations/**"
/vcp-config stop excluding "dist/**"
/vcp-config what standards are available
```

### What It Does

1. Reads `.vcp/config.json` from the project root
2. Interprets your natural language command to determine the action
3. Validates the change (checks standard IDs against the manifest, verifies scope/compliance/severity values)
4. If the change suppresses security or compliance findings, asks for explicit confirmation
5. Applies the change and writes the updated config

### Supported Actions

| Action | Description |
|--------|-------------|
| **Show config** | Display current configuration including a `Source` column showing where each value comes from (project, global, global default, merged) |
| **Show standards** | List all available standards from the manifest |
| **Add/remove ignore** | Manage the `ignore` array (standards, rules, or CWEs) |
| **Enable/disable scope** | Toggle `web-frontend`, `web-backend`, `database`, `mobile`, `desktop`, `cli`, or `devops` |
| **Add/remove compliance** | Manage `gdpr`, `pci-dss`, or `hipaa` in the compliance array |
| **Set severity** | Change the minimum severity threshold (`critical`, `high`, `medium`, `low`) |
| **Add/remove exclude** | Manage glob patterns in the exclude array |

### Global Config Commands

Use the `global` prefix to manage `~/.vcp/config.json`:

```
/vcp-config global show
/vcp-config global set standards_url <url>
/vcp-config global set default severity <level>
/vcp-config global set default scopes web-backend,database
/vcp-config global set default compliance gdpr,hipaa
/vcp-config global add default ignore <entry>
/vcp-config global remove default ignore <entry>
/vcp-config global reset
```

### Security Confirmation

When you add an ignore for security-tagged standards, security rules, CWE patterns, or compliance standards, the skill requires explicit confirmation:

> **This will suppress security/compliance findings.** Suppressed vulnerabilities will not be detected by VCP skills or the security gate. Are you sure?

### Allowed Tools

Read, Write, WebFetch, AskUserQuestion

### Notes

- Requires `.vcp/config.json` to exist — run `/vcp-init` first
- Validates standard IDs against the manifest to prevent typos
- Detects duplicates before adding and missing entries before removing
- Preserves all existing config fields when modifying

---

## /vcp-context

**Inject VCP rule summaries into the AI's context.**

### Usage

```
/vcp-context
```

### What It Does

1. Reads `pluginRoot` from `.vcp/config.json`
2. Validates the plugin path (absolute, under `~/.claude/`, no shell metacharacters, marker file exists)
3. Runs `generate-context.ts` which:
   - Loads project config
   - Fetches the standards manifest
   - Resolves applicable standards based on scopes and compliance
   - Extracts bold rule titles from each standard
   - Applies ignore filtering
   - Formats output grouped by scope with severity annotations
   - Applies token budget truncation
4. Outputs the formatted context

### Output Format

```
## VCP Standards Context

### Core Rules
**Security** (critical): Validate all input at system boundaries. ...
**Architecture** (high): Enforce single responsibility per module. ...
...

### Web Backend Rules
**Security** (critical): Use parameterized queries for all database access. ...
...

> Run /vcp-audit for deep analysis.
```

### When to Use

- After context compaction in long sessions
- When you notice the AI writing code that ignores VCP rules
- At the start of a new coding task within an existing session

### Allowed Tools

Read, Glob, Bash

### Notes

- If `.vcp/config.json` is missing or has no `pluginRoot`, tells you to run `/vcp-init`
- Falls back to core rules only when no `.vcp/config.json` exists (in the hook path)
- Token budget: ~700 tokens (core only), ~1,500 tokens (core + all scopes)
- Critical-severity standards are prioritized when truncating

---

## /vcp-dependency-check

**Verify project dependencies.**

### Usage

```
/vcp-dependency-check
```

### What It Does

1. Resolves config via `resolve-config.ts`
2. Detects package ecosystems from manifests and lockfiles
3. Fetches the `core-dependency-management` standard
4. Checks:
   - **Lockfile committed** — Is the lockfile tracked in git?
   - **Version ranges** — Flags `"*"`, `">="` without upper bound, empty constraints
   - **Package existence** — Verifies each dependency exists on the official registry
   - **Suspicious packages** — New packages, low downloads, names similar to popular packages (typosquatting)
   - **Behavioral analysis tools** — Checks if Socket.dev, OpenSSF Scorecard, or npm provenance is configured

### Supported Ecosystems

| Ecosystem | Manifest | Lockfile |
|-----------|----------|----------|
| npm | `package.json` | `package-lock.json` |
| yarn | `package.json` | `yarn.lock` |
| pnpm | `package.json` | `pnpm-lock.yaml` |
| pip | `requirements.txt` | — |
| pipenv | `Pipfile` | `Pipfile.lock` |
| poetry | `pyproject.toml` | `poetry.lock` |
| bundler | `Gemfile` | `Gemfile.lock` |
| go | `go.mod` | `go.sum` |
| cargo | `Cargo.toml` | `Cargo.lock` |

### Output Format

```
### VCP Dependency Check

**Ecosystem:** npm (package.json)
**Standard:** core-dependency-management (13 rules)

#### Lockfile Status
- package-lock.json: committed

#### Wide Version Ranges
- `lodash: "*"` — should be pinned to `^4.17.21`

#### Unverified Packages
- `my-cool-lib` — not found on npm registry (possible hallucinated package name)

#### Suspicious Packages
- `colros` — very similar to popular package `colors` (possible typosquatting)

#### Supply Chain Tools
- No behavioral analysis tools detected. Consider adding Socket.dev or OpenSSF Scorecard.

**Summary:** 3 issues found.
```

### Allowed Tools

Read, Glob, Grep, Bash, WebFetch

---

## /vcp-pre-commit-review

**Review all changed files before committing.**

### Usage

```
/vcp-pre-commit-review
```

### What It Does

1. Lists changed files (staged, unstaged, and untracked)
2. Resolves config via `resolve-config.ts`
3. Fetches ALL applicable standards (no tag filter)
4. Reviews each changed file against all rules from all loaded standards
5. Produces a **PASS** or **BLOCK** verdict

### Verdict

- **PASS** — Zero findings at or above the severity threshold. Safe to commit.
- **BLOCK** — One or more findings at or above the severity threshold. Lists all blocking issues.

### Output Format

```
### VCP Pre-Commit Review

**Scopes:** core, web-backend
**Standards loaded:** 8 standards, 72 rules checked
**Files reviewed:** 4 files

#### src/routes/users.ts
- **[core-security] Rule 3** — SQL string concatenation at line 42
- **[web-backend-security] Rule 7** — Missing authorization check at line 15

#### src/utils/helpers.ts
- No issues found.

---

**Verdict: BLOCK — 2 issues must be fixed**
```

Or if clean:

```
### VCP Pre-Commit Review

**Files reviewed:** 4 files
**Standards loaded:** 8 standards

All files pass. No issues found.

**Verdict: PASS — safe to commit**
```

### Allowed Tools

Read, Glob, Grep, Bash, WebFetch

---

## /vcp-audit

**Comprehensive codebase audit against all applicable VCP standards.**

Uses team mode to parallelize scanning across domains, then validates each finding to eliminate false positives before reporting.

### Usage

```
/vcp-audit [path]
/vcp-audit compliance [gdpr|pci-dss|hipaa]
/vcp-audit quick
```

### How It Works

#### Full Audit & Compliance Audit (Team Mode)

1. Resolves config via `resolve-config.ts`
2. Fetches ALL applicable standards
3. Creates a `vcp-audit` team and partitions standards into scanning domains:
   - `backend` — core-security, web-backend-security, web-backend-structure, web-backend-data-access, web-backend-api-design, web-backend-realtime, web-backend-caching
   - `frontend` — web-frontend-security, web-frontend-structure, web-frontend-performance, web-frontend-accessibility
   - `architecture` — core-architecture, core-code-quality, core-error-handling, core-testing, core-root-cause-analysis
   - `database` — database-encryption, database-schema-security, core-dependency-management
   - `compliance` — compliance-gdpr, compliance-pci-dss, compliance-hipaa, compliance-accessibility (whichever are applicable)
   - `mobile` — mobile-security, mobile-platform-configuration
   - `desktop` — desktop-security
   - `cli` — cli-security-and-quality
   - `devops` — devops-container-security, devops-cicd-security, devops-iac-security, devops-kubernetes-security
4. Spawns scanner agents (Explore type) in parallel, each scanning their domain
5. Collects findings from all agents
6. **Validates each finding** (see Validation below)
7. Reports only confirmed and likely findings

#### Release Readiness (`/vcp-audit quick`)

Quick mode scans directly without team mode for speed:
1. Resolves config, fetches standards
2. Checks critical and high severity rules (skips medium)
3. No validation pass — reports raw findings
4. Produces a READY/NOT READY verdict

### Validation

After collecting raw findings from scanner agents, the orchestrator validates each one to eliminate false positives. For each finding, these checks run in order:

1. **Verify evidence** — Re-read the flagged file. Does the code match what was reported?
2. **Trace data flow** — For injection/redirect/XSS findings: is the input actually user-controlled, or internally constructed?
3. **Verify rule scope** — Does the flagged code match what the rule actually targets? (e.g., a rule about auth tokens in localStorage doesn't apply to user content)
4. **Check mitigating factors** — Are there lockfiles, proxy-level security headers, framework defaults, or deployment models that address the concern?
5. **Check technology context** — Does the tech stack already handle this? (e.g., PostgreSQL 11+ nullable column additions are non-locking)

Each finding gets a verdict:
- **CONFIRMED** — Verified, no mitigating factors
- **LIKELY** — Plausible but ambiguous context. Included in report, flagged for manual review (marked with ⚠)
- **FALSE-POSITIVE** — Removed from report

Severity can also be adjusted downward when mitigating factors partially address the concern.

### Output Format

**Full mode:**

```
### VCP Audit

**Scopes:** core, web-backend
**Standards loaded:** 8 standards, 72 rules checked
**Target:** src/
**Validation:** 24 findings scanned → 15 confirmed, 4 likely, 5 false positives removed

#### Standards Summary

| Standard | Status | Critical | High | Medium |
|----------|--------|----------|------|--------|
| core-security | FAIL | 2 | 1 | 0 |
| core-architecture | PASS | 0 | 0 | 0 |

**Overall: 2 critical, 1 high, 0 medium findings across 8 standards.**
```

Status: **FAIL** = critical findings, **WARN** = high findings but no critical, **PASS** = no findings at or above threshold.

LIKELY findings are marked with ⚠ and include a **Note** explaining what the user should verify.

**Quick mode:**

```
### VCP Release Readiness

**Standards loaded:** 8 standards
**Rules checked:** 24 critical/high rules (medium skipped)
**Note:** Quick mode does not validate findings. Run `/vcp-audit` for validated results.

| Standard | Verdict | Blocking Issues |
|----------|---------|-----------------|
| core-security | FAIL | 2 critical findings |
| core-architecture | PASS | — |

**Verdict: NOT READY — 2 critical issues must be resolved.**
```

Verdict: **FAIL** = critical findings, **WARN** = high findings, **PASS** = none. Overall **READY** if no FAIL standards, **NOT READY** otherwise.

### Applicable Standards

- **Full mode:** All standards from `applicableStandards`
- **Compliance mode:** Mapped compliance standard + all security-tagged standards
- **Quick mode:** All standards (critical and high rules, medium skipped)

### Allowed Tools

Read, Glob, Grep, Bash, WebFetch, Task, TeamCreate, TaskCreate, TaskUpdate, TaskList, SendMessage, TeamDelete

---

## /vcp-root-cause-check

**Analyze a proposed bug fix to determine if it addresses the root cause or patches a symptom.**

### Usage

```
/vcp-root-cause-check [bug description or file path]
```

If no argument is provided, the skill looks at the current conversation for bug context or asks the user.

### What It Does

1. Resolves config via `resolve-config.ts`
2. Fetches the `core-root-cause-analysis` standard only
3. Gathers bug context: reads the proposed fix (via `git diff` or specified files), reads surrounding code
4. Traces data flow backward from where the bug manifests to where correct data first becomes incorrect
5. Applies the 5-question decision framework from the standard
6. Produces a ROOT-CAUSE FIX or SYMPTOM-PATCH verdict

### Output Format

```
### VCP Root Cause Check

**Bug:** Order total shows as $0 on confirmation page
**Proposed fix:** Added recalculation in render function

#### Data Flow Trace

1. **Symptom:** confirmation_page.render() shows total = 0 — `src/views/confirm.py:15`
2. **Intermediate:** order_service.get_order() returns order.total = 0 — `src/services/orders.py:42`
3. **Origin:** cart-to-order mapping doesn't translate "unit_price" to "price" — `src/mappers/cart.py:8`

#### Decision Framework

- **Symptom location:** `src/views/confirm.py:15`
- **Origin location:** `src/mappers/cart.py:8`
- **Same location?** No
- **Other data paths affected?** Yes — invoices, reports, refund calculations
- **Survives refactor?** No — fix depends on render function existence

**Verdict: SYMPTOM-PATCH** — The fix patches where the bug manifests, not where it originates.

**Recommended fix location:** `src/mappers/cart.py:8` — Map "unit_price" to "price" in the cart-to-order mapping function.
```

### Applicable Standards

- `core-root-cause-analysis` (always)

### Allowed Tools

Read, Glob, Grep, Bash, WebFetch

### Notes

- Verdicts: **ROOT-CAUSE FIX** (fix addresses the origin) or **SYMPTOM-PATCH** (fix patches the manifestation)
- If analysis is inconclusive due to insufficient context, the skill says so and explains what additional information is needed

---

## /vcp-review-tests

**Review test quality for anti-patterns against VCP testing standards.**

### Usage

```
/vcp-review-tests [path]
```

If no path is provided, scans the entire project for test files.

### What It Does

1. Resolves config via `resolve-config.ts`
2. Fetches the `core-testing` standard
3. Finds test files matching framework-aware patterns (`*.test.*`, `*.spec.*`, `test_*.*`, `__tests__/`, `*_test.go`, `*Test.java`, `*_test.rb`, `*_spec.rb`, `*_test.rs`)
4. Checks each test file for 8 anti-patterns:
   - **Tautological tests** — asserts the code does what it does
   - **Over-mocking** — more than 3 mock setups, mocking internal logic
   - **Mock-only assertions** — no value assertions, only mock call verification
   - **Missing edge cases** — no null/empty/boundary tests
   - **Missing error paths** — no failure-case tests for failable operations
   - **Implementation coupling** — assertions on internal method calls or execution order
   - **Non-deterministic tests** — depends on time, randomness, or network
   - **Shared mutable state** — tests modify shared variables without reset
5. Rates each file and reports findings with line references

### Output Format

```
### VCP Test Review

**Standard:** core-testing (12 rules)
**Test files found:** 5 files

#### Summary

| File | Rating | Issues |
|------|--------|--------|
| tests/test_orders.py | GOOD | 0 |
| tests/test_payments.py | NEEDS WORK | 3 |
| tests/test_auth.py | REWRITE | 5 |

#### Findings

##### tests/test_payments.py — NEEDS WORK

- **Over-mocking** (Rule 4) — `test_process_payment` at line 42
  - **Issue:** 5 mocks set up including internal PriceCalculator
  - **Fix:** Only mock the external payment gateway
```

### Ratings

- **GOOD** — No anti-patterns found
- **NEEDS WORK** — 1-3 anti-patterns. Tests have value but need improvement.
- **REWRITE** — 4+ anti-patterns, or tautological tests. False confidence, should be rewritten.

### Applicable Standards

- `core-testing` (always)

### Allowed Tools

Read, Glob, Grep, Bash, WebFetch

---

## /vcp-coverage-gaps

**Map source files to test files and identify untested code.**

### Usage

```
/vcp-coverage-gaps [path]
```

If no path is provided, scans the entire project.

### What It Does

1. Resolves config via `resolve-config.ts`
2. Fetches `core-testing` and `core-error-handling` standards
3. Maps source files to test files using naming conventions (e.g., `src/foo.ts` → `tests/foo.test.ts`, `src/foo.py` → `tests/test_foo.py`, `src/foo.go` → `src/foo_test.go`)
4. Identifies public functions/exports in each source file
5. Checks which functions have tests, which are untested
6. Checks tested functions for edge case coverage
7. Prioritizes gaps by risk: integration boundaries > error handlers > validation > business logic > utilities

### Output Format

```
### VCP Coverage Gaps

**Standards:** core-testing, core-error-handling
**Source files scanned:** 12 files
**Test files found:** 8 files

#### Coverage Map

| Source File | Test File | Tested Functions | Untested Functions | Priority |
|-------------|-----------|------------------|--------------------|----------|
| src/routes/users.ts | tests/users.test.ts | 3/5 | createUser, deleteUser | Critical |
| src/utils/validation.ts | — | 0/6 | all | High |

#### Untested Code (by priority)

##### Critical — Integration Boundaries
- **src/routes/users.ts** — `createUser` (line 25), `deleteUser` (line 78)

##### High — Error Handling & Validation
- **src/utils/validation.ts** — No test file exists

#### Edge Case Gaps (tested but incomplete)
- **tests/payment.test.ts** → `processPayment`:
  - Missing: zero-amount test, currency mismatch test

**Summary:** 8 untested functions across 3 files. 4 edge case gaps.
```

### Applicable Standards

- `core-testing` (always)
- `core-error-handling` (always)

### Allowed Tools

Read, Glob, Grep, Bash, WebFetch

---

## /vcp-test-plan

**Generate a test plan for specific code.**

### Usage

```
/vcp-test-plan <path>
```

A path argument is required. If not provided, the skill asks which file or module to plan tests for.

### What It Does

1. Resolves config via `resolve-config.ts`
2. Fetches `core-testing` and `core-error-handling` standards
3. Reads the target code and identifies:
   - Entry points (exported functions, public methods, API endpoints)
   - External dependencies (HTTP clients, databases, file system, third-party SDKs)
   - Validation rules and error conditions
   - State transitions
4. Detects the testing framework in use
5. Generates a structured test plan

### Output Format

```
### VCP Test Plan — `src/services/payment.ts`

**Standards:** core-testing, core-error-handling
**Testing framework:** vitest

#### Summary
- **Entry points:** 4 functions
- **External dependencies:** PaymentGateway, database
- **Estimated tests:** 12 unit + 3 integration + 8 edge cases

#### Mock Guidance

**Mock these** (external boundaries):
- `PaymentGateway.charge()` — External payment API
- `db.query()` — Database connection

**Do NOT mock these** (internal logic):
- `PriceCalculator.calculate()` — Internal business logic
- `OrderValidator.validate()` — Internal validation

#### Unit Tests

##### `processPayment(orderId)` — line 25

| # | Test Case | Expected |
|---|-----------|----------|
| 1 | Valid payment | Returns success result |
| 2 | Zero amount | Throws ValidationError |
| 3 | Negative amount | Throws ValidationError |

#### Integration Tests
...

#### Edge Cases Checklist
- [ ] Null/undefined inputs
- [ ] Empty strings and arrays
- [ ] Network timeout on external calls

#### Error Path Tests
| # | Function | Error Condition | Expected |
|---|----------|-----------------|----------|
| 1 | processPayment | Gateway returns 500 | Throws PaymentError |
```

### Applicable Standards

- `core-testing` (always)
- `core-error-handling` (always)

### Allowed Tools

Read, Glob, Grep, Bash, WebFetch

### Notes

- Mock guidance follows VCP core-testing Rule 4: "Mock external services, not internal logic"
- If the target file has no testable functions (types, config, constants), the skill says so
