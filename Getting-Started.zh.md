# 快速开始

## 前置条件

- **Bun** — VCP hooks、工作流脚本和插件 MCP server 都需要。
- **Claude Code** 或 **OpenAI Codex CLI v0.124.0+**。
- 可选：Docker 镜像 `zhironghuang/vcp:latest`，内置 Claude Code、Codex CLI、Gemini CLI、Bun 和常用开发工具。

## Claude Code 安装

```text
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@vcp
/plugin install vcp@dev-buddy
/plugin install vcp@mcp-doc
```

初始化项目：

```text
/vcp-init
/vcp-audit src/
```

## Codex CLI 安装

```bash
git clone https://github.com/Z-M-Huang/vcp ~/.codex/plugins/vcp
cd ~/.codex/plugins/vcp
bun install

cd /path/to/your/project
codex
```

在 Codex 中：

```text
$skills
/mcp
$vcp-init
$vcp-audit src/
```

Codex 读取 `.codex-plugin/plugin.json` 和插件本地 `.mcp.json`。如果 MCP server 没出现在 `/mcp` 中，参考 [`docs/codex-install.md`](https://github.com/Z-M-Huang/vcp/blob/main/docs/codex-install.md)，在 `~/.codex/config.toml` 中加入绝对路径的 `mcp_servers` 配置。

## `/vcp-init` 会创建什么

全局配置：

```json
{
  "$schema": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/schemas/vcp-global.schema.json",
  "standards_url": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/standards/manifest.json",
  "pluginRoot": "/absolute/path/to/plugins/vcp",
  "debug": false,
  "defaults": {}
}
```

项目配置：

```json
{
  "$schema": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/schemas/vcp.schema.json",
  "version": "1.0",
  "scopes": {
    "web-frontend": true,
    "web-backend": true,
    "database": false
  },
  "compliance": [],
  "frameworks": ["react", "express"],
  "exclude": ["node_modules/**", "dist/**"],
  "severity": "medium",
  "ignore": [],
  "pluginRoot": "/absolute/path/to/plugins/vcp"
}
```

`pluginRoot` 保留给 legacy launcher 路径；MCP server 也提供 `detect_installation`、`validate_plugin_root` 和 `resolve_config`。

## 首次 VCP 检查

```text
/vcp-context              # 或 $vcp-context
/vcp-dependency-check     # 或 $vcp-dependency-check
/vcp-pre-commit-review    # 或 $vcp-pre-commit-review
```

## Dev Buddy 首次运行

Claude 生产路径：

```text
/plugin install vcp@dev-buddy
/dev-buddy-config
/dev-buddy-ralph 添加基于 JWT 的用户认证
```

Codex 路径：

```text
$dev-buddy-config
$dev-buddy-ralph 添加基于 JWT 的用户认证
```

v0.6.0 中 Dev Buddy MCP 工具（`ralph_start`、`ralph_next`、`ralph_list`、`ralph_health`）会在 `.vcp/ralph/<run-id>/` 下持久化和推进骨架状态；真正执行 LLM 的生产 Ralph 工作流仍是 Claude stage-skill 路径，直到 MCP step handler 完成移植。

## Docker 设置

```bash
git clone https://github.com/Z-M-Huang/vcp.git
cd vcp/docker
cp .env.example .env
docker compose up -d
docker exec -it vcp-docker bash
```

默认 compose 文件通过 `HOST_CLAUDE_DATA_DIR` 持久化 Claude 数据。Codex 使用 `/home/devuser/.codex`；如果需要在删除容器后保留 Codex 插件数据，请单独挂载该路径。

## 下一步

- [[配置|Configuration.zh]]
- [[Skill 参考|Skills-Reference.zh]]
- [[Dev Buddy 快速入门|Dev-Buddy-Quick-Start.zh]]
- [[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]
- [[MCP Doc 快速入门|MCP-Doc-Quick-Start.zh]]
