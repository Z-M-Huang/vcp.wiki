# MCP Doc 快速入门

MCP Doc 为 git-doc-mcp 生成 `.mcp/manifest.yml`，并为项目文档创建 search/path/tree 工具。

## 安装

Claude：

```text
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@mcp-doc
```

Codex：

```bash
git clone https://github.com/Z-M-Huang/vcp ~/.codex/plugins/vcp
cd ~/.codex/plugins/vcp
bun install
codex
```

## 初始化文档

```text
/mcp-doc-init
```

Codex 使用 `$mcp-doc-init`。

创建：

```text
.mcp/
├── manifest.yml
└── actions/
    ├── search-docs.js
    ├── get-doc-tree.js
    └── get-applicable-docs.js
.mcp.json
```

插件自带的 MCP Doc guidance server 与目标项目生成的 git-doc-mcp server 是两个不同的 server；后者负责服务目标项目 manifest。

## 常用命令

| 命令 | 用途 |
|------|------|
| `/mcp-doc-init` | 扫描文档并创建 manifest/tools |
| `/mcp-doc-scan` | 报告文档覆盖缺口 |
| `/mcp-doc-generate <path|all>` | 生成缺失 README 风格文档 |
| `/mcp-doc-sync` | 文档变化后更新 manifest |
| `/mcp-doc-add-tool` | 添加自定义 manifest-backed tool |

Codex 等价命令使用 `$`。

## 宿主说明

MCP Doc 通过 `mcp-doc://prompts/<command>` 暴露 workflow prompts/resources，并提供 fallback tool `get_prompt`。Codex 用户在资源没有自动注入时应调用 `get_prompt` 或 `get_host_instructions`。

## 下一步

- [[MCP Doc Skill 参考|MCP-Doc-Skills-Reference.zh]]
- [[已知限制|Known-Limitations.zh]]
