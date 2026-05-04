# 路线图

## 当前状态：v0.6.0

VCP v0.6.0 是跨宿主文档和运行时对齐版本：

- VCP 插件：10 个 skill、1 个 agent、4 个 hook。
- Dev Buddy 插件：11 个 skill、8 个 stage definition、7 个 role prompt、0 个 hook。
- MCP Doc 插件：5 个 skill。
- 继续支持 Claude Code marketplace manifest。
- 已提供 Codex plugin manifest 和 `.mcp.json`。
- 共享运行时代码移动到 `lib/*` workspace package。
- Dev Buddy v5 配置和持久化逐单元 JSON 状态已记录。

## 已完成

- 12 个作用域中的 41 项标准。
- VCP 三层执行模型。
- 21 个模式、覆盖 9 类 CWE 的 security gate。
- 全局/项目配置，支持合并 ignore 和全局默认值。
- Dev Buddy Ralph stage-skill 工作流，包含 plan-lint、build-actions 边界、可选 unit-review 和磁盘状态。
- 插件 MCP server 暴露 workflow prompts/resources/tools。

## 下一步

- 将 Dev Buddy MCP step handler 从骨架移植为 LLM 驱动执行。
- 增强 Codex MCP server 注册的 onboarding helper。
- v1.0 前将标准 pin 到 release tag。
- 改进 deterministic mcp-doc generate/sync runner。
- 添加自动化保持 `AGENTS.md` 和 `CLAUDE.md` 同步。

## 发布说明

在 repo release branch 合并且 GitHub release 创建之前，不要 push wiki commit。
