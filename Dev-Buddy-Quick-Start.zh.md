# Dev Buddy 快速入门

## 什么是 Dev Buddy？

Dev Buddy 是一个用于**多 AI pipeline 编排**的 Claude Code 插件。它通过结构化 pipeline 协调多个 AI agent —— 需求收集、规划、评审、实现和代码评审 —— 使用基于任务的执行机制来防止阶段跳过。

主要功能：
- **功能开发 pipeline** —— 默认 9 个阶段：Requirements → Planning → Plan Reviews → Implementation → Code Reviews
- **Bug 修复 pipeline** —— 默认 7 个阶段：RCA → Consolidation → Plan Review → Implementation → Code Reviews
- **可配置阶段** —— 添加、移除或重新排列 pipeline 阶段
- **多 provider 支持** —— 使用 Claude（subscription）、API provider 或 Codex 等 CLI 工具作为评审者
- **基于任务的执行** —— `blockedBy` 依赖关系防止阶段跳过（数据驱动，而非指令驱动）
- **多模型 chatroom** —— 将话题分发给 N 个 AI 模型进行分析和共识

## 前置条件

- **[Claude Code](https://code.claude.com/)** —— Anthropic 推出的 Claude CLI 工具
- **[Bun](https://bun.sh/)** —— hook 执行和 pipeline 脚本所需
- **环境变量** —— 设置 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 以启用基于团队的需求收集（5 个专家 agent 并行探索代码库）。未设置此变量时，需求收集将回退为单 agent 模式。

## 安装

```bash
# 1. 添加 VCP marketplace（如尚未添加）
/plugin marketplace add Z-M-Huang/vcp

# 2. 安装 Dev Buddy 插件
/plugin install vcp@dev-buddy
```

## 首次功能开发 Pipeline

通过描述你想要构建的功能来启动功能开发 pipeline：

```
/dev-buddy-feature-implement 添加一个使用 JWT 令牌的用户认证系统
```

Pipeline 将执行：
1. **收集需求** —— 5 个专家队友（Technical、UX/Domain、Security、Performance、Architecture）并行探索代码库，然后 requirements-gatherer 将发现综合为用户故事
2. **制定计划** —— 架构师 agent 生成详细的实现计划
3. **评审计划** —— 顺序评审者（Sonnet → Opus → 可选 Codex）验证计划
4. **实现** —— implementer agent 编写代码
5. **评审代码** —— 顺序评审者根据验收标准验证实现

## 首次 Bug 修复

通过描述 bug 来启动 bug 修复 pipeline：

```
/dev-buddy-bug-fix 当邮箱包含加号时登录返回 500 错误
```

Pipeline 将执行：
1. **诊断** —— 多个 RCA（Root Cause Analysis）agent 独立分析 bug
2. **汇总** —— 编排器合并诊断结果（如有分歧则询问用户）
3. **验证** —— 可选的 plan review 验证诊断和修复方案
4. **修复** —— implementer 应用最小化修复
5. **评审** —— 顺序代码评审者验证修复

## 自动生效的功能

安装后，两个 hook 在 pipeline 执行期间自动运行：

| Hook | 事件 | 作用 |
|------|------|------|
| **Guidance hook** | `UserPromptSubmit` | 从 `.vcp/task/` 工件检测当前 pipeline 阶段，注入建议性指导 |
| **Review validator** | `SubagentStop` | 验证评审者输出 —— 拦截跳过验收标准验证的评审 |

## 其他 Skill

| Skill | 用途 |
|-------|------|
| `/dev-buddy-chatroom` | 多模型讨论 —— 将话题分发给 N 个 AI 模型以达成共识 |
| `/dev-buddy-config` | 启动 Web 门户以可视化配置 preset 和 pipeline 阶段 |
| `/dev-buddy-manage-presets` | 基于 CLI 的 preset 管理（列出、添加、更新、移除 AI provider） |

## 后续步骤

- **[[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]** —— 配置 pipeline 阶段、provider 和模型
- **[[功能开发 Pipeline|Dev-Buddy-Feature-Pipeline.zh]]** —— 深入了解功能开发 pipeline
- **[[Bug 修复 Pipeline|Dev-Buddy-Bug-Fix-Pipeline.zh]]** —— 深入了解 bug 修复 pipeline
- **[[AI Provider Presets|Dev-Buddy-AI-Provider-Presets.zh]]** —— 配置 Claude、API provider 和 Codex 等 CLI 工具
- **[[Chatroom|Dev-Buddy-Chatroom.zh]]** —— 多模型讨论工作流
