# 共享模块

VCP 的 TypeScript 模块位于 `plugins/vcp/lib/`。它们提供 hooks 和 skills（通过 CLI 入口点）共用的逻辑。

## 模块概览

```
plugins/vcp/lib/
├── global-config.ts               # 全局配置 (~/.vcp/config.json) 加载/保存/解析
├── global-config.test.ts          # 42 tests
├── vcp-context-core.ts            # 核心提取逻辑（hooks + CLI 入口点共用）
├── vcp-context-core.test.ts       # 40 tests
├── vcp-logger.ts                  # 共享诊断日志（hooks + lib 模块）
├── vcp-logger.test.ts             # 9 tests
├── resolve-config.ts              # 扫描类 skills 的 CLI 入口点
└── generate-context.ts            # /vcp-context skill 的 CLI 入口点
```

## global-config.ts

用于加载、保存和解析全局 VCP 配置（`~/.vcp/config.json`）的模块。

### 导出类型

| 类型 (Type) | 描述 (Description) |
|------|-------------|
| `VcpGlobalConfig` | 解析后的 `~/.vcp/config.json`：`standards_url`、`pluginRoot`、`debug?`、`defaults?` |

### 导出常量

| 常量 (Constant) | 值 (Value) |
|----------|-------|
| `DEFAULT_MANIFEST_URL` | `"https://raw.githubusercontent.com/Z-M-Huang/vcp/main/standards/manifest.json"` |

### 导出函数

- `globalConfigPath(): string` — 返回 `path.join(os.homedir(), ".vcp", "config.json")`
- `loadGlobalConfig(): Promise<VcpGlobalConfig | null>` — 读取 `~/.vcp/config.json`。返回解析后的配置或在任何错误时返回 `null`。不会抛出异常。
- `saveGlobalConfig(config: VcpGlobalConfig): Promise<void>` — 写入配置。如需要则创建 `~/.vcp/` 目录。
- `ensureGlobalConfig(projectConfig): Promise<VcpGlobalConfig | null>` — 返回现有的全局配置，或从项目配置的 `pluginRoot` + `DEFAULT_MANIFEST_URL` 自动创建。如果不存在全局配置且项目配置缺少 `pluginRoot`，或写入失败，则返回 `null`。**安全性：** 始终使用 `DEFAULT_MANIFEST_URL`——从不将项目配置的 `standards_url` 提升到全局配置（项目配置不可信）。仅在 skills 路径（`resolve-config.ts`）中使用，从不在 hooks 中使用。
- `validateStandardsUrl(url): string | null` — 验证 URL 是否可安全获取。拒绝非 HTTPS、localhost、私有/链路本地 IP、IPv6 ULA、IPv4 映射的 IPv6 回环/私有地址、尾部带点的 localhost 以及云元数据端点。有效时返回 `null`，无效时返回错误消息字符串。
- `resolveStandardsUrl(globalConfig, projectConfig): string | null` — 解析优先级：项目 -> 全局 -> null。通过 `validateStandardsUrl()` 验证解析后的 URL。
- `resolvePluginRoot(globalConfig, projectConfig): string | null` — 解析优先级：项目 -> 全局 -> null
- `mergeIgnoreArrays(globalIgnore, projectIgnore): string[]` — 两个数组的去重并集
- `applyGlobalDefaults(globalConfig, projectConfig): VcpConfig` — 应用全局默认值。severity：项目优先。scopes/compliance：项目优先。ignore：取并集。

---

## vcp-context-core.ts

所有上下文生成和配置解析流程的核心模块。

### 导出类型

| 类型 (Type) | 描述 (Description) |
|------|-------------|
| `VcpConfig` | 解析后的 `.vcp/config.json`，包含字段：`version`、`scopes`、`compliance`、`ignore?`、`frameworks?`、`exclude?`、`severity?`、`pluginRoot?` |
| `ParsedIgnores` | 分类后的忽略条目：`{ standards: Set, rules: Set, cwes: Set }` |
| `StandardEntry` | 清单中的单个条目：`{ id, url, scope, severity, tags, applies }` |
| `Manifest` | 解析后的 manifest.json：`{ version, repository, scopes, standards: StandardEntry[] }` |
| `ScopedRules` | scope 到 `{ standardId, severity, rules: Array<{number, title}> }` 数组的映射 |

### 导出函数

#### `loadConfig(projectRoot: string): Promise<VcpConfig | null>`

使用 `Bun.file()` 从项目根目录读取 `.vcp/config.json`。返回解析后的配置，如果文件不存在或无法解析则返回 `null`。

#### `parseIgnoreList(ignore: string[]): ParsedIgnores`

