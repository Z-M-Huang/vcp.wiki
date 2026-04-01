# 贡献指南

## 贡献方式

### 报告 Vibe Coding 问题

在实际项目中遇到了 AI 生成代码引发的问题？你的经验将直接帮助我们确定标准的优先级。

[提交问题报告](https://github.com/Z-M-Huang/vcp/issues/new?template=vibe-coding-problem.yml)

模板会要求你提供以下信息：
- 问题描述
- 使用的 AI 工具
- 问题类别（安全、架构、质量等）
- 问题是如何表现的
- 根本原因（如果已知）
- 现有的 VCP 标准是否能够捕获该问题

### 提议新标准

有想法提出一项新标准来预防某类 AI 编码问题？

[提议标准](https://github.com/Z-M-Huang/vcp/issues/new?template=standard-proposal.yml)

请先阅读 [[Standards Format Specification.zh]] 了解所需的结构格式。

### 完善现有标准

1. 从 [[Roadmap.zh]] 中选择一个开放的 issue
2. 阅读 issue 的需求说明
3. 阅读 [[Standards Format Specification.zh]]
4. 提交 PR

## 开发环境配置

### 前置要求

- [Bun](https://bun.sh/) — 用于运行 TypeScript hooks 和测试
- [Claude Code](https://code.claude.com/) — 用于测试 skills

### 运行测试

```bash
# Run all tests
bun test plugins/vcp/

# Run security gate tests only
bun test plugins/vcp/hooks/security-gate.test.ts

# Run context core tests only
bun test plugins/vcp/lib/vcp-context-core.test.ts
```

### 测试 Skills

Skills 由 AI 驱动，需要在 Claude Code 中运行来测试：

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

### 项目规范

- 标准文件使用 YAML frontmatter + markdown 格式（参见 [[Standards Format Specification.zh]]）
- 所有计划中的工作项均以 GitHub issue 进行跟踪
- README.md 中的路线图链接到对应的 issue
- 每个目录都有一个 README.md 用于索引其内容

## 仓库结构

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
│       ├── hooks/       # 0 hooks (guidance-hook, review-validator)
│       ├── docs/        # Review guidelines and documentation
│       ├── scripts/     # Pipeline driver (7 modules), orchestrator, config server, task runners
│       ├── skills/      # 9 skills
│       ├── types/       # Stage definitions and type utilities
│       └── web/         # Configuration portal (Alpine.js SPA)
├── schemas/             # JSON schemas (vcp.schema.json, dev-buddy.schema.json)
└── .claude-plugin/      # Marketplace manifest
```

## 行为准则

- 技术反馈应当具体明确
- 反对意见应附带理由，而非仅仅说"不行"
- 安全优先于便利
- 提交前请先测试你的修改

## 许可证

所有贡献均遵循 [Apache License 2.0](https://github.com/Z-M-Huang/vcp/blob/main/LICENSE.md)。
