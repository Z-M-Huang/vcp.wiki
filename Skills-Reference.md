# Skills Reference

VCP provides 6 skills — 1 for initialization, 1 for context injection, and 4 for code scanning.

## /vcp-init

**Initialize VCP configuration for a project.**

### Usage

```
/vcp-init
```

### What It Does

1. Checks for an existing `.vcp.json`:
   - **Has `pluginRoot`** — Asks if you want to reconfigure or keep it
   - **Missing `pluginRoot`** — Patches it in without changing other fields
   - **No config** — Runs full initialization
2. Scans the project to detect frameworks, languages, and tools
3. Determines applicable scopes and suggests exclude patterns
4. Asks for your confirmation before writing
5. Discovers the VCP plugin installation path
6. Writes `.vcp.json` to the project root

### Allowed Tools

Read, Write, Glob, Grep, Bash, WebFetch, AskUserQuestion

### Notes

- Always asks for confirmation before writing the config
- Detects frameworks from dependency manifests (`package.json`, `requirements.txt`, `pyproject.toml`, `pom.xml`, `build.gradle`, `Gemfile`, `go.mod`, `Cargo.toml`)
- The `ignore` array starts empty — add entries later as needed
- Compliance frameworks are only included if you explicitly confirm them

---

## /vcp-context

**Inject VCP rule summaries into the AI's context.**

### Usage

```
/vcp-context
```

### What It Does

1. Reads `pluginRoot` from `.vcp.json`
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

> Run /vcp-security-check for deep analysis.
```

### When to Use

- After context compaction in long sessions
- When you notice the AI writing code that ignores VCP rules
- At the start of a new coding task within an existing session

### Allowed Tools

Read, Glob, Bash

### Notes

- If `.vcp.json` is missing or has no `pluginRoot`, tells you to run `/vcp-init`
- Falls back to core rules only when no `.vcp.json` exists (in the hook path)
- Token budget: ~700 tokens (core only), ~1,500 tokens (core + all scopes)
- Critical-severity standards are prioritized when truncating

---

## /vcp-security-check

**Scan code for security vulnerabilities.**

### Usage

```
/vcp-security-check [path]
```

If no path is provided, the skill asks which path to scan.

### What It Does

1. Resolves config via `resolve-config.ts`
2. Fetches standards where `tags` include `"security"` or `scope` is `"compliance"`
3. Reads code files in the target path (respecting exclude patterns)
4. Checks each file against all loaded security rules
5. Reports findings grouped by severity (critical, high, medium)

### Output Format

```
### VCP Security Check

**Scopes:** core, web-backend
**Standards loaded:** 3 standards, 28 rules checked

#### Critical

- **[core-security] Rule 3** — SQL string concatenation
  - **File:** src/db/queries.py:42
  - **Issue:** User input concatenated into SQL query via f-string
  - **Fix:** Use parameterized query: `cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))`

#### High
...

**Summary:** 2 critical, 1 high, 3 medium findings.
```

### Applicable Standards

- `core-security` (always)
- `web-frontend-security` (if web-frontend scope active)
- `web-backend-security` (if web-backend scope active)
- `database-encryption` (if database scope active)
- `database-schema-security` (if database scope active)
- All compliance standards (if any configured)

### Allowed Tools

Read, Glob, Grep, Bash, WebFetch

---

## /vcp-quality-check

**Check code quality and architecture.**

### Usage

```
/vcp-quality-check [path]
```

If no path is provided, the skill asks which path to scan.

### What It Does

1. Resolves config via `resolve-config.ts`
2. Fetches standards matching `core-code-quality`, `core-architecture`, or `*-structure`
3. Scans for:
   - **SRP violations** — Files or functions doing too many unrelated things
   - **Code duplication** — Similar logic repeated in multiple places
   - **Dead code** — Unused functions, unreachable branches, commented-out code
   - **Naming inconsistency** — Mixed conventions (camelCase vs snake_case in same file)
   - **Layer boundary violations** — Direct database calls from route handlers, business logic in UI components
4. Reports findings grouped by severity

### Output Format

```
### VCP Quality Check

**Scopes:** core, web-frontend
**Standards loaded:** 3 standards, 24 rules checked

#### High

- **[core-architecture] Rule 2** — Layer boundary violation
  - **File:** src/routes/users.ts:25
  - **Issue:** Direct database query in route handler bypasses service layer
  - **Fix:** Move query to a service function and call it from the route

#### Medium
...

**Summary:** 1 high, 4 medium findings.
```

### Applicable Standards

- `core-code-quality` (always)
- `core-architecture` (always)
- `web-frontend-structure` (if web-frontend scope active)
- `web-backend-structure` (if web-backend scope active)

### Allowed Tools

Read, Glob, Grep, Bash, WebFetch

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
