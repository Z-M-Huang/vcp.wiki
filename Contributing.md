# Contributing

## Ways to Contribute

### Report a Vibe Coding Problem

Encountered a real problem caused by AI-generated code? Your experience directly informs which standards we prioritize.

[Open a problem report](https://github.com/Z-M-Huang/vcp/issues/new?template=vibe-coding-problem.yml)

The template asks for:
- Description of the problem
- Which AI tool was used
- Problem category (security, architecture, quality, etc.)
- How it manifested
- Root cause (if known)
- Whether an existing VCP standard would have caught it

### Propose a New Standard

Have an idea for a standard that would prevent a class of AI coding problems?

[Propose a standard](https://github.com/Z-M-Huang/vcp/issues/new?template=standard-proposal.yml)

Review the [[Standards Format Specification]] first to understand the required structure.

### Contribute to Existing Standards

1. Pick an open issue from the [[Roadmap]]
2. Read the issue requirements
3. Review the [[Standards Format Specification]]
4. Submit a PR

## Development Setup

### Prerequisites

- [Bun](https://bun.sh/) — for running TypeScript hooks and tests
- [Claude Code](https://code.claude.com/) — for testing skills

### Running Tests

```bash
# Run all tests
bun test plugins/vcp/

# Run security gate tests only
bun test plugins/vcp/hooks/security-gate.test.ts

# Run context core tests only
bun test plugins/vcp/lib/vcp-context-core.test.ts
```

### Testing Skills

Skills are AI-driven and tested by running them in Claude Code:

```
# Initialize VCP for the test project
/vcp-init

# Test context injection
/vcp-context

# Test scanning skills
/vcp-audit src/
/vcp-dependency-check
/vcp-pre-commit-review
```

### Project Conventions

- Standards use YAML frontmatter + markdown (see [[Standards Format Specification]])
- Every planned work item is tracked as a GitHub issue
- README.md roadmap links to issues
- Every folder has a README.md that indexes its contents

## Repository Structure

```
vcp/
├── standards/           # AI-optimized principled standards (41 across 12 scopes)
│   ├── manifest.json    # v2 manifest — indexes scope manifests
│   ├── scopes/          # Per-scope manifest files (core.json, web-backend.json, etc.)
│   ├── core-security.md # Flat: all .md files in root with {scope}-{topic}.md naming
│   ├── core-architecture.md
│   └── ...              # (41 total standard files)
├── plugins/             # Claude Code plugins
│   ├── vcp/             # VCP plugin — standards enforcement
│   │   ├── agents/      # 1 agent (migration-planner)
│   │   ├── hooks/       # 4 hooks (security-gate, security-context, test-quality-warning, stop-reminder)
│   │   ├── lib/         # Shared TypeScript modules
│   │   └── skills/      # 10 skills
│   └── dev-buddy/       # Dev Buddy plugin — multi-AI pipeline orchestration
│       ├── stages/       # 6 stage definitions (discovery, ralph-requirements, decomposition, ralph-build, ralph-code-review, ralph-uat)
│       ├── system-prompts/built-in/  # 6 role prompts (discoverer, ralph-requirements-analyst, decomposer, unit-builder, ralph-code-reviewer, uat-evaluator)
│       ├── docs/        # Review guidelines, schemas, and documentation
│       ├── scripts/     # Pipeline utilities, config server, task runners, system-prompts module
│       ├── skills/      # 9 skills
│       ├── types/       # Stage definitions and type utilities
│       └── web/         # Configuration portal (Alpine.js SPA)
├── schemas/             # JSON schemas (vcp.schema.json, dev-buddy.schema.json)
└── .claude-plugin/      # Marketplace manifest
```

## Code of Conduct

- Be specific with technical feedback
- Push back on ideas with reasoning, not just "no"
- Prioritize security over convenience
- Test your changes before submitting

## License

All contributions are under the [Apache License 2.0](https://github.com/Z-M-Huang/vcp/blob/main/LICENSE.md).
