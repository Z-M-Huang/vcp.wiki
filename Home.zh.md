# VCP — Vibe Coding Protocol

**多 AI 开发阶段编排，内置安全执行。**

VCP 是一套协议，包含**三个 Claude Code 插件**，通过结构化开发阶段编排多个 AI 模型，并以实时拦截的方式执行 41 项安全和质量标准。

## 插件

| 插件 | 用途 | 组件 |
|------|------|------|
| **Dev Buddy** | 模块化多 AI 阶段编排，基于执行器架构 | 9 skills, 6 系统提示词 |
| **VCP** | 标准执行 — 安全、架构、质量扫描 | 10 skills, 1 agent, 4 hooks |
| **MCP Doc** | 文档清单生成器 | 5 skills |

## 快速开始

```bash
# 安装插件
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@vcp
/plugin install vcp@dev-buddy

# 初始化项目
/vcp-init

# 收集需求
/dev-buddy-requirements 添加用户认证功能

# 创建计划
/dev-buddy-plan

# TDD 实现
/dev-buddy-implement
```

## Dev Buddy 核心概念

```
系统提示词 + AI 预设 + 模型 = 执行器 (Executor)
执行器分配到阶段 (Stage)
Stage Skill 运行执行器并执行防漂移机制
```

| Skill | 命令 | 用途 |
|-------|------|------|
| 需求 | `/dev-buddy-requirements` | 带溯源的需求收集 |
| 规划 | `/dev-buddy-plan` | 含 TDD 测试用例的实现计划 |
| 评审 | `/dev-buddy-review` | 计划评审 (`--plan`) 或代码评审 (`--code`) |
| 实现 | `/dev-buddy-implement` | TDD 循环实现 |
| 根因分析 | `/dev-buddy-rca` | Bug 诊断（仅诊断） |
| 创建提示词 | `/dev-buddy-create-prompt` | 创建自定义系统提示词 |
| 单次任务 | `/dev-buddy-once` | 使用任意 AI 提供商执行单次任务 |
| 聊天室 | `/dev-buddy-chatroom` | 多 AI 竞争辩论 |
| 配置 | `/dev-buddy-config` | Web 配置门户 |

## Wiki 目录

### Dev Buddy 插件
- **[[Dev Buddy 快速入门|Dev-Buddy-Quick-Start.zh]]**
- **[[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]**
- **[[Stage Skills 指南|Dev-Buddy-Stage-Skills.zh]]**
- **[[AI Provider Presets|Dev-Buddy-AI-Provider-Presets.zh]]**
- **[[系统提示词参考|Dev-Buddy-System-Prompts-Reference.zh]]**
- **[[Chatroom|Dev-Buddy-Chatroom.zh]]**
