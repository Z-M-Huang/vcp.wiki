# MCP Doc 快速入门

## 什么是 MCP Doc？

MCP Doc 是一个 Claude Code 插件，用于索引项目中的现有文档，并通过 [git-doc-mcp](https://github.com/Z-M-Huang/git-doc-mcp) MCP 服务器对外提供服务。它会扫描 README、架构文档、ADR 及其他 Markdown 文件，然后创建一个可搜索的 manifest，让 AI 助手无需手动查找即可发现、搜索和阅读文档。

主要功能：
- **文档索引** — 扫描项目并创建 `.mcp/manifest.yml`，为每个文档文件生成资源条目
- **内嵌搜索工具** — 生成 `search_docs`、`get_applicable_docs` 和 `get_doc_tree` 工具，并内嵌搜索索引
- **覆盖率分析** — 识别未编写文档的目录，按优先级提供建议
- **AI 生成 README** — 为缺少文档的目录生成结构化文档，支持逐一审核
- **自定义工具** — 创建按标签、作用域、团队或自定义逻辑过滤文档的项目专属 MCP 工具

## 前提条件

- **[Claude Code](https://code.claude.com/)** — Anthropic 的 Claude CLI 工具
- **[git-doc-mcp](https://github.com/Z-M-Huang/git-doc-mcp)** v0.2.1+ — 用于提供 manifest 服务的 MCP 服务器（服务器启动时会通过 `npx` 自动安装）

## 第一步：安装插件

```bash
# 1. 添加 VCP 市场（如果尚未添加）
/plugin marketplace add Z-M-Huang/vcp

# 2. 安装 MCP Doc 插件
/plugin install vcp@mcp-doc
```

## 第二步：初始化

运行初始化 Skill 扫描项目并创建 manifest：

```
/mcp-doc-init
```

初始化过程将：
1. 扫描项目中的文档文件（`*.md`、`*.rst`，以及 README 和 ADR 等优先文件）
2. 自动排除构建产物和依赖目录（node_modules、dist、__pycache__ 等）
3. 展示扫描结果摘要并询问项目名称
4. 生成 `.mcp/manifest.yml`，包含每个文档文件的资源条目
5. 在 `.mcp/actions/` 目录下生成内嵌搜索索引的 action 脚本
6. 创建或更新 `.mcp.json`，添加 git-doc-mcp 服务器配置

初始化完成后，项目结构如下：

```
your-project/
├── .mcp/
│   ├── manifest.yml          # git-doc-mcp manifest
│   └── actions/
│       ├── search-docs.js    # 关键词 + 章节级搜索
│       ├── get-doc-tree.js   # 可过滤的文档树
│       └── get-applicable-docs.js  # 路径 -> 相关文档查询
└── .mcp.json                 # MCP 服务器配置
```

对于大型项目（50+ 个文档文件），init Skill 会询问扫描范围 — 你可以索引所有文件、指定包含路径，或按 CODEOWNERS 过滤。

## 第三步：为未编写文档的目录生成文档

检查覆盖率并在缺少文档的地方生成文档：

```
# 查看哪些目录缺少文档
/mcp-doc-scan

# 为特定目录生成 README
/mcp-doc-generate src/api

# 为所有未编写文档的目录生成 README（逐一审核）
/mcp-doc-generate all
```

每个生成的 README 在写入前都会展示给你审核，你可以选择接受、编辑或跳过。

## 第四步：验证

初始化完成后，验证 MCP 服务器是否正常工作：

1. **重启 Claude Code**（或重启 MCP 服务器），使其加载新的 `.mcp.json` 配置
2. **测试搜索工具** — 让 AI 搜索文档：
   ```
   搜索我项目文档中关于"认证"的内容
   ```
3. **测试路径查询** — 查看哪些文档与某个文件相关：
   ```
   哪些文档适用于 src/api/routes/users.ts？
   ```
4. **测试文档树** — 查看覆盖率状态：
   ```
   展示这个项目的文档树
   ```

如果工具正常工作，AI 将从你的索引文档中返回结果。

## 下一步

- **[[MCP Doc Skill 参考|MCP-Doc-Skills-Reference.zh]]** — 全部 5 个 Skill 的详细文档，包含参数、输出格式和示例
- 添加或修改文档文件后，运行 `/mcp-doc-sync` 保持 manifest 同步
- 运行 `/mcp-doc-add-tool` 创建适合项目的自定义 MCP 工具（按标签、作用域、团队等过滤）