将忽略条目分为三个集合：
- **Standards（标准）：** 不包含 `/rule-` 且不匹配 `CWE-\d+` 的条目（例如 `"core-architecture"`）
- **Rules（规则）：** 包含 `/rule-` 的条目（例如 `"core-security/rule-3"`）
- **CWEs：** 匹配 `CWE-\d+` 的条目（例如 `"CWE-798"`）

#### `fetchManifest(url: string): Promise<Manifest>`

从提供的 URL 获取 `standards/manifest.json`。检测清单版本：v1 清单从 `standards_base_url` + `path` 构建完整 URL 以保持向后兼容；v2 清单直接使用完整的 HTTPS URL。每个 scope 清单 URL 在获取前通过 `validateStandardsUrl()` 验证——不安全的 URL 会导致获取抛出异常。任何获取失败（包括单个 scope 清单）均会抛出异常。无缓存。

#### `resolveApplicableStandards(manifest, config): StandardEntry[]`

按以下条件过滤清单的标准数组：
1. `applies === "always"`（核心标准，始终包含）
2. `applies` 匹配 `config.scopes` 中的活跃 scope
3. `applies` 匹配 `"compliance:{framework}"`，其中 framework 在 `config.compliance` 中

然后移除 `id` 出现在解析后忽略列表的 `standards` 集合中的标准。

无配置时：仅返回核心标准（applies === "always"）。

#### `fetchStandards(entries): Promise<Map<string, string>>`

通过 `Promise.all` 并行获取每个标准的 markdown 内容（从 `entry.url`）。每个 URL 在获取前通过 `validateStandardsUrl()` 验证——不安全的 URL 会被跳过。向 stderr 发出 `console.warn`，列出被丢弃的标准（附原因）。返回标准 ID 到 markdown 内容的映射。

#### `extractRuleSummaries(standards, entries, config?): ScopedRules`

对每个标准：
1. 在 markdown 中找到 `## Rules` 部分
2. 使用正则表达式 `/^(\d+)\.\s+\*\*(.+?)\*\*/gm` 提取编号规则
3. 过滤掉匹配解析后忽略列表的 `rules` 集合中的规则
4. 按 scope 分组并附带严重级别标注

#### `formatContext(rules: ScopedRules): string`

将提取的规则格式化为 markdown 块：
- 按 scope 分组（Core 优先，然后按字母顺序）
- 每个 scope 内按严重级别排序（critical、high、medium、low）
- 以 `## VCP Standards Context` 为前缀
- 以 `> Run /vcp-audit for deep analysis.` 为后缀
- 如果输出超过限制，应用 token 预算截断

**Token 预算截断算法：**
1. 构建完整输出
2. 如果在预算内，直接返回
3. 如果超出预算，贪心地从最高严重级别开始包含标准
4. 确保至少保留一个标准

#### `buildReferenceSection(entries: StandardEntry[], fetched: Map<string, string>): string`

构建 `### Standard References` 部分，列出完整标准文档的 URL。仅包含存在于 `fetched` Map 中（成功获取）且通过 `validateStandardsUrl()` 重新验证的条目（深度防御，防止重复 ID 的 URL 不匹配）。输出由 `generateContext()` 追加到预算控制的规则摘要之后。

#### `generateContext(projectRoot: string): Promise<string>`

编排函数——hook 包装器的唯一入口点：
1. `loadGlobalConfig()` -> 全局配置或 null
2. `loadConfig()` -> 项目配置或 null
3. 如果存在全局配置则调用 `applyGlobalDefaults()`
4. `resolveStandardsUrl()` 确定清单 URL
5. `fetchManifest(url)`
6. `resolveApplicableStandards()`
7. `fetchStandards()`
8. `extractRuleSummaries()`
9. `formatContext()` — 预算控制的规则摘要
10. `buildReferenceSection()` — 追加标准 URL 以供按需加载

包装在 try/catch 中——任何错误时返回 `FALLBACK_MESSAGE`。

### 导出常量

| 常量 (Constant) | 值 (Value) |
|----------|-------|
| `FALLBACK_MESSAGE` | `"VCP active but not fully initialized. Run /vcp-init to configure, then /vcp-audit before committing."` |
| `SEVERITY_ORDER` | `{ critical: 0, high: 1, medium: 2, low: 3 }` |

---

## resolve-config.ts

扫描类 skills 通过 Bash 调用的 CLI 入口点，用于解析项目配置。

### 用法

```bash
bun resolve-config.ts [project-root]
```

### 流程

