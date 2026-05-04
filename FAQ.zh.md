# 常见问题

## 通用

### VCP 是什么？

VCP 是一组面向 AI 的工程标准和插件，用于在 AI 编码会话中注入上下文、扫描代码并拦截危险编辑。

### 支持哪些宿主？

VCP v0.6.0 支持 Claude Code 和 OpenAI Codex CLI。Claude 使用 slash command；Codex 使用 `$` skill 命令和 MCP 工具。

### 我需要安装三个插件吗？

不需要。只需要标准执行时安装 VCP；需要多 AI Ralph 工作流时添加 Dev Buddy；需要把项目文档索引为 MCP 资源时添加 MCP Doc。

## 设置

### Claude Code 如何安装？

```text
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@vcp
/vcp-init
```

### Codex 如何安装？

```bash
git clone https://github.com/Z-M-Huang/vcp ~/.codex/plugins/vcp
cd ~/.codex/plugins/vcp
bun install
codex
```

然后在 Codex 中运行 `$vcp-init`。

### 为什么需要 Bun？

Bun 用来运行 TypeScript hooks、工作流脚本和 MCP server binaries。

### Codex 中 MCP server 没加载怎么办？

检查 `/mcp`。如果缺失，按 [`docs/codex-install.md`](https://github.com/Z-M-Huang/vcp/blob/main/docs/codex-install.md) 在 `~/.codex/config.toml` 加入绝对路径的 `mcp_servers` 条目，然后重启 Codex。

## VCP

### 10 个 VCP skill 是哪些？

`vcp-init`、`vcp-config`、`vcp-context`、`vcp-audit`、`vcp-pre-commit-review`、`vcp-dependency-check`、`vcp-review-tests`、`vcp-coverage-gaps`、`vcp-test-plan`、`vcp-root-cause-check`。

### 可以抑制 security gate 发现吗？

可以。把 CWE 加入合并后的 ignore 列表：

```json
{ "ignore": ["CWE-798"] }
```

谨慎使用。抑制某个 CWE 会关闭该 CWE 下所有 security-gate 模式。

### 可以使用自定义标准吗？

可以。将 `~/.vcp/config.json` 或 `.vcp/config.json` 中的 `standards_url` 指向自己的 manifest URL。获取前会验证 URL。

## Dev Buddy

### v0.6.0 有什么变化？

Dev Buddy 现在有 11 个 skill、8 个 stage definition、7 个 role prompt、v5 配置、0 个 hook、持久化逐单元 JSON 状态，以及跨宿主 MCP 骨架。

### 生产 Ralph 路径是什么？

v0.6.0 中，生产功能开发使用 Claude stage-skill Ralph 路径。MCP 路径会持久化并推进骨架状态，但 step handler 还不会执行 LLM 工作。

### Dev Buddy 状态存在哪里？

Legacy stage-skill 状态：

```text
.vcp/plan/
├── ralph-{slug}.md
├── ralph/{slug}/unit-N.md
└── .state/ralph-{slug}/units/unit-N.json
```

MCP 骨架状态：

```text
.vcp/ralph/<run-id>/state.json
```

### 如何重置 stale legacy Ralph run？

归档或删除对应的 `.vcp/plan/ralph-{slug}.md`、`.vcp/plan/ralph/{slug}/` 和 `.vcp/plan/.state/ralph-{slug}/`。不要动无关的当前 run。

### 可以把 Codex 加为 reviewer 吗？

可以。在 `/dev-buddy-config` 添加 CLI 或 API preset，然后挂到 review 阶段。API preset 支持结构性工具限制；CLI preset 依赖提示词层面的约束。

## MCP Doc

### MCP Doc 会取代 git-doc-mcp 吗？

不会。MCP Doc 创建和维护 `.mcp/manifest.yml` 以及生成工具。目标项目仍由 git-doc-mcp 提供服务。
