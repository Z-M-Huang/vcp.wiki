# 标准格式规范

每项 VCP 标准遵循统一的结构，兼顾人类可读性与 AI 可解析性。该规范确保 Claude Sonnet 4.5（基线目标模型）能够在不依赖隐式知识的前提下遵循规则。

## 文件位置

标准存放在 `standards/` 根目录下，采用 `{scope}-{topic}.md` 命名规范：

```
standards/
├── manifest.json
├── scopes/
│   ├── core.json
│   ├── web-backend.json
│   └── ...
├── core-security.md
├── core-architecture.md
├── web-frontend-security.md
├── compliance-gdpr.md
└── ...
```

## YAML Frontmatter

每项标准以 YAML frontmatter 开头：

```yaml
---
id: core-security
title: Security
scope: core
severity: critical
tags:
  - security
  - owasp
  - cwe
  - input-validation
  - authentication
  - cryptography
references:
  - title: "OWASP Top 10:2025"
    url: "https://owasp.org/Top10/2025/"
  - title: "CWE Top 25"
    url: "https://cwe.mitre.org/top25/"
---
```

### 必填字段 (Required Fields)

| 字段 (Field) | 类型 (Type) | 描述 (Description) |
|-------|------|-------------|
| `id` | string | 唯一标识符，格式为 `{scope}-{topic}` |
| `title` | string | 人类可读的名称 |
| `scope` | string | 取值范围：`core`、`web-frontend`、`web-backend`、`database`、`mobile`、`desktop`、`cli`、`devops`、`compliance` |
| `severity` | string | 取值范围：`critical`、`high`、`medium`、`low` |
| `tags` | string[] | 可搜索的标签——包括 CWE ID、OWASP 引用和主题关键字 |

### 可选字段 (Optional Fields)

| 字段 (Field) | 类型 (Type) | 描述 (Description) |
|-------|------|-------------|
| `references` | array | 外部引用，包含 `title` 和 `url` |

## 必需章节

每项标准必须按顺序包含以下章节：

### 1. Principle（原则）

说明**为什么**——用 1-3 句话解释核心原则及其重要性。

```markdown
## Principle

Every input is hostile until proven otherwise. Validate at the boundary,
not where you happen to use the data. This prevents entire categories of
vulnerabilities rather than playing whack-a-mole with individual bugs.
```

### 2. Rules（规则）

编号的、可执行的、祈使语气的陈述。每条规则应当明确且可验证。适用时附上 CWE 引用。

```markdown
## Rules

1. **Validate all input at system boundaries.** Check type, length, format,
   and range before the data enters your application logic. (CWE-20)

2. **Use parameterized queries for all database access.** Never concatenate
   user input into SQL strings. (CWE-89)

3. **Encode output for the target context.** HTML-encode for HTML, URL-encode
   for URLs, JavaScript-encode for inline scripts. (CWE-79)
```

规则必须满足：
- **祈使语气：** 使用"做 X"而非"考虑 X"
- **具体明确：** 使用"使用参数化查询"而非"注意数据库访问安全"
- **可验证：** 人类或 AI 能够检查规则是否被遵循
- **自包含：** 无需阅读其他章节即可理解

### 3. Patterns（模式示例）

代码示例，展示 **Do This**（正确做法）和 **Not This**（错误做法），并附带说明。

每个模式章节应：
- 首先展示正确（安全）的做法
- 其次展示错误（危险）的做法
- 解释**为什么**错误做法是危险的
- 使用真实、可辨识的代码片段

有关模式格式的示例，请参考 [`standards/`](https://github.com/Z-M-Huang/vcp/tree/main/standards) 中的任意现有标准（如 `core-security.md`）。

### 4. Exceptions（例外情况）

说明在何种情况下可以偏离规则，以及需要什么保障措施。

```markdown
## Exceptions

- **Trusted internal tools** with no external input may skip input validation,
  but must document the trust boundary.
- **Generated DDL in migration scripts** may use string building for schema
  changes since these don't process user input at runtime.
```

### 5. Cross-References（交叉引用）

链接到相关的 VCP 标准和外部资源。

```markdown
## Cross-References

- [VCP Architecture Standard](core-architecture.md) — Layer boundaries
  determine where validation occurs
- [VCP Error Handling Standard](core-error-handling.md) — How to handle
  validation failures
```

## 编写指南

### AI 可解析性

- 使用一致的标题层级（`##` 用于章节，`###` 用于子章节）
- 规则使用编号列表（AI 可以引用"规则 3"）
- 规则标题使用粗体（通过正则 `/^\d+\.\s+\*\*(.+?)\*\*/gm` 提取）
- 代码块使用带语言标签的围栏格式

### 注重原则，非死板规定

- 先解释**为什么**，再说明**做什么**
- 允许满足原则的替代方案
- 不强制指定特定的库或工具（除非有安全原因）

### 以 Claude Sonnet 4.5 为基准

- 如果一条规则需要更强的模型才能正确理解，说明规则不够具体
- 不依赖隐式知识——明确表述一切
- 为非显而易见的模式提供代码示例

### 可操作性

- 使用"做 X"而非"考虑 X"
- 使用"使用参数化查询"而非"注意数据库访问安全"
- 每条规则都应在代码审查中可检查

## Manifest 注册

创建标准后，需将其添加到 `standards/scopes/` 下对应的作用域 manifest 中。例如，要将标准添加到 `core` 作用域，编辑 `standards/scopes/core.json`：

```json
{
  "scope": "core",
  "standards": [
    { "id": "core-security", "url": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/standards/core-security.md", "severity": "critical", "tags": ["security", "owasp", "cwe"] },
    { "id": "core-new-standard", "url": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/standards/core-new-standard.md", "severity": "high", "tags": ["topic"] }
  ]
}
```

所有标准 URL 必须是完整的 HTTPS URL——详见 [`schemas/vcp-scope-manifest.schema.json`](https://github.com/Z-M-Huang/vcp/blob/main/schemas/vcp-scope-manifest.schema.json) 中的 schema 定义。根级 `standards/manifest.json`（v2）将作用域名称映射到作用域 manifest 文件（同样是完整的 HTTPS URL）及其 `applies` 条件。只有在添加新作用域时才需要编辑根 manifest。

### `applies` 字段（根 manifest 中）

| 值 (Value) | 标准加载条件 (When Scope's Standards Are Loaded) |
|-------|----------------------------------|
| `"always"` | 所有项目（核心标准） |
| `"web-frontend"` | 当 `scopes.web-frontend` 为 true 时 |
| `"web-backend"` | 当 `scopes.web-backend` 为 true 时 |
| `"database"` | 当 `scopes.database` 为 true 时 |
| `"mobile"` | 当 `scopes.mobile` 为 true 时 |
| `"desktop"` | 当 `scopes.desktop` 为 true 时 |
| `"cli"` | 当 `scopes.cli` 为 true 时 |
| `"devops"` | 当 `scopes.devops` 为 true 时 |
| `"compliance:gdpr"` | 当 `compliance` 数组中包含 `"gdpr"` 时 |
| `"compliance:pci-dss"` | 当 `compliance` 数组中包含 `"pci-dss"` 时 |
| `"compliance:hipaa"` | 当 `compliance` 数组中包含 `"hipaa"` 时 |
