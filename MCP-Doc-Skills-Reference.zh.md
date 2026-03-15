# MCP Doc Skill 参考

MCP Doc 提供 **5 个 Skill** — 1 个用于初始化，1 个用于覆盖率扫描，1 个用于文档生成，1 个用于 manifest 同步，1 个用于自定义工具创建。

---

## /mcp-doc-init

**为 git-doc-mcp 初始化文档 manifest。**

### 用法

```
/mcp-doc-init
```

### 功能说明

扫描项目中的文档文件，创建 `.mcp/manifest.yml`（包含资源条目和搜索工具），在 `.mcp/actions/` 下生成 action 脚本，并在 `.mcp.json` 中配置 git-doc-mcp 服务器。

### 决策表

| manifest.yml 存在 | .mcp.json 有条目 | 操作 |
|:---:|:---:|---|
| 是 | 是 | 显示当前配置（资源数量、工具数量、服务器名称），询问是否重新配置 |
| 是 | 否 | 仅生成 `.mcp.json` |
| 否 | * | 完整初始化（扫描、索引、生成） |

### 初始化步骤

1. **检查现有配置** — 读取 `.mcp/manifest.yml` 和 `.mcp.json`
2. **扫描项目** — 查找 `**/*.md`、`**/*.rst`、doc 类 `**/*.txt`，智能排除构建产物和依赖
3. **构建文档映射** — 提取每个文件的标题、章节标题、内容摘要、作用域和标签
4. **用户确认** — 展示摘要（按类型统计文件数量、顶级目录、非 Markdown 文档）并询问项目名称
5. **生成 manifest** — 写入 `.mcp/manifest.yml`，包含资源条目（每个文档文件一个）
6. **生成工具** — 创建三个内嵌索引数据的 action 脚本，计算 SHA-256 哈希
7. **配置 MCP 服务器** — 创建或更新 `.mcp.json`，添加 git-doc-mcp 服务器条目
8. **报告** — 显示最终摘要，包含资源/工具数量和下一步操作

### 创建的文件

```
your-project/
├── .mcp/
│   ├── manifest.yml              # git-doc-mcp manifest
│   └── actions/
│       ├── search-docs.js        # 关键词 + 章节级搜索
│       ├── get-doc-tree.js       # 可过滤的文档树
│       └── get-applicable-docs.js  # 路径 -> 相关文档查询
└── .mcp.json                     # MCP 服务器配置
```

### 大型项目处理

如果发现超过 50 个文档文件或扫描超过 100 个目录，Skill 会询问如何确定范围：

| 选项 | 描述 |
|------|------|
| 扫描全部 | 索引所有找到的文档（可能生成较大的 manifest） |
| 指定包含路径 | 用户提供路径（如 `packages/my-team`、`src/api`） |
| 使用 CODEOWNERS | 按 CODEOWNERS 文件中的团队模式过滤 |
| 其他 | 用户描述自定义范围策略 |

### 排除模式

**基础排除（始终生效）：**

```
node_modules, .git, dist, build, coverage, __pycache__, .pytest_cache,
target, vendor, .venv, .next, .nuxt, .cache, .turbo, tmp, .output, out
```

**生态系统特定排除（根据项目根文件检测）：**

| 检测到的根文件 | 额外排除 |
|---|---|
| `package.json` | `node_modules/**`, `.next/**`, `.nuxt/**`, `.turbo/**` |
| `pyproject.toml` 或 `requirements.txt` | `__pycache__/**`, `.pytest_cache/**`, `.venv/**`, `venv/**`, `.mypy_cache/**` |
| `Cargo.toml` | `target/**` |
| `go.mod` | `vendor/**` |
| `pom.xml` 或 `build.gradle` | `target/**`, `build/**`, `.gradle/**` |
| `Gemfile` | `vendor/bundle/**` |

### 允许的工具

Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion

---

## /mcp-doc-scan

**扫描项目并报告文档覆盖率。**

### 用法

```
/mcp-doc-scan [path]
```

### 参数

| 参数 | 必填 | 描述 |
|------|------|------|
| `[path]` | 否 | 限定扫描的子树路径（如 `src/api`）。省略则扫描整个项目。 |

### 功能说明

将当前文件系统与 `.mcp/manifest.yml` 进行比较，识别未编写文档的目录、过期条目和缺失的索引条目。需要先运行 `/mcp-doc-init`。

### 输出格式

报告包含四个部分：

**摘要：**

```
Documentation Coverage Report
==============================
Scope: {整个项目 | 子树路径}

Total significant directories: N
Documented & indexed:          M  (X%)
Documented, not indexed:       K
Undocumented:                  J
Stale manifest entries:        S
```

**覆盖率表** — 按状态排序（过期优先，然后按优先级排列未编写文档的，最后是已编写文档的）：

