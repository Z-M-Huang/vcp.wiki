# Shared Modules

VCP's TypeScript modules live in `plugins/vcp/lib/`. They provide shared logic used by both hooks and skills (via CLI entrypoints).

## Module Overview

```
plugins/vcp/lib/
├── vcp-context-core.ts         # Core extraction logic (shared by hooks + CLI entrypoints)
├── vcp-context-core.test.ts    # 34 tests
├── vcp-logger.ts               # Shared diagnostic logging (hooks + lib modules)
├── vcp-logger.test.ts          # 7 tests
├── resolve-config.ts           # CLI entrypoint for scanning skills
└── generate-context.ts         # CLI entrypoint for /vcp-context skill
```

## vcp-context-core.ts

The central module that all context generation and config resolution flows through.

### Exported Types

| Type | Description |
|------|-------------|
| `VcpConfig` | Parsed `.vcp.json` with fields: `version`, `scopes`, `compliance`, `ignore?`, `frameworks?`, `exclude?`, `severity?`, `pluginRoot?` |
| `ParsedIgnores` | Categorized ignore entries: `{ standards: Set, rules: Set, cwes: Set }` |
| `StandardEntry` | Single entry from manifest: `{ id, path, scope, severity, tags, applies }` |
| `Manifest` | Parsed manifest.json: `{ standards_base_url, standards: StandardEntry[] }` |
| `ScopedRules` | Map of scope to array of `{ standardId, severity, rules: Array<{number, title}> }` |

### Exported Functions

#### `loadConfig(projectRoot: string): Promise<VcpConfig | null>`

Reads `.vcp.json` from the project root using `Bun.file()`. Returns parsed config or `null` if the file doesn't exist or can't be parsed.

#### `parseIgnoreList(ignore: string[]): ParsedIgnores`

Categorizes ignore entries into three sets:
- **Standards:** Entries without `/rule-` and not matching `CWE-\d+` (e.g., `"core-architecture"`)
- **Rules:** Entries containing `/rule-` (e.g., `"core-security/rule-3"`)
- **CWEs:** Entries matching `CWE-\d+` (e.g., `"CWE-798"`)

#### `fetchManifest(): Promise<Manifest>`

Fetches `standards/manifest.json` from the hardcoded GitHub raw URL. Detects manifest version: v1 manifests are returned as-is, v2 manifests trigger parallel fetching of all scope manifest files which are flattened into the same `Manifest` shape. Throws on any fetch failure (including individual scope manifests). No caching.

#### `resolveApplicableStandards(manifest, config): StandardEntry[]`

Filters the manifest's standards array by:
1. `applies === "always"` (core standards, always included)
2. `applies` matches an active scope from `config.scopes`
3. `applies` matches `"compliance:{framework}"` where framework is in `config.compliance`

Then removes any standard whose `id` appears in the parsed ignore list's `standards` set.

Without config: returns only core standards (applies === "always").

#### `fetchStandards(entries, baseUrl): Promise<Map<string, string>>`

Fetches each standard's markdown content from `{baseUrl}{entry.path}` in parallel via `Promise.all`. Returns a map of standard ID to markdown content.

#### `extractRuleSummaries(standards, entries, config?): ScopedRules`

For each standard:
1. Finds the `## Rules` section in the markdown
2. Extracts numbered rules using the regex `/^(\d+)\.\s+\*\*(.+?)\*\*/gm`
3. Filters out rules matching the parsed ignore list's `rules` set
4. Groups results by scope with severity annotation

#### `formatContext(rules: ScopedRules): string`

Formats the extracted rules as a markdown block:
- Grouped by scope (Core first, then alphabetical)
- Within each scope, ordered by severity (critical, high, medium, low)
- Prefixed with `## VCP Standards Context`
- Suffixed with `> Run /vcp-audit for deep analysis.`
- Applies token budget truncation if output exceeds limits

**Token budget truncation algorithm:**
1. Build the full output
2. If under budget, return as-is
3. If over budget, greedily include standards from highest severity first
4. Ensure at least one standard always survives

#### `generateContext(projectRoot: string): Promise<string>`

Orchestrator function — the single entry point for hook wrappers:
1. `loadConfig()` → config or null
2. `fetchManifest()`
3. `resolveApplicableStandards()`
4. `fetchStandards()`
5. `extractRuleSummaries()`
6. `formatContext()`

Wrapped in try/catch — returns `FALLBACK_MESSAGE` on any error.

### Exported Constants

| Constant | Value |
|----------|-------|
| `FALLBACK_MESSAGE` | `"VCP active. Run /vcp-audit, /vcp-pre-commit-review before committing."` |
| `MANIFEST_URL` | `"https://raw.githubusercontent.com/.../standards/manifest.json"` |
| `SEVERITY_ORDER` | `{ critical: 0, high: 1, medium: 2, low: 3 }` |

---

## resolve-config.ts

CLI entrypoint that scanning skills call via Bash to resolve project configuration.

### Usage

```bash
bun resolve-config.ts [project-root]
```

### Process

1. Reads `.vcp.json` from the project root
2. Fetches the standards manifest
3. Resolves applicable standards (with ignore filtering)
4. Outputs JSON to stdout

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success — JSON output on stdout |
| 1 | Failure — error message on stderr |