1. 读取 `~/.vcp/config.json`（全局配置）
2. 如果全局配置缺失，通过 `ensureGlobalConfig()` 自动创建（使用 `DEFAULT_MANIFEST_URL` + 项目的 `pluginRoot`）
3. 从项目根目录读取 `.vcp/config.json`
4. 合并两个配置的 ignore 数组
5. 获取标准清单
6. 解析适用的标准（应用忽略过滤）
7. 将 JSON 输出到 stdout

### 退出码

| 退出码 (Code) | 含义 (Meaning) |
|------|---------|
| 0 | 成功——JSON 输出到 stdout |
| 1 | 失败——错误消息输出到 stderr |

### 输出格式

```json
{
  "standardsUrl": "https://raw.githubusercontent.com/.../standards/manifest.json",
  "applicableStandards": [
    {
      "id": "core-security",
      "url": "https://raw.githubusercontent.com/.../standards/core-security.md",
      "scope": "core",
      "severity": "critical",
      "tags": ["security", "owasp", "cwe"]
    }
  ],
  "ignoredRules": ["core-security/rule-3"],
  "severity": "medium",
  "exclude": ["node_modules/**", ".git/**", "dist/**"]
}
```

### 存在的原因

在 `resolve-config.ts` 出现之前，4 个扫描类 skills 各自在 SKILL.md 中有约 25 行重复的描述来获取清单、读取 `.vcp/config.json`、解析 scopes 和应用忽略规则。这个 CLI 将这些逻辑集中到 TypeScript 中，使 skills 只需通过 Bash 调用并解析 JSON 输出即可。

---

## generate-context.ts

`/vcp-context` skill 的 CLI 入口点。

### 用法

```bash
bun generate-context.ts [project-root]
```

### 流程

调用 `generateContext(projectRoot)` 并将结果输出到 stdout。始终以退出码 0 退出。

### 存在的原因

Skills 无法直接导入 TypeScript 模块——它们通过 AI 指令执行，而非代码执行。这个 CLI 在 skill 的 SKILL.md 指令和共享 TypeScript 模块之间提供了一个可通过 Bash 调用的桥梁。

---

## vcp-logger.ts

所有 hooks 使用的共享诊断日志工具，也可供 lib 模块使用。

### 导出函数

#### `vcpLog(projectRoot: string, entry: LogEntry, debug?: boolean): Promise<void>`

在项目根目录的 `.vcp/vcp.log` 中追加带时间戳的日志条目。仅在 `debug` 为 `true` 时写入——否则立即返回（空操作）。

**参数：**

| 参数 (Parameter) | 类型 (Type) | 描述 (Description) |
|-----------|------|-------------|
| `projectRoot` | `string` | 项目根目录的绝对路径 |
| `entry.source` | `string` | Hook 或模块名称（例如 `"security-gate"`、`"stop-reminder"`） |
| `entry.event` | `string` | Hook 事件（例如 `"PreToolUse"`、`"SessionStart"`、`"Stop"`） |
| `entry.decision` | `"allow" \| "block" \| "warn" \| "info" \| "error"` | Hook 的决策结果 |
| `entry.details` | `string?` | 可选——附加上下文（CWE ID、字符数等） |
| `debug` | `boolean` | 是否写入日志条目。默认为 `false`。Hooks 通过 `globalConfig?.debug ?? false` 读取此值。 |

**行为：**

- 如果 `debug` 为 `false`（或省略），立即返回——不进行文件 I/O
- 验证 `projectRoot` 非空且为绝对路径；不满足时静默返回
- 追加到 `.vcp/vcp.log`（如果文件不存在则创建）
- 从不抛出异常——日志记录失败会被静默捕获以避免中断 hook 执行

**日志格式：**

```
ISO_TIMESTAMP [event] source: decision — details
```

示例：
```
2026-02-16T10:31:05.789Z [PreToolUse] security-gate: block — CWE-798
```

### 集成

所有 4 个 hooks 都导入 `vcpLog` 和 `loadGlobalConfig`，从全局配置读取 `debug` 标志，并将其传递给每次 `vcpLog` 调用。仅当用户在 `~/.vcp/config.json` 中设置了 `debug: true` 时才进行日志记录：

| Hook | 记录的事件 (Events Logged) |
|------|--------------|
| `security-context.ts` | `info` 附带字符数及完整注入上下文（位于 `--- BEGIN CONTEXT ---` / `--- END CONTEXT ---` 标记之间） |
| `security-gate.ts` | `allow`（无发现/空内容）、`block`（CWE ID）、`warn`（被抑制的 CWE） |
| `test-quality-warning.ts` | `warn`（问题数 + 文件路径）、`allow`（无问题） |
| `stop-reminder.ts` | `info`（已显示提醒） |