| 目录 | 状态 | 优先级 | 文档文件 | 在 Manifest 中 |
|------|------|--------|----------|----------------|
| src/legacy/ | 过期 | -- | (已删除) | 是 (过期) |
| src/api/ | 未编写文档 | 关键 | -- | -- |
| src/auth/ | 已编写文档但未索引 | -- | src/auth/README.md | 否 |
| src/ | 已编写文档且已索引 | -- | src/README.md | 是 |

**非 Markdown 文档** — 列出检测到但未索引的文件（openapi.yaml、swagger.json 等）

**建议** — 按优先级排列的下一步操作和快速命令。

### 优先级

| 优先级 | 目录特征 | 示例 |
|--------|----------|------|
| **关键** | API/路由目录、入口目录、主源码目录、核心模块 | `src/api/`、`src/routes/`、`src/`、`app/`、`lib/`、`core/` |
| **高** | 业务逻辑、共享工具、认证/安全模块、数据模型 | `src/services/`、`src/utils/`、`src/auth/`、`src/models/` |
| **中** | 配置、内部/私有模块、中间件、辅助函数 | `src/config/`、`src/middleware/`、`src/helpers/` |
| **低** | 测试目录、脚本、工具、示例、测试数据 | `tests/`、`scripts/`、`tools/`、`examples/` |

### 允许的工具

Read, Glob, Grep, Bash

---

## /mcp-doc-generate

**为未编写文档的目录生成 AI 编写的文档。**

### 用法

```
/mcp-doc-generate <path>
/mcp-doc-generate all
```

### 参数

| 参数 | 必填 | 描述 |
|------|------|------|
| `<path>` | 是（或 `all`） | 要生成 README 的目录路径（如 `src/api`）。使用 `all` 为所有未编写文档的目录生成。 |

### 功能说明

分析目标目录中的源文件，生成针对人类和 AI 助手优化的结构化 README，并更新 manifest 和工具 action 脚本。

### 单路径模式

指定具体路径时：
1. 验证目录是否存在
2. 检查是否已有 README（如果有，询问是否覆盖或跳过）
3. 读取并分析源文件（优先读取入口文件，然后是导入/导出最多的文件）
4. 生成结构化 README
5. 在 `.mcp/manifest.yml` 中添加新的资源条目
6. 使用更新后的索引重新生成三个默认工具 action 脚本

### 顺序批量模式（`all`）

指定 `all` 时：
1. 扫描所有未编写文档的重要目录（与 `/mcp-doc-scan` 相同的逻辑）
2. 按优先级分组展示列表（关键、高、中、低）
3. 询问是为全部还是部分目录生成
4. **逐个**处理每个目录：
   - 分析目录
   - 生成 README
   - 展示内容供审核
   - 询问："接受、编辑还是跳过？"
5. 处理完所有目录后，一次性更新 manifest 和重新生成工具

### README 模板

生成的 README 遵循以下结构（章节根据目录内容调整）：

```markdown
# {目录名称}

{用途说明 — 这个目录做什么以及为什么存在。}

## 关键文件

| 文件 | 用途 |
|------|------|
| handler.ts | 用户端点的 HTTP 请求处理器 |
| service.ts | 用户 CRUD 操作的业务逻辑 |

## 架构

{组件之间以及与项目其他部分的关系。}

## 模式与约定

{此目录特有的编码模式。}

## 依赖

**依赖于：** {导入的内部模块}
**被使用于：** {从此处导入的模块}
**外部：** {关键的第三方包}

## 使用方式

{示例导入和常见操作。}
```

无实质内容的章节会被省略。当目录需要时会添加额外章节（`API`、`配置`、`测试`、`迁移说明`）。

### 允许的工具

Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion

---

## /mcp-doc-sync

**将 manifest 与当前项目状态同步。**

### 用法

```
/mcp-doc-sync
```

### 功能说明

将 `.mcp/manifest.yml` 与文件系统进行比较，检测变更，应用确认的更新，并重新生成默认工具 action 脚本。保留所有自定义工具。

### 变更检测

同步检测三种类型的变更：

| 类型 | 描述 | 操作 |
|------|------|------|
| **NEW** | 磁盘上存在文档文件但不在 manifest 中 | 添加资源条目 |
| **STALE** | manifest 条目引用的文件已不存在 | 移除资源条目 |
| **UPDATE** | 文件存在但标题、章节或描述已更改 | 刷新描述和索引数据 |

### 变更展示

变更以表格形式展示供用户审核：

```
| # | 类型   | 资源名称               | 路径                        | 建议操作                |
|---|--------|------------------------|-----------------------------|------------------------|
| 1 | NEW    | src_auth_readme        | src/auth/README.md          | 添加到 manifest        |
| 2 | STALE  | src_legacy_readme      | src/legacy/README.md        | 从 manifest 移除       |
| 3 | UPDATE | src_api_readme         | src/api/README.md           | 刷新描述               |
```

用户可以应用所有变更或按编号取消选择特定项。

### 自定义工具保护

自定义工具（名称不是 `search_docs`、`get_applicable_docs` 或 `get_doc_tree` 的工具）在同步时不会被修改：

