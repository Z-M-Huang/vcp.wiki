# Roadmap

## Current Status

VCP is in active development (v0.3.0). The VCP plugin is functional with 41 standards, 10 skills, and real-time security gate enforcement. The Dev Buddy plugin adds multi-AI pipeline orchestration for feature development, bug fixing, and multi-model deliberation.

## Done

- [x] [Security](https://github.com/Z-M-Huang/vcp/issues/1) — Security-first checklist derived from OWASP Top 10 and CWE
- [x] [Architecture](https://github.com/Z-M-Huang/vcp/issues/2) — Clean architecture, SRP, separation of concerns
- [x] [Root Cause Analysis](https://github.com/Z-M-Huang/vcp/issues/3) — Decision framework for fixing bugs at the right level
- [x] [Frontend Structure](https://github.com/Z-M-Huang/vcp/issues/4) — Component organization, state management, folder conventions
- [x] [Code Quality](https://github.com/Z-M-Huang/vcp/issues/5) — Consistency, duplication elimination, dead code removal
- [x] [Frontend Security](https://github.com/Z-M-Huang/vcp/issues/6) — XSS prevention, auth token handling, CSP, CORS
- [x] [Error Handling](https://github.com/Z-M-Huang/vcp/issues/7) — Edge cases, boundary validation, structured errors
- [x] [Frontend Performance](https://github.com/Z-M-Huang/vcp/issues/8) — Bundle discipline, lazy loading, rendering optimization
- [x] [Testing](https://github.com/Z-M-Huang/vcp/issues/9) — Test real behavior, not AI assumptions
- [x] [Backend Structure](https://github.com/Z-M-Huang/vcp/issues/10) — HTTP/business logic separation, service layers
- [x] [Dependency Management](https://github.com/Z-M-Huang/vcp/issues/11) — Prevent slopsquatting and supply chain attacks
- [x] [Backend Security](https://github.com/Z-M-Huang/vcp/issues/13) — Injection prevention, auth, secrets management
- [x] [Backend Data Access](https://github.com/Z-M-Huang/vcp/issues/15) — Query safety, migration patterns, connection management
- [x] [Guard skills](https://github.com/Z-M-Huang/vcp/issues/22) — Enforcement hooks and skills (4 skills, 0 hooks)
- [x] [Audit skills](https://github.com/Z-M-Huang/vcp/issues/23) — Codebase assessment (2 skills, 1 agent)
- [x] [Testing skills](https://github.com/Z-M-Huang/vcp/issues/24) — Test quality enforcement (3 skills, 1 hook)
- [x] [GDPR & CCPA/CPRA](https://github.com/Z-M-Huang/vcp/issues/27) — Data deletion, retention, consent, PII handling
- [x] [PCI DSS v4.0](https://github.com/Z-M-Huang/vcp/issues/28) — Tokenization, card masking, CDE isolation
- [x] [HIPAA](https://github.com/Z-M-Huang/vcp/issues/29) — PHI encryption, audit logging, retention, minimum necessary
- [x] [Database Encryption](https://github.com/Z-M-Huang/vcp/issues/30) — TDE, column-level, key management
- [x] [Database Schema Security](https://github.com/Z-M-Huang/vcp/issues/31) — RLS, data classification, audit triggers, masking
- [x] [Standards Manifest](https://github.com/Z-M-Huang/vcp/issues/32) — manifest.json for AI skill discovery and routing
- [x] [Skill Routing Design](https://github.com/Z-M-Huang/vcp/issues/33) — Context detection, .vcp/config.json config, standard loading
- [x] [Proactive security context](https://github.com/Z-M-Huang/vcp/issues/34) — SessionStart hook and `/vcp-context` skill for standards injection
- [x] [CWE-22 Path Traversal](https://github.com/Z-M-Huang/vcp/issues/35) — Path canonicalization, traversal sequence blocking, allowlists
- [x] [CWE-434 File Upload](https://github.com/Z-M-Huang/vcp/issues/36) — Magic byte validation, size limits, storage outside webroot
- [x] [Mobile Security](https://github.com/Z-M-Huang/vcp/issues/37) — Keychain/KeyStore, certificate pinning, deep links, biometrics, platform config
- [x] [DevOps Security](https://github.com/Z-M-Huang/vcp/issues/38) — Containers, CI/CD pipelines, IaC, Kubernetes
- [x] [Web Accessibility](https://github.com/Z-M-Huang/vcp/issues/39) — WCAG 2.2, semantic HTML, keyboard nav, ARIA, color contrast
- [x] [API Design & Security](https://github.com/Z-M-Huang/vcp/issues/40) — REST pagination, RFC 9457 errors, GraphQL depth limiting, gRPC auth
- [x] [Realtime Communication](https://github.com/Z-M-Huang/vcp/issues/41) — WebSocket auth, origin validation, SSE resumption
- [x] [Caching Security](https://github.com/Z-M-Huang/vcp/issues/43) — Cache poisoning, cache deception, sensitive data in caches
- [x] [Desktop Security](https://github.com/Z-M-Huang/vcp/issues/44) — Electron context isolation, Tauri capabilities, IPC validation
- [x] [CLI Security & Quality](https://github.com/Z-M-Huang/vcp/issues/45) — Shell injection, argument injection, exit codes, signals, XDG
- [x] [Dev Buddy plugin](https://github.com/Z-M-Huang/vcp/issues/77) — Multi-AI pipeline orchestration with configurable stages, 6 system prompts, 0 hooks, and multi-provider support
- [x] [Accessibility Compliance](https://github.com/Z-M-Huang/vcp/issues/80) — ADA, Section 508/504, EAA, PSBAR, AODA, ACA, EN 301 549, WCAG conformance mapping
- [x] Multi-model chatroom — Standalone `/dev-buddy-chatroom` skill for multi-model deliberation with configurable participants and consensus rounds

## Up Next

- [ ] [Custom Rule Repositories](https://github.com/Z-M-Huang/vcp/issues/46) — Allow organizations to add their own VCP-compatible standards
- [ ] [Conformance Model](https://github.com/Z-M-Huang/vcp/issues/25) — MUST/SHOULD/MAY with objective pass/fail criteria
- [x] [Agentic AI Security](https://github.com/Z-M-Huang/vcp/issues/26) — 5 standards covering OWASP ASI Top 10 (ASI01–ASI10): agent security, tool security, permissions, supply chain, communication
- [ ] [Issue Triage Pipeline](https://github.com/Z-M-Huang/vcp/issues/18) — Auto-label and deduplicate community issues
- [ ] [Codex CLI Support](https://github.com/Z-M-Huang/vcp/issues/19) — Adapt standards for OpenAI Codex CLI
- [ ] [Gemini CLI Support](https://github.com/Z-M-Huang/vcp/issues/20) — Adapt standards for Google Gemini CLI
- [ ] [Migration Plan Tooling](https://github.com/Z-M-Huang/vcp/issues/21) — Analyze existing codebases against VCP (separate repo)

## Version Milestones

| Version | Target | Key Deliverables |
|---------|--------|-----------------|
| 0.1.0 | Done | Initial release — 35 standards across 11 scopes, 10 skills, 1 agent, 4 hooks, security gate (21 patterns / 9 CWEs) |
| 0.2.4 | Done | One-shot runner (`/dev-buddy-once`), CLI template validation, runtime placeholder enforcement, orchestrator `--cwd` flag, VCP-aware security analysis |
| 0.2.5 | Done | Orchestrator sequential execution enforcement, spawn/completion verification gates, JSON shape validation, requirements-gatherer defense-in-depth, agentic-ai scope (5 standards, OWASP ASI Top 10), strengthened core standards (TLS verification, framework-specific sinks, debug mode) |
| 0.2.6 | Done | Per-stage parallel reviews, session resume, accessibility compliance standard, standard reference URLs in context, API provider timeout enforcement, Docker image |
| 0.2.10 | Done | Versioned stage file naming, multi-file output directories (`user-story/`, `plan/`), lightweight API task runner, in-form preset testing, stages validation, consolidated review guidelines |
| 0.2.13 | Done | Configurable `max_output_tokens` for OpenAI presets |
| 0.2.14 | Done | Phased implementation reviews, streaming one-shot output |
| 0.2.15 | Done | Batched phased reviews with `review_interval` |
| 0.3.0 | Current | Multi-model chatroom (`/dev-buddy-chatroom`), chatroom config + web portal tab, loader semantic validation |
| 1.0.0 | TBD | Marketplace publication, pinned standard releases, conformance model |