---

## 设计：为什么 Hooks 和 Skills 共享同一模块

| 方面 (Aspect) | Hooks | Skills |
|--------|-------|--------|
| 执行方式 | Bun 直接运行 TypeScript | AI 解释 SKILL.md 指令 |
| 模块访问 | 通过相对路径 `import` | 通过 Bash 调用 CLI |
| 配置访问 | `CLAUDE_PROJECT_DIR` 环境变量 | 通过 `pluginRoot` 读取 `.vcp/config.json` |
| 插件路径 | `CLAUDE_PLUGIN_ROOT`（hooks.json 中的模板变量） | `.vcp/config.json` 中的 `pluginRoot` |

两种环境都需要相同的逻辑（配置加载、清单获取、标准解析、忽略过滤）。共享模块将其统一实现一次，提供两种访问模式：
- **Hooks：** 直接 `import`
- **Skills：** 通过 Bash 调用 CLI 入口点

## 测试覆盖

### `vcp-context-core.test.ts` — 40 个测试

| 类别 (Category) | 测试数 (Tests) | 测试内容 (What's Tested) |
|----------|-------|---------------|
| `parseIgnoreList` | 3 | 分类为 standards/rules/cwes，空输入 |
| `resolveApplicableStandards` | 8 | 仅核心、scope 匹配、合规匹配、无配置回退、忽略过滤 |
| `extractRuleSummaries` | 8 | 基本提取、scope 分组、无规则处理、规则级忽略、多标准 |
| `formatContext` | 6 | 输出结构、scope 分组、严重级别排序、token 预算截断、核心优先于非核心排序 |
| `flattenV2Manifest` | 6 | 多 scope 展平、applies/scope 字段保留、所有条目字段、空输入、与 resolveApplicableStandards 集成 |
| `buildReferenceSection` | 3 | 仅包含已获取的标准、空 fetched Map、不安全 URL 即使已获取也被排除 |
| `loadConfig` 自动迁移 | 3 | .vcp/config.json 加载、.vcp.json → .vcp/config.json 迁移、缺少配置 |
| 集成测试：security-context.ts | 3 | Hook 退出码、输出格式、无配置行为 |

### `vcp-logger.test.ts` — 9 个测试

| 类别 (Category) | 测试数 (Tests) | 测试内容 (What's Tested) |
|----------|-------|---------------|
| 文件创建 | 1 | 在项目根目录创建 `.vcp/vcp.log`（debug=true） |
| 追加行为 | 1 | 多条目正确追加（debug=true） |
| 格式验证 | 1 | ISO 时间戳、事件、来源、决策、详情模式 |
| 错误处理 | 1 | 不存在的目录不抛出异常 |
| 守卫：空根路径 | 1 | 空 `projectRoot` 静默空操作 |
| 守卫：相对路径 | 1 | 相对路径静默空操作 |
| 可选详情 | 1 | 当 details 未定义时省略 ` — ` 分隔符 |
| Debug: false | 1 | debug=false 时不创建 `.vcp/vcp.log` 文件 |
| Debug: 默认值 | 1 | debug 省略时不创建 `.vcp/vcp.log` 文件（默认为 false） |

### `global-config.test.ts` — 42 个测试

| 类别 (Category) | 测试数 (Tests) | 测试内容 (What's Tested) |
|----------|-------|---------------|
| `globalConfigPath` | 2 | 路径以 `.vcp/config.json` 结尾，以 homedir 开头 |
| `loadGlobalConfig` | 1 | 不抛出异常（返回 null 或配置） |
| `validateStandardsUrl` | 16 | HTTPS 强制、localhost、私有 IP、链路本地地址、云元数据、IPv6 ULA、IPv4 映射的 IPv6、尾部带点的 localhost、企业 URL |
| `resolveStandardsUrl` | 7 | 项目优先、全局回退、两者均为 null 时返回 null、无效 URL 拒绝、边界情况 |
| `resolvePluginRoot` | 3 | 项目优先、全局回退、两者均为 null 时返回 null |
| `mergeIgnoreArrays` | 3 | 并集、去重、空数组 |
| `applyGlobalDefaults` | 7 | severity 覆盖、ignore 合并、scopes 不合并、compliance 不合并、null 全局配置、不修改原对象 |
| `ensureGlobalConfig` | 3 | 返回现有配置、无 pluginRoot 时返回 null、始终使用 DEFAULT_MANIFEST_URL（从不提升项目 URL） |
| `DEFAULT_MANIFEST_URL` | 1 | URL 格式验证 |
