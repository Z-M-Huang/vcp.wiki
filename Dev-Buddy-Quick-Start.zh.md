# Dev Buddy 快速入门

## 什么是 Dev Buddy？

Dev Buddy 是一个用于**模块化多 AI 阶段编排**的 Claude Code 插件。它将开发工作流分解为独立的阶段（需求、规划、评审、实现、根因分析），所有阶段共写**单一计划文件**，采用 TDD 优先测试规划、悲观优先分析和 TaskManagement 进度跟踪。

## 安装

```bash
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@dev-buddy
```

## 核心概念

```
系统提示词 + AI 预设 + 模型 = 执行器
执行器分配到阶段
Stage Skill 运行执行器
```

## 10 个 Skills

| 类别 | Skills |
|------|--------|
| **流水线运行器** | `/dev-buddy-run <pipeline>` |
| **阶段 Skills** | `/dev-buddy-requirements`, `/dev-buddy-plan`, `/dev-buddy-review`, `/dev-buddy-implement`, `/dev-buddy-rca` |
| **工具** | `/dev-buddy-once`, `/dev-buddy-chatroom`, `/dev-buddy-config`, `/dev-buddy-create-prompt` |

## 第一个功能

```bash
/dev-buddy-run feature 添加 JWT 用户认证
```

这会端到端运行 `feature` 流水线：需求 -> 规划 -> 计划评审 -> 实现 -> 代码评审。流水线在计划评审和代码评审阶段暂停等待用户确认。

> **已弃用：** `/dev-buddy-feature-implement` 已弃用，将在未来版本中移除。

## 第一个 Bug 修复

```bash
/dev-buddy-run bug-fix 邮箱含加号时登录报500错误
```

这会运行 `bug-fix` 流水线：根因分析 -> 需求 -> 规划 -> 计划评审 -> 实现 -> 代码评审。

> **已弃用：** `/dev-buddy-bug-fix` 已弃用，将在未来版本中移除。

## 自定义流水线

在配置中创建自定义流水线以适应特殊工作流：

```bash
/dev-buddy-run hotfix 紧急：支付网关超时
```

`hotfix` 流水线可以跳过需求和规划：`["rca", "implementation", "code-review"]`。

## 配置

```bash
/dev-buddy-config  # 打开 Web 配置门户
```

配置文件：`~/.vcp/dev-buddy.json`（v4 格式，自动从 v3/v2 迁移）。

## 下一步

- [[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]
- [[Stage Skills 指南|Dev-Buddy-Stage-Skills.zh]]
- [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets.zh]]
- [[系统提示词参考|Dev-Buddy-System-Prompts-Reference.zh]]
