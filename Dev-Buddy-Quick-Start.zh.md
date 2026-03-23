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

## 9 个 Skills

| 类别 | Skills |
|------|--------|
| **阶段 Skills** | `/dev-buddy-requirements`, `/dev-buddy-plan`, `/dev-buddy-review`, `/dev-buddy-implement`, `/dev-buddy-rca` |
| **工具** | `/dev-buddy-once`, `/dev-buddy-chatroom`, `/dev-buddy-config`, `/dev-buddy-create-prompt` |

## 第一个功能

```bash
/dev-buddy-requirements 添加 JWT 用户认证
/dev-buddy-plan
/dev-buddy-review --plan
/dev-buddy-implement
/dev-buddy-review --code
```

## 第一个 Bug 修复

```bash
/dev-buddy-rca 邮箱含加号时登录报500错误
/dev-buddy-requirements
/dev-buddy-plan
/dev-buddy-implement
```

## 配置

```bash
/dev-buddy-config  # 打开 Web 配置门户
```

## 下一步

- [[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]
- [[Stage Skills 指南|Dev-Buddy-Stage-Skills.zh]]
- [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets.zh]]
- [[系统提示词参考|Dev-Buddy-System-Prompts-Reference.zh]]