### Output Format

```json
{
  "standardsBaseUrl": "https://raw.githubusercontent.com/.../standards/",
  "applicableStandards": [
    {
      "id": "core-security",
      "path": "core-security.md",
      "scope": "core",
      "severity": "critical",
      "tags": ["security", "owasp", "cwe"]
    }
  ],
  "ignoredRules": ["core-security/rule-3"],
  "severity": "medium",
  "exclude": ["node_modules/**", ".git/**", "dist/**"]
}
```

### Why This Exists

Before `resolve-config.ts`, each of the 4 scanning skills had ~25 lines of duplicated SKILL.md prose for fetching the manifest, reading `.vcp.json`, resolving scopes, and applying ignores. This CLI centralizes that logic in TypeScript so skills only need to call it via Bash and parse the JSON output.

---

## generate-context.ts

CLI entrypoint for the `/vcp-context` skill.

### Usage

```bash
bun generate-context.ts [project-root]
```

### Process

Calls `generateContext(projectRoot)` and outputs the result to stdout. Always exits 0.

### Why This Exists

Skills can't import TypeScript modules directly — they execute via AI instructions, not code. This CLI provides a Bash-callable bridge between the skill's SKILL.md instructions and the shared TypeScript module.

---

## vcp-logger.ts

Shared diagnostic logging utility used by all hooks and available to lib modules.

### Exported Function

#### `vcpLog(projectRoot: string, entry: LogEntry): Promise<void>`

Appends a timestamped log entry to `.vcp-log` in the project root.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `projectRoot` | `string` | Absolute path to the project root |
| `entry.source` | `string` | Hook or module name (e.g., `"security-gate"`, `"stop-reminder"`) |
| `entry.event` | `string` | Hook event (e.g., `"PreToolUse"`, `"SessionStart"`, `"Stop"`) |
| `entry.decision` | `"allow" \| "block" \| "warn" \| "info" \| "error"` | What the hook decided |
| `entry.details` | `string?` | Optional — additional context (CWE IDs, char counts, etc.) |

**Behavior:**

- Validates `projectRoot` is non-empty and an absolute path; silently returns if not
- Appends to `.vcp-log` (creates the file if it doesn't exist)
- Never throws — logging failures are silently caught to avoid breaking hook execution

**Log format:**

```
ISO_TIMESTAMP [event] source: decision — details
```

Example:
```
2026-02-16T10:31:05.789Z [PreToolUse] security-gate: block — CWE-798
```

### Integration

All 4 hooks import `vcpLog` and log at every exit path:

| Hook | Events Logged |
|------|--------------|
| `security-context.ts` | `info` with context character count |
| `security-gate.ts` | `allow` (no findings / empty content), `block` (CWE IDs), `warn` (suppressed CWEs) |
| `test-quality-warning.ts` | `warn` (issue count + file path), `allow` (no issues) |
| `stop-reminder.ts` | `info` (reminder shown) |

---

## Design: Why Hooks and Skills Share a Module

| Aspect | Hooks | Skills |
|--------|-------|--------|
| Execution | Bun runs TypeScript directly | AI interprets SKILL.md instructions |
| Access to modules | `import` from relative paths | Call CLI via Bash |
| Config access | `CLAUDE_PROJECT_DIR` env var | Read `.vcp.json` with `pluginRoot` |
| Plugin path | `CLAUDE_PLUGIN_ROOT` (template var in hooks.json) | `pluginRoot` from `.vcp.json` |

Both environments need the same logic (config loading, manifest fetch, standard resolution, ignore filtering). The shared module provides it once, with two access patterns:
- **Hooks:** Direct `import`
- **Skills:** CLI entrypoint called via Bash

## Test Coverage

### `vcp-context-core.test.ts` — 34 tests

| Category | Tests | What's Tested |
|----------|-------|---------------|
| `parseIgnoreList` | 3 | Categorization into standards/rules/cwes, empty input |
| `resolveApplicableStandards` | 8 | Core-only, scope matching, compliance matching, no-config fallback, ignore filtering |
| `extractRuleSummaries` | 8 | Basic extraction, scope grouping, no-rules handling, rule-level ignore, multi-standard |
| `formatContext` | 6 | Output structure, scope grouping, severity ordering, token budget truncation, core-before-non-core ordering |
| `flattenV2Manifest` | 6 | Multi-scope flattening, applies/scope field preservation, all entry fields, empty input, integration with resolveApplicableStandards |
| Integration: security-context.ts | 3 | Hook exit codes, output format, no-config behavior |

### `vcp-logger.test.ts` — 7 tests

| Category | Tests | What's Tested |
|----------|-------|---------------|
| File creation | 1 | Creates `.vcp-log` in project root |
| Append behavior | 1 | Multiple entries appended correctly |
| Format validation | 1 | ISO timestamp, event, source, decision, details pattern |
| Error handling | 1 | Nonexistent directory does not throw |
| Guard: empty root | 1 | Empty `projectRoot` silently no-ops |
| Guard: relative root | 1 | Relative path silently no-ops |
| Optional details | 1 | Omits ` — ` separator when details undefined |
