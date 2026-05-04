# Dev Buddy 快速入门

Dev Buddy 是 VCP 的多 AI Ralph 工作流插件。它包含 11 个 skill、8 个 stage definition、7 个 role prompt，并且没有 hook。

## 安装

Claude：

```text
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@dev-buddy
```

Codex：

```bash
git clone https://github.com/Z-M-Huang/vcp ~/.codex/plugins/vcp
cd ~/.codex/plugins/vcp
bun install
codex
```

## 配置

```text
/dev-buddy-config
```

Codex 使用 `$dev-buddy-config`。

门户管理：
- `~/.vcp/dev-buddy.json` v5
- `~/.vcp/ai-presets.json` v2
- 内置和自定义系统提示词

## 运行 Ralph

Claude 生产路径：

```text
/dev-buddy-ralph 添加基于 JWT 的用户认证
```

Codex skill 调用：

```text
$dev-buddy-ralph 添加基于 JWT 的用户认证
```

v0.6.0 中，真正执行 LLM 的生产 Ralph 路径仍是 Claude stage-skill 工作流。Dev Buddy MCP server 暴露跨宿主骨架路径（`ralph_start`、`ralph_next`、`ralph_list`、`ralph_health`），在 `.vcp/ralph/<run-id>/` 下持久化状态，但还不会执行 LLM step 工作。

## 工作流形状

```text
Discovery -> Requirements+UAT -> Decomposition -> Plan-lint -> Build -> Code Review -> UAT
```

- Discovery、Requirements、Decomposition 后有用户检查点。
- Plan-lint 在消耗构建尝试前验证红测和反压命令。
- Build 通过 `build-loop-runner.ts` 逐单元执行。
- 可选 `unit-review` 在单元通过机械反压后运行。
- Code Review 和 UAT 可以把工作打回 Build。

## Skill 列表

| Skill | 用途 |
|-------|------|
| `/dev-buddy-ralph` | 完整 Ralph 编排器 |
| `/dev-buddy-discover` | 代码库和运行应用 discovery |
| `/dev-buddy-requirements` | 验收标准和 UAT 设计 |
| `/dev-buddy-decompose` | 单元计划分解 |
| `/dev-buddy-plan-lint` | 分解结果验证 |
| `/dev-buddy-build` | 逐单元实现 |
| `/dev-buddy-code-review` | 多 AI 语义评审 |
| `/dev-buddy-uat` | UAT 执行 |
| `/dev-buddy-once` | 通过一个 preset 执行一个任务 |
| `/dev-buddy-chatroom` | 多 AI 辩论 |
| `/dev-buddy-config` | Web 门户 |

## 下一步

- [[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]
- [[Stage Skills 指南|Dev-Buddy-Stage-Skills.zh]]
- [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets.zh]]
- [[Web 门户指南|Web-Portal-Guide.zh]]
