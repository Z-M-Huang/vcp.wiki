# VCP — Vibe Coding Protocol

**多 AI 开发阶段编排，内置安全执行。**

VCP 是一套协议，包含**三个 Claude Code 插件**，通过结构化开发阶段编排多个 AI 模型，并以实时拦截的方式执行 41 项安全和质量标准。

## 插件

| 插件 | 用途 | 组件 |
|------|------|------|
| **Dev Buddy** | 多 AI 阶段编排，Ralph 循环架构 | 10 skills, 6 阶段定义, 6 角色提示词 |
| **VCP** | 标准执行 — 安全、架构、质量扫描 | 10 skills, 1 agent, 4 hooks |
| **MCP Doc** | 文档清单生成器 | 5 skills |

## 快速开始

```bash
# 1. 添加 VCP 市场
/plugin marketplace add Z-M-Huang/vcp

# 2. 安装插件
/plugin install vcp@vcp
/plugin install vcp@dev-buddy
/plugin install vcp@mcp-doc

# 3. 初始化项目（VCP）
/vcp-init

# 4. 运行首次审计
/vcp-audit src/

# 5. 使用 Ralph 循环构建功能
/dev-buddy-ralph 添加用户认证
```

详见 [[快速入门|Getting-Started.zh]]。

## Dev Buddy 核心概念

Dev Buddy 使用 **Ralph 循环架构**——6 个阶段，两个嵌套循环：

```
阶段定义 + 角色提示词 + AI 预设 + 模型 = 执行器 (Executor)
执行器分配到阶段 (discovery, requirements, decomposition, build, code review, UAT)
Stage Skill 分发执行器并执行结构化约束
```

| Skill | 命令 | 用途 |
|-------|------|------|
| Ralph | `/dev-buddy-ralph` | 完整功能开发——串联全部 6 个阶段，包含循环逻辑 |
| Discover | `/dev-buddy-discover` | 探索代码库和运行中的应用 |
| Requirements | `/dev-buddy-requirements` | 定义验收标准 + 设计 UAT 场景 |
| Decompose | `/dev-buddy-decompose` | 将功能拆分为小的可测试单元 |
| Build | `/dev-buddy-build` | 全新上下文逐单元实现，带反压 |
| Code Review | `/dev-buddy-code-review` | 多 AI 语义漂移检测，带 AC 追踪 |
| UAT | `/dev-buddy-uat` | 执行 UAT 测试和完整反压 |
| Once | `/dev-buddy-once` | 使用任意 AI 提供商执行单次任务 |
| Chatroom | `/dev-buddy-chatroom` | 多 AI 竞争辩论 |
| Config | `/dev-buddy-config` | Web 配置门户 |

**防漂移执行栈：** 单元计划提示词、机械反压、编排器验证、多 AI 代码评审、UAT、用户检查点、TaskManagement、磁盘上的计划文件。

详见 [[Dev Buddy 快速入门|Dev-Buddy-Quick-Start.zh]]。

## VCP 核心概念

VCP 通过三个互补层执行标准：

| 层 | 机制 | 时机 |
|----|------|------|
| **主动上下文** | `SessionStart` hook + `/vcp-context` skill | 会话启动时和按需 |
| **按需扫描** | 10 个 skills | 运行时 |
| **实时拦截** | `security-gate.ts` hook | 每次 Write/Edit/Bash 调用 |

详见 [[三层执行模型|Three‐Layer-Enforcement-Model.zh]]。

## 概览

### Dev Buddy 插件
- **10 个 skills** — ralph, discover, requirements, decompose, build, code-review, uat, once, chatroom, config
- **6 个阶段定义** — discovery, ralph-requirements, decomposition, ralph-build, ralph-code-review, ralph-uat
- **6 个角色提示词** — discoverer, ralph-requirements-analyst, decomposer, unit-builder, ralph-code-reviewer, uat-evaluator
- **Ralph 循环架构** — 2 个嵌套循环（build 内循环、UAT 外循环），基于单元的分解
- **多提供商支持** — Anthropic 订阅、API（Anthropic/OpenAI 兼容）、CLI 工具（Codex）
- **结构化约束** — API 执行器的 `--allowed-tools`、阶段门控 hook、TaskManagement

### VCP 插件
- **41 项标准**，涵盖 12 个范围
- **10 个 skills** — audit, dependency-check, pre-commit-review, review-tests, coverage-gaps, test-plan, root-cause-check, config, context, init
- **1 个 agent** — `migration-planner`（分阶段修复规划）
- **4 个 hooks** — security-context, security-gate（21 个正则模式、9 个 CWE）、test-quality-warning、stop-reminder

## Wiki 目录

### 指南
- **[[首次设置指南|First-Time-Setup-Guide.zh]]**
- **[[配置工作原理|How-Configuration-Works.zh]]**
- **[[配置方案|Configuration-Recipes.zh]]**
- **[[Web 门户指南|Web-Portal-Guide.zh]]**
- **[[日常 VCP 工作流|Daily-VCP-Workflow.zh]]**
- **[[故障排除|Troubleshooting.zh]]**

### Dev Buddy 插件
- **[[Dev Buddy 快速入门|Dev-Buddy-Quick-Start.zh]]**
- **[[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]**
- **[[Stage Skills 指南|Dev-Buddy-Stage-Skills.zh]]**
- **[[AI Provider Presets|Dev-Buddy-AI-Provider-Presets.zh]]**
- **[[系统提示词参考|Dev-Buddy-System-Prompts-Reference.zh]]**
- **[[Chatroom|Dev-Buddy-Chatroom.zh]]**

### VCP 插件
- **[[配置|Configuration.zh]]**
- **[[Skills 参考|Skills-Reference.zh]]**
- **[[三层执行模型|Three‐Layer-Enforcement-Model.zh]]**
- **[[Hooks 参考|Hooks-Reference.zh]]** — VCP hooks（4 个）和 Dev Buddy hooks（3 个）
- **[[Security Gate 模式|Security-Gate-Patterns.zh]]**
- **[[共享模块|Shared-Modules.zh]]**

### 标准
- **[[标准概览|Standards-Overview.zh]]**
- **[[标准格式规范|Standards-Format-Specification.zh]]**

### 项目
- **[[路线图|Roadmap.zh]]**
- **[[FAQ|FAQ.zh]]**
- **[[贡献|Contributing.zh]]**
- **[[已知限制|Known-Limitations.zh]]**
