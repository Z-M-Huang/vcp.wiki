# VCP — Vibe Coding Protocol

**多 AI 开发 pipeline，内置安全执行。**

VCP 是一套协议，包含**两个 Claude Code 插件**，通过结构化开发 pipeline 编排多个 AI 模型，并以实时拦截的方式执行 41 项安全和质量标准。它针对的是已被记录在案的 [AI 生成代码安全漏洞率高出 2.74 倍](https://www.coderabbit.ai/whitepapers/state-of-AI-vs-human-code-generation-report) 以及其他系统性质量问题。

## 插件

| 插件 | 用途 | Skill | Hook |
|------|------|-------|------|
| **Dev Buddy** | 多 AI pipeline 编排 —— 需求、规划、评审、实现、chatroom | 6 个 skill | 2 个 hook |
| **VCP** | 标准执行 —— 安全、架构、质量扫描 | 10 个 skill, 1 个 agent | 4 个 hook |

## 快速开始

```bash
# 1. 添加 VCP marketplace
/plugin marketplace add Z-M-Huang/vcp

# 2. 安装 VCP 插件（标准执行）
/plugin install vcp@vcp

# 3. 安装 Dev Buddy 插件（多 AI pipeline）
/plugin install vcp@dev-buddy

# 4. 初始化项目（VCP）
/vcp-init

# 5. 运行首次审计
/vcp-audit src/

# 6. 启动功能开发 pipeline（Dev Buddy）
/dev-buddy-feature-implement 添加用户认证
```

完整安装指南请参阅 [[Getting Started.zh]]，包括预装所有依赖的 [Docker 方式](https://github.com/Z-M-Huang/vcp/blob/main/docker/README.md)。

## Dev Buddy 的功能

Dev Buddy 编排多 AI pipeline，用于功能开发和 bug 修复：

| Pipeline | 阶段数 | 流程 |
|----------|--------|------|
| **功能开发**（`/dev-buddy-feature-implement`） | 默认 9 个 | 团队需求收集 → 规划 → 计划评审 → 实现 → 代码评审 |
| **Bug 修复**（`/dev-buddy-bug-fix`） | 默认 7 个 | 顺序 RCA → 汇总 → 验证 → 最小化修复 → 代码评审 |

Pipeline 使用基于任务的执行（`blockedBy` 依赖）来防止阶段跳过，并支持可配置阶段和多种 AI provider（Claude subscription、API、Codex 等 CLI 工具）。

详情请参阅 [[Dev Buddy 快速入门|Dev-Buddy-Quick-Start.zh]]。

## VCP 的功能

VCP 通过三个互补层来执行标准：

| 层级 | 机制 | 触发时机 |
|------|------|----------|
| **主动上下文注入** | `SessionStart` hook + `/vcp-context` skill | 会话启动时及按需触发 |
| **按需扫描** | 10 个扫描 skill | 手动运行时 |
| **实时拦截** | `security-gate.ts` hook | 每次 Write/Edit/Bash 调用时 |

详情请参阅 [[Three‐Layer Enforcement Model.zh]]。

## 概览

### Dev Buddy 插件
- **6 个 skill** —— `/dev-buddy-feature-implement`、`/dev-buddy-bug-fix`、`/dev-buddy-chatroom`、`/dev-buddy-once`、`/dev-buddy-config`、`/dev-buddy-manage-presets`
- **8 个 agent** —— requirements-gatherer、planner、plan-reviewer、implementer、code-reviewer、phased-reviewer、root-cause-analyst、cli-executor
- **2 个 hook** —— `guidance-hook.ts`（UserPromptSubmit）、`review-validator.ts`（SubagentStop）
- **可配置 pipeline**，支持多 provider（subscription、API、CLI）

### VCP 插件
- **41 项标准**，覆盖 12 个作用域 —— 安全、架构、质量、数据访问、移动端、桌面端、CLI、DevOps、智能体 AI 和合规
- **10 个 skill** —— `/vcp-init`、`/vcp-context`、`/vcp-config`、`/vcp-audit`、`/vcp-dependency-check`、`/vcp-pre-commit-review`、`/vcp-root-cause-check`、`/vcp-review-tests`、`/vcp-coverage-gaps`、`/vcp-test-plan`
- **1 个 agent** —— `migration-planner`（分阶段修复规划）
- **4 个 hook** —— `security-context.ts`（SessionStart）、`security-gate.ts`（PreToolUse）、`test-quality-warning.ts`（PostToolUse）、`stop-reminder.ts`（Stop）
- **21 个正则模式**，实时拦截 9 类 CWE 漏洞

## Wiki 目录

### 指南（从这里开始）
- **[[首次配置指南|First-Time-Setup-Guide.zh]]** —— 从安装到首次运行的逐步指南
- **[[配置工作原理|How-Configuration-Works.zh]]** —— 每个设置的下游效果和决策指导
- **[[配置方案|Configuration-Recipes.zh]]** —— 个人开发、团队、合规、预算等场景的配置示例
- **[[Web 门户指南|Web-Portal-Guide.zh]]** —— Dev Buddy Web 门户逐标签页指南
- **[[运行第一个流水线|Running-Your-First-Pipeline.zh]]** —— 每个阶段的预期和交互方式
- **[[日常 VCP 工作流|Daily-VCP-Workflow.zh]]** —— 何时使用哪个技能，推荐日常流程
- **[[故障排除|Troubleshooting.zh]]** —— 常见错误、调试模式、产物解读、恢复方法

### Dev Buddy 插件
- **[[Dev Buddy 快速入门|Dev-Buddy-Quick-Start.zh]]** —— 安装、首次 pipeline 运行
- **[[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]** —— Pipeline 阶段、provider、模型
- **[[功能开发 Pipeline|Dev-Buddy-Feature-Pipeline.zh]]** —— 团队需求、计划评审、代码评审
- **[[Bug 修复 Pipeline|Dev-Buddy-Bug-Fix-Pipeline.zh]]** —— RCA、汇总、最小化修复
- **[[AI Provider Presets|Dev-Buddy-AI-Provider-Presets.zh]]** —— Subscription、API 和 CLI preset
- **[[Agent 参考|Dev-Buddy-Agents-Reference.zh]]** —— 全部 8 种 agent 类型
- **[[分步评审|Dev-Buddy-Phased-Reviews.zh]]** —— 逐步实现评审
- **[[Dev Buddy Hooks|Dev-Buddy-Hooks-Reference.zh]]** —— Guidance hook 和 review validator
- **[[Chatroom|Dev-Buddy-Chatroom.zh]]** —— 多模型讨论，用于协作创意

### VCP 插件
- **[[Getting Started.zh]]** —— 安装、初始化、首次扫描
- **[[Configuration.zh]]** —— `.vcp/config.json` schema、作用域、合规、忽略规则
- **[[Skills Reference.zh]]** —— 全部 10 个 skill 的用法、选项和输出格式
- **[[Three‐Layer Enforcement Model.zh]]** —— 主动上下文注入、扫描和拦截如何协同工作
- **[[Hooks Reference.zh]]** —— 全部 4 个 hook 的触发条件、行为和退出码
- **[[Security Gate Patterns.zh]]** —— 全部 21 个正则模式，覆盖 9 类 CWE
- **[[Shared Modules.zh]]** —— `vcp-context-core.ts`、`resolve-config.ts`、`generate-context.ts`

### 标准
- **[[Standards Overview.zh]]** —— 按作用域组织的全部 41 项标准
- **[[Standards Format Specification.zh]]** —— 如何编写符合 VCP 规范的标准

### 项目
- **[[Roadmap.zh]]** —— 当前状态和计划功能
- **[[FAQ.zh]]** —— 常见问题与故障排查
- **[[Contributing.zh]]** —— 如何报告问题、提议标准和提交 PR
- **[[Known Limitations.zh]]** —— VCP 目前能做和不能做的事
