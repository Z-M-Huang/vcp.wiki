# Standards Overview

VCP includes 18 standards organized into 5 scopes. All standards are fetched at runtime from the [manifest](https://github.com/Z-M-Huang/vcp/blob/main/standards/manifest.json) — no local copy is needed.

## How Standards Are Loaded

1. Skills (or the shared TypeScript module) fetch `manifest.json` from GitHub
2. The manifest's `standards` array lists all available standards with metadata
3. Standards are filtered based on the project's `.vcp.json` scopes and compliance settings
4. Each applicable standard is fetched individually from `{standards_base_url}{path}`
5. The `## Rules` section is extracted from each standard

## Standards by Scope

### Core (7 standards, applies: always)

These standards apply to **every** VCP-configured project regardless of scope settings.

| ID | Severity | Title | Description |
|----|----------|-------|-------------|
| `core-security` | critical | Security | Input validation, output encoding, parameterized queries, secrets management, cryptography, authentication, authorization, deserialization, data protection |
| `core-dependency-management` | critical | Dependency Management | Lockfile hygiene, version pinning, package verification, slopsquatting detection, supply chain tools |
| `core-architecture` | high | Architecture | Single responsibility, separation of concerns, dependency direction, layer boundaries |
| `core-root-cause-analysis` | high | Root Cause Analysis | Fix at the right level, trace to origin, break the death spiral |
| `core-code-quality` | high | Code Quality | Consistency, duplication elimination, dead code removal, naming conventions |
| `core-error-handling` | high | Error Handling | Edge cases, boundary validation, structured errors, never swallow errors |
| `core-testing` | high | Testing | Test real behavior, meaningful assertions, edge cases, no mock-only tests |

### Web Frontend (3 standards, applies: web-frontend)

| ID | Severity | Title | Description |
|----|----------|-------|-------------|
| `web-frontend-security` | critical | Frontend Security | XSS prevention, CSP, CORS, auth token handling, iframe sandboxing |
| `web-frontend-structure` | high | Frontend Structure | Component organization, state management, folder conventions |
| `web-frontend-performance` | medium | Frontend Performance | Bundle discipline, lazy loading, code splitting, rendering optimization |

### Web Backend (3 standards, applies: web-backend)

| ID | Severity | Title | Description |
|----|----------|-------|-------------|
| `web-backend-security` | critical | Backend Security | Injection prevention, authentication, authorization, secrets management, rate limiting, SSRF |
| `web-backend-structure` | high | Backend Structure | HTTP/business logic separation, service layers, middleware conventions |
| `web-backend-data-access` | high | Backend Data Access | Query safety, migration patterns, connection management, ORM usage |

### Database (2 standards, applies: database)

| ID | Severity | Title | Description |
|----|----------|-------|-------------|
| `database-encryption` | critical | Database Encryption | TDE, column-level encryption, key management, PII protection |
| `database-schema-security` | high | Database Schema Security | Row-level security, data classification, audit triggers, masking |

### Compliance (3 standards, applies: compliance:{framework})

These are only loaded when the corresponding compliance framework is configured in `.vcp.json`.

| ID | Severity | Applies When | Description |
|----|----------|-------------|-------------|
| `compliance-gdpr` | critical | `"gdpr"` in compliance | Data deletion, retention, consent, PII handling, CCPA/CPRA |
| `compliance-pci-dss` | critical | `"pci-dss"` in compliance | Tokenization, card masking, CDE isolation, PCI DSS v4.0 |
| `compliance-hipaa` | critical | `"hipaa"` in compliance | PHI encryption, audit logging, retention, minimum necessary |

## Severity Levels

| Severity | Meaning | Examples |
|----------|---------|---------|
| **critical** | Security vulnerabilities or compliance violations | SQL injection, hardcoded secrets, missing encryption |
| **high** | Architectural violations that cause long-term damage | SRP violations, layer bleeding, missing error handling |
| **medium** | Quality issues that accumulate over time | Code duplication, naming inconsistency, bundle bloat |
| **low** | Minor style or convention issues | (None currently — all standards are medium or above) |

## Cross-References

Standards reference each other and external resources:
- **OWASP Top 10:2025** — Web application security risks
- **OWASP ASVS v5.0** — Application security verification
- **CWE (Common Weakness Enumeration)** — Vulnerability taxonomy
- **OpenSSF** — Open source security guidance

## Viewing Standards

All standards are in the [`standards/`](https://github.com/Z-M-Huang/vcp/tree/main/standards) directory of the repository:

- [`standards/core/`](https://github.com/Z-M-Huang/vcp/tree/main/standards/core)
- [`standards/web-frontend/`](https://github.com/Z-M-Huang/vcp/tree/main/standards/web-frontend)
- [`standards/web-backend/`](https://github.com/Z-M-Huang/vcp/tree/main/standards/web-backend)
- [`standards/database/`](https://github.com/Z-M-Huang/vcp/tree/main/standards/database)
- [`standards/compliance/`](https://github.com/Z-M-Huang/vcp/tree/main/standards/compliance)

See [[Standards Format Specification]] for the structure and writing guidelines.
