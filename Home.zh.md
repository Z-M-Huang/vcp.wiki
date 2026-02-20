# VCP — Vibe Coding Protocol

**AI 生成代码的主动标准执行 —— 安全、架构与质量。**

VCP 是一套协议和 Claude Code 插件，旨在让 AI 编码助手生成可维护、安全且架构合理的代码。它针对的是已被记录在案的 [AI 生成代码安全漏洞率高出 2.74 倍](https://www.coderabbit.ai/whitepapers/state-of-AI-vs-human-code-generation-report) 以及其他系统性质量问题。

## 快速开始

```bash
# 1. 添加 VCP marketplace
/plugin marketplace add Z-M-Huang/vcp

# 2. 安装插件
/plugin install vcp@vcp

# 3. 初始化项目
/vcp-init

# 4. 运行检查
/vcp-audit src/
/vcp-dependency-check
/vcp-pre-commit-review
```

完整安装指南请参阅 [[Getting Started.zh]]。

## VCP 的功能

VCP 通过三个互补层来执行标准：

| 层级 | 机制 | 触发时机 |
|------|------|----------|
| **主动上下文注入** | `SessionStart` hook + `/vcp-context` skill | 会话启动时及按需触发 |
| **按需扫描** | 7 个扫描 skill | 手动运行时 |
| **实时拦截** | `security-gate.ts` hook | 每次 Write/Edit/Bash 调用时 |

详情请参阅 [[Three‐Layer Enforcement Model.zh]]。

## 概览

- **32 项标准**，覆盖 9 个作用域 —— 安全、架构、质量、数据访问、移动端、桌面端、CLI、DevOps 和合规
- **10 个 skill** —— `/vcp-init`、`/vcp-context`、`/vcp-config`、`/vcp-audit`、`/vcp-dependency-check`、`/vcp-pre-commit-review`、`/vcp-root-cause-check`、`/vcp-review-tests`、`/vcp-coverage-gaps`、`/vcp-test-plan`
- **1 个 agent** —— `migration-planner`（分阶段修复规划）
- **4 个 hook** —— `security-context.ts`（SessionStart）、`security-gate.ts`（PreToolUse）、`test-quality-warning.ts`（PostToolUse）、`stop-reminder.ts`（Stop）
- **19 个正则模式**，实时拦截 9 类 CWE 漏洞
- **可配置** —— 通过 `.vcp.json` 设置作用域、合规框架、严重性阈值和忽略规则

## Wiki 目录

### 用户指南
- **[[Getting Started.zh]]** —— 安装、初始化、首次扫描
- **[[Configuration.zh]]** —— `.vcp.json` schema、作用域、合规、忽略规则
- **[[Skills Reference.zh]]** —— 全部 10 个 skill 的用法、选项和输出格式
- **[[FAQ.zh]]** —— 常见问题与故障排查

### 架构
- **[[Three‐Layer Enforcement Model.zh]]** —— 主动上下文注入、扫描和拦截如何协同工作
- **[[Hooks Reference.zh]]** —— 全部 4 个 hook 的触发条件、行为和退出码
- **[[Security Gate Patterns.zh]]** —— 全部 19 个正则模式，覆盖 9 类 CWE
- **[[Shared Modules.zh]]** —— `vcp-context-core.ts`、`resolve-config.ts`、`generate-context.ts`

### 标准
- **[[Standards Overview.zh]]** —— 按作用域组织的全部 32 项标准
- **[[Standards Format Specification.zh]]** —— 如何编写符合 VCP 规范的标准

### 项目
- **[[Roadmap.zh]]** —— 当前状态和计划功能
- **[[Contributing.zh]]** —— 如何报告问题、提议标准和提交 PR
- **[[Known Limitations.zh]]** —— VCP 目前能做和不能做的事