- `.mcp/actions/` 中的 action 文件不会被覆盖
- manifest 中的工具条目不会被修改或移除
- 哈希值不会被重新计算

同步报告中会按名称列出自定义工具，以便确认它们未被影响。

### 允许的工具

Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion

---

## /mcp-doc-add-tool

**通过引导式工作流创建自定义 MCP 工具。**

### 用法

```
/mcp-doc-add-tool
```

### 功能说明

引导你创建文档 manifest 的自定义 MCP 工具。工具会被添加到 `.mcp/manifest.yml`，action 脚本会写入 `.mcp/actions/`。自定义工具在 `/mcp-doc-sync` 时会被保留。

### 引导式工作流

1. **加载 manifest** — 读取现有资源和工具，显示已有内容
2. **工具名称** — 要求提供 snake_case 名称（验证冲突和保留名称）
3. **工具描述** — 显示给 AI 助手的一句话描述
4. **工具用途** — 从预设选项中选择或描述自定义行为
5. **输入参数** — 根据所选用途定义参数
6. **生成 action 脚本** — 创建 `.mcp/actions/{tool-name}.js`，内嵌数据
7. **计算哈希** — 计算 action 文件的 SHA-256 哈希
8. **更新 manifest** — 在 `.mcp/manifest.yml` 中添加工具条目

### 用途选项

| 选项 | 描述 | 输入参数 |
|------|------|----------|
| 按标签过滤 | 仅返回匹配特定标签的文档（如 `standards`、`api`、`adr`） | 无（标签过滤内置） |
| 按作用域过滤 | 仅返回特定目录子树下的文档 | 无（作用域内置） |
| 自定义查询 | 接受输入参数并过滤/转换文档（如按团队） | 用户定义 |
| 静态精选列表 | 返回用户选定的固定文档集合（如阅读列表） | 无 |
| 其他 | 用户描述自定义行为 | 用户定义 |

### 自定义工具示例

**按标签过滤** — 返回所有标记为 `standards` 的文档的 `get_coding_standards` 工具：

```
工具名称: get_coding_standards
描述: 返回本项目的所有编码标准和约定。
用途: 按标签过滤 → 标签: ["standards"]
```

**自定义查询** — 接受团队名称的 `get_team_docs` 工具：

```
工具名称: get_team_docs
描述: 返回特定团队拥有的文档。
用途: 自定义查询 → 参数: team (string, 必填)
```

**静态列表** — 精选阅读顺序的 `get_onboarding_docs` 工具：

```
工具名称: get_onboarding_docs
描述: 新成员推荐阅读列表。
用途: 静态精选列表 → README.md, ARCHITECTURE.md, CONTRIBUTING.md
```

### 自定义工具生命周期

- **同步时保留** — `/mcp-doc-sync` 不会覆盖、修改或移除自定义工具
- **可编辑** — action 文件标记为可编辑，可直接修改
- **哈希更新** — 编辑 action 文件后，使用 `sha256sum` 重新计算哈希并更新 manifest 中的 `actionHash`
- **删除** — 从 `.mcp/manifest.yml` 中移除工具条目并删除 `.mcp/actions/` 中的 action 文件

### 允许的工具

Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion

---

## Manifest 格式

`.mcp/manifest.yml` 遵循 git-doc-mcp manifest 规范：

```yaml
schemaVersion: "1.0"
name: {project-name}-docs
version: 1.0.0
description: "Documentation index for {project-name}"
instructions: >
  Use these tools and resources to understand the project.

resources:
  - name: root_readme
    uri: ../README.md
    description: "Project overview and getting started"
    mimeType: text/markdown

tools:
  - name: search_docs
    description: "Search project documentation by keyword."
    inputSchema:
      type: object
      properties:
        query:
          type: string
          description: "Search keyword or phrase"
      required: [query]
    action: ./actions/search-docs.js
    actionHash: sha256:{hash}
    annotations:
      readOnlyHint: true
```

### 资源命名规则

文件路径转换为资源名称：
- 将 `/` 替换为 `_`
- 移除文件扩展名
- 全部小写

| 文件路径 | 资源名称 |
|----------|----------|
| `README.md` | `readme` |
| `src/api/README.md` | `src_api_readme` |
| `docs/coding-standards.md` | `docs_coding-standards` |
| `packages/auth/docs/guide.md` | `packages_auth_docs_guide` |

如果两个路径产生相同的资源名称，后续条目会追加 `-2`、`-3` 后缀。

### 默认工具

| 工具 | Action 文件 | 描述 |
|------|-------------|------|
| `search_docs` | `search-docs.js` | 跨标题、章节标题、摘要、标签和路径的关键词搜索 |
| `get_applicable_docs` | `get-applicable-docs.js` | 给定源文件路径，返回所有适用的文档（父级 README、作用域匹配的文档、全局文档） |
| `get_doc_tree` | `get-doc-tree.js` | 可过滤的文档树及覆盖率状态。支持 `root`、`maxDepth` 和 `undocumentedOnly` 参数 |
