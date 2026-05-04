# VCP — Vibe Coding Protocol

**内置安全执行的多 AI 开发流水线。**

VCP v0.6.0 提供三个支持多宿主的插件，可用于 Claude Code 和 OpenAI Codex CLI。Claude Code 通过 marketplace 安装；Codex 从 `~/.codex/plugins` 发现插件，并读取每个插件的 `.codex-plugin/plugin.json` 与 `.mcp.json`。

## 插件

| 插件 | 用途 | 组件 |
|------|------|------|
| **VCP** | 标准执行、上下文注入、实时安全门控、代码扫描 | 10 个 skill、1 个 agent、4 个 hook |
| **Dev Buddy** | Ralph 循环多 AI 功能开发工作流 | 11 个 skill、8 个 stage definition、7 个 role prompt、0 个 hook |
| **MCP Doc** | git-doc-mcp 文档 manifest 生成器 | 5 个 skill |

## 快速开始

### Claude Code

```text
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@vcp
/plugin install vcp@dev-buddy
/plugin install vcp@mcp-doc
/vcp-init
/vcp-audit src/
/dev-buddy-ralph 添加用户认证
```

### Codex CLI

```bash
git clone https://github.com/Z-M-Huang/vcp ~/.codex/plugins/vcp
cd ~/.codex/plugins/vcp
bun install

cd /path/to/project
codex
```

在 Codex 中：

```text
$vcp-init
$vcp-audit src/
$dev-buddy-ralph 添加用户认证
```

参见 [[快速开始|Getting-Started.zh]] 和 [`docs/codex-install.md`](https://github.com/Z-M-Huang/vcp/blob/main/docs/codex-install.md)。

## Dev Buddy 概览

Dev Buddy 在 v0.6.0 中的生产 Ralph 路径是 Claude stage-skill 工作流：

```text
Discovery -> Requirements+UAT -> Decomposition -> Plan-lint -> Build -> Code Review -> UAT
```

构建内循环使用不可变的 `unit-N.md` 规格，以及 `.vcp/plan/.state/ralph-{slug}/units/unit-N.json` 中的持久化 JSON 状态。`build-loop-runner.ts` 负责分发和反压 I/O；`ralph/build-actions.ts` 负责状态转换。

跨宿主 MCP Ralph 路径通过 `ralph_start`、`ralph_next`、`ralph_list`、`ralph_health` 暴露，状态位于 `.vcp/ralph/<run-id>/`。v0.6.0 中这 6 个 MCP step handler 是骨架；生产功能开发仍使用 stage-skill Ralph 路径。

参见 [[Dev Buddy 快速入门|Dev-Buddy-Quick-Start.zh]]、[[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]、[[Stage Skills 指南|Dev-Buddy-Stage-Skills.zh]]。

## VCP 概览

VCP 通过三层执行标准：

| 层 | 机制 |
|----|------|
| **主动上下文** | `security-context.ts` 和 `/vcp-context` / `$vcp-context` |
| **按需扫描** | 10 个 skill，包括 audit、dependency check、pre-commit review、test review |
| **实时拦截** | `security-gate.ts` 作用于 Write/Edit/Bash，21 个模式覆盖 9 类 CWE |

参见 [[三层执行模型|Three‐Layer-Enforcement-Model.zh]]、[[Skill 参考|Skills-Reference.zh]]、[[Hooks 参考|Hooks-Reference.zh]]、[[Security Gate 模式|Security-Gate-Patterns.zh]]。

## Wiki 内容

### 指南
- [[快速开始|Getting-Started.zh]]
- [[首次配置指南|First-Time-Setup-Guide.zh]]
- [[配置|Configuration.zh]]
- [[配置方案|Configuration-Recipes.zh]]
- [[Web 门户指南|Web-Portal-Guide.zh]]
- [[日常 VCP 工作流|Daily-VCP-Workflow.zh]]
- [[故障排除|Troubleshooting.zh]]

### Dev Buddy
- [[Dev Buddy 快速入门|Dev-Buddy-Quick-Start.zh]]
- [[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]
- [[Stage Skills 指南|Dev-Buddy-Stage-Skills.zh]]
- [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets.zh]]
- [[系统提示词参考|Dev-Buddy-System-Prompts-Reference.zh]]
- [[Chatroom|Dev-Buddy-Chatroom.zh]]

### MCP Doc
- [[MCP Doc 快速入门|MCP-Doc-Quick-Start.zh]]
- [[MCP Doc Skill 参考|MCP-Doc-Skills-Reference.zh]]

### 项目
- [[路线图|Roadmap.zh]]
- [[已知限制|Known-Limitations.zh]]
- [[常见问题|FAQ.zh]]
- [[贡献指南|Contributing.zh]]
