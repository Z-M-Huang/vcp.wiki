# 首次配置指南

新机器按这个清单配置。

## 1. 安装 Bun

```bash
curl -fsSL https://bun.sh/install | bash
bun --version
```

## 2. 选择宿主

### Claude Code

```text
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@vcp
/plugin install vcp@dev-buddy
/plugin install vcp@mcp-doc
```

### Codex CLI

```bash
git clone https://github.com/Z-M-Huang/vcp ~/.codex/plugins/vcp
cd ~/.codex/plugins/vcp
bun install
codex
```

在 Codex 中用 `$skills` 和 `/mcp` 确认插件和 MCP server 已发现。

## 3. 初始化项目

在项目根目录运行：

```text
/vcp-init    # Claude
$vcp-init    # Codex
```

这会创建 `~/.vcp/config.json` 和 `.vcp/config.json`，检测作用域，并记录插件路径。

## 4. 运行基线检查

```text
/vcp-context
/vcp-dependency-check
/vcp-audit quick
```

Codex 使用同名 `$` 命令。

## 5. 配置 Dev Buddy

```text
/dev-buddy-config
```

门户管理 `~/.vcp/dev-buddy.json` v5 和 `~/.vcp/ai-presets.json` v2。默认 Ralph pipeline：

```text
discovery -> ralph-requirements -> decomposition -> ralph-build -> ralph-code-review -> ralph-uat
```

`plan-lint` 和可选 `unit-review` 是线性 pipeline 之外的 stage definition。

## 6. 添加 Git Ignore

推荐：

```gitignore
.vcp/*.log
.vcp/plan/.state/
.vcp/plan/.archive/
.vcp/ralph/
```

如果团队需要共享 VCP 作用域、严重性和忽略设置，请提交 `.vcp/config.json`。

## 下一步

- [[快速开始|Getting-Started.zh]]
- [[配置|Configuration.zh]]
- [[Dev Buddy 快速入门|Dev-Buddy-Quick-Start.zh]]
- [[已知限制|Known-Limitations.zh]]
