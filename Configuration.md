# Configuration

VCP is configured via a `.vcp.json` file in your project root. This file is created by `/vcp-init` and read by all VCP skills and hooks.

Use `/vcp-config` to view and modify your configuration via natural language commands (e.g., `/vcp-config ignore core-architecture`, `/vcp-config enable database scope`). See the [[Skills Reference]] for the full list of supported commands.

## Schema

The configuration conforms to the JSON schema at:
```
https://raw.githubusercontent.com/Z-M-Huang/vcp/main/schemas/vcp.schema.json
```

## Fields

### `version` (required)

Always `"1.0"`.

```json
"version": "1.0"
```

### `scopes` (required)

Object declaring which VCP scopes apply to your project. Each scope enables additional standards beyond the core set.

```json
"scopes": {
  "web-frontend": true,
  "web-backend": true,
  "database": false
}
```

| Scope | Standards Enabled | When to Use |
|-------|-------------------|-------------|
| `web-frontend` | Frontend security, structure, performance, accessibility | Project has client-side web code (React, Vue, Svelte, etc.) |
| `web-backend` | Backend security, structure, data access, API design, realtime, caching | Project has server-side web code (Express, Django, FastAPI, etc.) |
| `database` | Database encryption, schema security | Project interacts directly with databases |
| `mobile` | Mobile security, platform configuration | Project targets mobile platforms (React Native, Flutter, Swift, Kotlin) |
| `desktop` | Desktop application security | Project builds desktop apps (Electron, Tauri) |
| `cli` | CLI security and quality | Project is a command-line tool |
| `devops` | Container, CI/CD, IaC, Kubernetes security | Project has infrastructure/deployment config |

Core standards (security, architecture, quality, error handling, testing, dependency management, root cause analysis) are **always active** regardless of scope settings.

### `compliance` (required)

Array of compliance frameworks that apply to your project. Leave empty if none apply.

```json
"compliance": ["gdpr", "pci-dss"]
```

| Value | Standard Enabled |
|-------|-----------------|
| `"gdpr"` | GDPR & CCPA/CPRA — Data deletion, retention, consent, PII handling |
| `"pci-dss"` | PCI DSS v4.0 — Tokenization, card masking, CDE isolation |
| `"hipaa"` | HIPAA — PHI encryption, audit logging, retention, minimum necessary |

### `frameworks` (optional)

Array of framework names detected in your project. Used by `/vcp-dependency-check` to determine which package ecosystem to check.

```json
"frameworks": ["react", "express", "postgresql"]
```

### `exclude` (optional)

Array of glob patterns for paths to skip during scanning. The patterns `node_modules/**` and `.git/**` are always excluded regardless of this setting.

```json
"exclude": [
  "node_modules/**",
  "dist/**",
  "build/**",
  "coverage/**",
  "*.min.js"
]
```

### `severity` (optional)

Minimum severity threshold for reporting findings. Only findings at or above this level are included in scan results.

```json
"severity": "medium"
```

| Value | Reports |
|-------|---------|
| `"critical"` | Critical only |
| `"high"` | Critical + High |
| `"medium"` (default) | Critical + High + Medium |
| `"low"` | All findings |

### `ignore` (optional)

Array of entries to suppress. Supports three formats:

```json
"ignore": [
  "core-architecture",
  "core-security/rule-3",
  "CWE-798"
]
```

| Format | Example | Effect |
|--------|---------|--------|
| **Standard ID** | `"core-architecture"` | Suppresses the entire standard — no rules from it are checked |
| **Rule reference** | `"core-security/rule-3"` | Suppresses a single rule from a specific standard |
| **CWE pattern** | `"CWE-798"` | Suppresses the security gate pattern for that CWE |

**Important:** When security-scoped standards or compliance standards are suppressed, skills will display a warning:

> **WARNING: Critical security findings suppressed by ignore config. Review .vcp.json ignore list.**

Most projects should start with an empty ignore list. Add entries only when you have a specific, justified reason to suppress a rule.

### `pluginRoot` (optional)

Absolute path to the VCP plugin installation directory. Set automatically by `/vcp-init` — you should not edit this manually.

```json
"pluginRoot": "/home/user/.claude/plugins/vcp"
```

This path is validated by all skills before use:
- Must be an absolute path
- Must contain `/.claude/` (or `\.claude\` on Windows)
- Must not contain shell metacharacters
- Must contain the marker file `lib/vcp-context-core.ts`

## Full Example

```json
{
  "$schema": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/schemas/vcp.schema.json",
  "version": "1.0",
  "scopes": {
    "web-frontend": true,
    "web-backend": true,
    "database": true
  },
  "compliance": ["gdpr", "pci-dss"],
  "frameworks": ["react", "express", "postgresql", "prisma"],
  "exclude": [
    "node_modules/**",
    "dist/**",
    "build/**",
    "coverage/**",
    "migrations/**"
  ],
  "severity": "medium",
  "ignore": [
    "core-architecture/rule-5"
  ],
  "pluginRoot": "/home/user/.claude/plugins/vcp"
}
```

## How Ignore Filtering Works

Ignore entries are processed at two levels:

1. **Standard-level filtering** (in `resolve-config.ts`) — Entire standards matching an ignore entry are removed from the applicable standards list before skills fetch them. This means the standard's rules are never even loaded.

2. **Rule-level filtering** (in skills and `vcp-context-core.ts`) — Individual rule references like `"core-security/rule-3"` are filtered after rules are extracted. The standard is still loaded, but the specific rule is suppressed.

3. **CWE-level filtering** (in `security-gate.ts`) — CWE patterns like `"CWE-798"` disable the corresponding real-time blocking pattern in the security gate hook.

## Version Control

`.vcp.json` should be committed to your repository so all team members use the same configuration. The `pluginRoot` field will differ per machine but is resolved at runtime by `/vcp-init`.
