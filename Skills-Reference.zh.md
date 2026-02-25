# Skill 参考

VCP 提供 **10 个 skill** —— 1 个用于初始化，1 个用于配置管理，1 个用于上下文注入，2 个用于代码扫描，2 个用于审计，3 个用于测试质量。

## /vcp-init

**为项目初始化 VCP 配置。**

### 用法

```
/vcp-init
```

### 功能说明

1. 检查已有配置（`~/.vcp/config.json` 和 `.vcp/config.json`）：
   - **两者均存在且包含 `pluginRoot`** —— 询问是否重新配置或保留现有配置
   - **全局存在，无项目配置** —— 跳至项目设置，复用全局值
   - **无全局配置** —— 先创建 `~/.vcp/config.json`（询问自定义标准 URL）
   - **均不存在** —— 执行完整初始化
2. 扫描项目以检测框架、语言和工具
3. 确定适用的作用域并建议排除模式
4. 写入前征求你的确认
5. 发现 VCP 插件安装路径
6. 将 `.vcp/config.json` 写入项目根目录（从全局配置复制 `pluginRoot`）

### 允许的工具

Read, Write, Glob, Grep, Bash, WebFetch, AskUserQuestion

### 备注

- 写入配置前始终征求确认
- 从依赖清单中检测框架（`package.json`、`requirements.txt`、`pyproject.toml`、`pom.xml`、`build.gradle`、`Gemfile`、`go.mod`、`Cargo.toml`）
- `ignore` 数组初始为空 —— 后续按需添加条目
- 仅在你明确确认后才包含合规框架
- 首次运行时创建 `~/.vcp/config.json`，包含标准仓库 URL 和插件路径。后续项目初始化会复用已有全局配置。

---

## /vcp-config

**通过自然语言查看和修改 VCP 配置。**

### 用法

```
/vcp-config <自然语言命令>
```

### 示例

```
/vcp-config show me the current config
/vcp-config ignore core-architecture
/vcp-config stop ignoring core-architecture
/vcp-config ignore rule 3 from core-security
/vcp-config remove the ignore for CWE-798
/vcp-config enable database scope
/vcp-config disable web-frontend
/vcp-config add gdpr compliance
/vcp-config remove pci-dss compliance
/vcp-config set severity to high
/vcp-config exclude "migrations/**"
/vcp-config stop excluding "dist/**"
/vcp-config what standards are available
```

### 功能说明

1. 从项目根目录读取 `.vcp/config.json`
2. 解析自然语言命令以确定操作
3. 验证变更（根据清单检查标准 ID，验证作用域/合规/严重性值）
4. 如果变更会抑制安全或合规发现，要求明确确认
5. 应用变更并写入更新后的配置

### 支持的操作

| 操作 (Action) | 说明 (Description) |
|------|------|
| **查看配置** | 显示当前配置，包含 `Source` 列展示每个值的来源（项目、全局、全局默认值、合并） |
| **查看标准** | 列出清单中所有可用标准 |
| **添加/移除忽略** | 管理 `ignore` 数组（标准、规则或 CWE） |
| **启用/禁用作用域** | 切换 `web-frontend`、`web-backend`、`database`、`mobile`、`desktop`、`cli` 或 `devops` |
| **添加/移除合规** | 管理 `gdpr`、`pci-dss` 或 `hipaa` |
| **设置严重性** | 更改最低严重性阈值（`critical`、`high`、`medium`、`low`） |
| **添加/移除排除** | 管理排除数组中的 glob 模式 |

### 全局配置命令

使用 `global` 前缀管理 `~/.vcp/config.json`：

```
/vcp-config global show
/vcp-config global set standards_url <url>
/vcp-config global set default severity <level>
/vcp-config global set default scopes web-backend,database
/vcp-config global set default compliance gdpr,hipaa
/vcp-config global add default ignore <entry>
/vcp-config global remove default ignore <entry>
/vcp-config global reset
```

### 安全确认

当你为安全相关标准、安全规则、CWE 模式或合规标准添加忽略时，skill 会要求明确确认：

> **此操作将抑制安全/合规发现。** 被抑制的漏洞将不会被 VCP skill 或安全门禁检测到。确定要继续吗？

### 允许的工具

Read, Write, WebFetch, AskUserQuestion

### 备注

- 需要 `.vcp/config.json` 已存在 —— 请先运行 `/vcp-init`
- 根据清单验证标准 ID 以防止拼写错误
- 添加前检测重复，移除前检测是否存在
- 修改时保留所有已有配置字段

---

## /vcp-context

**将 VCP 规则摘要注入 AI 上下文。**

### 用法

```
/vcp-context
```

### 功能说明

1. 从 `.vcp/config.json` 读取 `pluginRoot`
2. 验证插件路径（绝对路径、位于 `~/.claude/` 下、无 shell 元字符、标记文件存在）
3. 运行 `generate-context.ts`，该脚本会：
   - 加载项目配置
   - 获取标准清单
   - 根据作用域和合规设置解析适用标准
   - 从每个标准中提取加粗的规则标题
   - 应用忽略过滤
   - 按作用域分组格式化输出，附带严重性标注
   - 应用 token 预算截断
4. 输出格式化后的上下文

### 输出格式

```
## VCP Standards Context

### Core Rules
**Security** (critical): Validate all input at system boundaries. ...
**Architecture** (high): Enforce single responsibility per module. ...
...

### Web Backend Rules
**Security** (critical): Use parameterized queries for all database access. ...
...

> Run /vcp-audit for deep analysis.
```

### 使用时机

- 长会话中上下文压缩后
- 当你发现 AI 编写的代码忽略了 VCP 规则时
- 在已有会话中开始新的编码任务时

### 允许的工具

Read, Glob, Bash

### 备注

- 如果 `.vcp/config.json` 缺失或没有 `pluginRoot`，会提示你运行 `/vcp-init`
- 在 hook 路径中，当 `.vcp/config.json` 不存在时回退到仅核心规则
- Token 预算：约 700 token（仅核心），约 1,500 token（核心 + 所有作用域）
- 截断时优先保留严重性为 critical 的标准

---

## /vcp-dependency-check

**验证项目依赖。**

### 用法

```
/vcp-dependency-check
```

### 功能说明

1. 通过 `resolve-config.ts` 解析配置
2. 从清单和锁文件检测包生态系统
3. 获取 `core-dependency-management` 标准
4. 检查项：
   - **锁文件已提交** —— 锁文件是否已被 git 跟踪？
   - **版本范围** —— 标记 `"*"`、无上限的 `">="`、空约束
   - **包存在性** —— 验证每个依赖是否存在于官方注册表
   - **可疑包** —— 新包、低下载量、与流行包名称相似的包（typosquatting）
   - **行为分析工具** —— 检查是否配置了 Socket.dev、OpenSSF Scorecard 或 npm provenance

### 支持的生态系统

| 生态系统 (Ecosystem) | 清单文件 (Manifest) | 锁文件 (Lockfile) |
|------|------|------|
| npm | `package.json` | `package-lock.json` |
| yarn | `package.json` | `yarn.lock` |
| pnpm | `package.json` | `pnpm-lock.yaml` |
| pip | `requirements.txt` | — |
| pipenv | `Pipfile` | `Pipfile.lock` |
| poetry | `pyproject.toml` | `poetry.lock` |
| bundler | `Gemfile` | `Gemfile.lock` |
| go | `go.mod` | `go.sum` |
| cargo | `Cargo.toml` | `Cargo.lock` |

### 输出格式

```
### VCP Dependency Check

**Ecosystem:** npm (package.json)
**Standard:** core-dependency-management (13 rules)

#### Lockfile Status
- package-lock.json: committed

#### Wide Version Ranges
- `lodash: "*"` — should be pinned to `^4.17.21`

#### Unverified Packages
- `my-cool-lib` — not found on npm registry (possible hallucinated package name)

#### Suspicious Packages
- `colros` — very similar to popular package `colors` (possible typosquatting)

#### Supply Chain Tools
- No behavioral analysis tools detected. Consider adding Socket.dev or OpenSSF Scorecard.

**Summary:** 3 issues found.
```

### 允许的工具

Read, Glob, Grep, Bash, WebFetch

---

## /vcp-pre-commit-review

**在提交前审查所有变更文件。**

### 用法

```
/vcp-pre-commit-review
```

### 功能说明

1. 列出变更文件（已暂存、未暂存和未跟踪）
2. 通过 `resolve-config.ts` 解析配置
3. 获取所有适用标准（无标签过滤）
4. 将每个变更文件与所有已加载标准的全部规则进行比对
5. 产生 **PASS** 或 **BLOCK** 结论

### 结论

- **PASS** —— 在严重性阈值及以上无任何发现。可以安全提交。
- **BLOCK** —— 在严重性阈值及以上有一个或多个发现。列出所有阻断问题。

### 输出格式

```
### VCP Pre-Commit Review

**Scopes:** core, web-backend
**Standards loaded:** 8 standards, 72 rules checked
**Files reviewed:** 4 files

#### src/routes/users.ts
- **[core-security] Rule 3** — SQL string concatenation at line 42
- **[web-backend-security] Rule 7** — Missing authorization check at line 15

#### src/utils/helpers.ts
- No issues found.

---

**Verdict: BLOCK — 2 issues must be fixed**
```

或者全部通过时：

```
### VCP Pre-Commit Review

**Files reviewed:** 4 files
**Standards loaded:** 8 standards

All files pass. No issues found.

**Verdict: PASS — safe to commit**
```

### 允许的工具

Read, Glob, Grep, Bash, WebFetch

---

## /vcp-audit

**针对所有适用 VCP 标准的全面代码库审计。**

使用 team 模式并行扫描各领域，然后验证每个发现以消除误报。

### 用法

```
/vcp-audit [path]
/vcp-audit compliance [gdpr|pci-dss|hipaa]
/vcp-audit quick
```

### 工作原理

#### 完整审计与合规审计（Team 模式）

1. 通过 `resolve-config.ts` 解析配置
2. 获取所有适用标准
3. 创建 `vcp-audit` team 并将标准分配到扫描领域：
   - `backend` —— core-security, web-backend-security, web-backend-structure, web-backend-data-access, web-backend-api-design, web-backend-realtime, web-backend-caching
   - `frontend` —— web-frontend-security, web-frontend-structure, web-frontend-performance, web-frontend-accessibility
   - `architecture` —— core-architecture, core-code-quality, core-error-handling, core-testing, core-root-cause-analysis
   - `database` —— database-encryption, database-schema-security, core-dependency-management
   - `compliance` —— compliance-gdpr, compliance-pci-dss, compliance-hipaa, compliance-accessibility（取决于适用的框架）
   - `mobile` —— mobile-security, mobile-platform-configuration
   - `desktop` —— desktop-security
   - `cli` —— cli-security-and-quality
   - `devops` —— devops-container-security, devops-cicd-security, devops-iac-security, devops-kubernetes-security
4. 并行启动扫描 agent（Explore 类型），各自扫描其领域
5. 汇总所有 agent 的发现
6. **验证每个发现**（见下方验证部分）
7. 仅报告已确认和可能的发现

#### 发布就绪检查（`/vcp-audit quick`）

快速模式直接扫描，不使用 team 模式：
1. 解析配置，获取标准
2. 检查 critical 和 high 严重性规则（跳过 medium）
3. 不进行验证 —— 报告原始发现
4. 产生 READY/NOT READY 结论

### 验证

从扫描 agent 收集原始发现后，协调器会验证每个发现以消除误报。对每个发现按顺序执行以下检查：

1. **验证证据** —— 重新读取被标记的文件。代码是否与报告的内容一致？
2. **追踪数据流** —— 对于注入/重定向/XSS 发现：输入是否确实来自用户，还是内部构造的？
3. **验证规则范围** —— 被标记的代码是否属于规则实际针对的范围？（例如，关于 localStorage 中 auth token 的规则不适用于用户内容）
4. **检查缓解因素** —— 是否存在锁文件、代理级安全头、框架默认设置或部署模型已解决该问题？
5. **检查技术上下文** —— 技术栈是否已处理此问题？（例如，PostgreSQL 11+ 的 nullable 列添加是非阻塞的）

每个发现获得一个判定：
- **CONFIRMED** —— 已验证，无缓解因素
- **LIKELY** —— 合理但上下文模糊。包含在报告中，标记为需人工审查（标有 ⚠）
- **FALSE-POSITIVE** —— 从报告中移除

当缓解因素部分解决了问题时，严重性也可能被下调。

### 输出格式

**完整模式：**

```
### VCP Audit

**Scopes:** core, web-backend
**Standards loaded:** 8 standards, 72 rules checked
**Target:** src/
**Validation:** 24 findings scanned → 15 confirmed, 4 likely, 5 false positives removed

#### Standards Summary

| Standard | Status | Critical | High | Medium |
|----------|--------|----------|------|--------|
| core-security | FAIL | 2 | 1 | 0 |
| core-architecture | PASS | 0 | 0 | 0 |

**Overall: 2 critical, 1 high, 0 medium findings across 8 standards.**
```

状态说明：**FAIL** = 有 critical 发现，**WARN** = 有 high 发现但无 critical，**PASS** = 阈值及以上无发现。

LIKELY 发现标有 ⚠ 并包含 **Note** 说明用户应验证的内容。

**快速模式：**

```
### VCP Release Readiness

**Standards loaded:** 8 standards
**Rules checked:** 24 critical/high rules (medium skipped)
**Note:** Quick mode does not validate findings. Run `/vcp-audit` for validated results.

| Standard | Verdict | Blocking Issues |
|----------|---------|-----------------|
| core-security | FAIL | 2 critical findings |
| core-architecture | PASS | — |

**Verdict: NOT READY — 2 critical issues must be resolved.**
```

结论说明：**FAIL** = 有 critical 发现，**WARN** = 有 high 发现，**PASS** = 无发现。总体判定：无 FAIL 标准时为 **READY**，否则为 **NOT READY**。

### 适用标准

- **完整模式：** `applicableStandards` 中的所有标准
- **合规模式：** 映射的合规标准 + 所有安全相关标准
- **快速模式：** 所有标准（critical 和 high 规则，跳过 medium）

### 允许的工具

Read, Glob, Grep, Bash, WebFetch, Task, TeamCreate, TaskCreate, TaskUpdate, TaskList, SendMessage, TeamDelete

---

## /vcp-root-cause-check

**分析拟议的 bug 修复是否针对根因还是仅修补症状。**

### 用法

```
/vcp-root-cause-check [bug 描述或文件路径]
```

如未提供参数，skill 会从当前对话中查找 bug 上下文或询问用户。

### 功能说明

1. 通过 `resolve-config.ts` 解析配置
2. 仅获取 `core-root-cause-analysis` 标准
3. 收集 bug 上下文：读取拟议修复（通过 `git diff` 或指定文件），读取周边代码
4. 从 bug 表现位置反向追踪数据流，找到正确数据首次出错的位置
5. 应用标准中的 5 问题决策框架
6. 产生 ROOT-CAUSE FIX 或 SYMPTOM-PATCH 结论

### 输出格式

```
### VCP Root Cause Check

**Bug:** Order total shows as $0 on confirmation page
**Proposed fix:** Added recalculation in render function

#### Data Flow Trace

1. **Symptom:** confirmation_page.render() shows total = 0 — `src/views/confirm.py:15`
2. **Intermediate:** order_service.get_order() returns order.total = 0 — `src/services/orders.py:42`
3. **Origin:** cart-to-order mapping doesn't translate "unit_price" to "price" — `src/mappers/cart.py:8`

#### Decision Framework

- **Symptom location:** `src/views/confirm.py:15`
- **Origin location:** `src/mappers/cart.py:8`
- **Same location?** No
- **Other data paths affected?** Yes — invoices, reports, refund calculations
- **Survives refactor?** No — fix depends on render function existence

**Verdict: SYMPTOM-PATCH** — The fix patches where the bug manifests, not where it originates.

**Recommended fix location:** `src/mappers/cart.py:8` — Map "unit_price" to "price" in the cart-to-order mapping function.
```

### 适用标准

- `core-root-cause-analysis`（始终适用）

### 允许的工具

Read, Glob, Grep, Bash, WebFetch

### 备注

- 结论类型：**ROOT-CAUSE FIX**（修复针对根因）或 **SYMPTOM-PATCH**（修复仅修补症状表现处）
- 如果因上下文不足导致分析无定论，skill 会明确说明并解释还需要哪些额外信息

---

## /vcp-review-tests

**根据 VCP 测试标准审查测试质量，检测反模式。**

### 用法

```
/vcp-review-tests [path]
```

如未提供路径，扫描整个项目的测试文件。

### 功能说明

1. 通过 `resolve-config.ts` 解析配置
2. 获取 `core-testing` 标准
3. 按框架感知模式查找测试文件（`*.test.*`、`*.spec.*`、`test_*.*`、`__tests__/`、`*_test.go`、`*Test.java`、`*_test.rb`、`*_spec.rb`、`*_test.rs`）
4. 检查每个测试文件是否存在 8 种反模式：
   - **同义反复测试** —— 断言代码做了它本来就做的事
   - **过度 mock** —— 超过 3 个 mock 设置，mock 内部逻辑
   - **仅 mock 断言** —— 无值断言，仅验证 mock 调用
   - **缺少边界用例** —— 无 null/空/边界测试
   - **缺少错误路径** —— 对可失败操作无失败场景测试
   - **实现耦合** —— 断言内部方法调用或执行顺序
   - **非确定性测试** —— 依赖时间、随机数或网络
   - **共享可变状态** —— 测试修改共享变量但未重置
5. 对每个文件评级并报告发现，附带行号引用

### 输出格式

```
### VCP Test Review

**Standard:** core-testing (12 rules)
**Test files found:** 5 files

#### Summary

| File | Rating | Issues |
|------|--------|--------|
| tests/test_orders.py | GOOD | 0 |
| tests/test_payments.py | NEEDS WORK | 3 |
| tests/test_auth.py | REWRITE | 5 |

#### Findings

##### tests/test_payments.py — NEEDS WORK

- **Over-mocking** (Rule 4) — `test_process_payment` at line 42
  - **Issue:** 5 mocks set up including internal PriceCalculator
  - **Fix:** Only mock the external payment gateway
```

### 评级

- **GOOD** —— 未发现反模式
- **NEEDS WORK** —— 1-3 个反模式。测试有价值但需改进。
- **REWRITE** —— 4 个以上反模式，或同义反复测试。产生虚假信心，应重写。

### 适用标准

- `core-testing`（始终适用）

### 允许的工具

Read, Glob, Grep, Bash, WebFetch

---

## /vcp-coverage-gaps

**将源文件映射到测试文件并识别未测试代码。**

### 用法

```
/vcp-coverage-gaps [path]
```

如未提供路径，扫描整个项目。

### 功能说明

1. 通过 `resolve-config.ts` 解析配置
2. 获取 `core-testing` 和 `core-error-handling` 标准
3. 使用命名约定将源文件映射到测试文件（例如 `src/foo.ts` → `tests/foo.test.ts`，`src/foo.py` → `tests/test_foo.py`，`src/foo.go` → `src/foo_test.go`）
4. 识别每个源文件中的公共函数/导出
5. 检查哪些函数有测试、哪些未测试
6. 检查已测试函数的边界用例覆盖
7. 按风险优先级排序：集成边界 > 错误处理 > 验证 > 业务逻辑 > 工具函数

### 输出格式

```
### VCP Coverage Gaps

**Standards:** core-testing, core-error-handling
**Source files scanned:** 12 files
**Test files found:** 8 files

#### Coverage Map

| Source File | Test File | Tested Functions | Untested Functions | Priority |
|-------------|-----------|------------------|--------------------|----------|
| src/routes/users.ts | tests/users.test.ts | 3/5 | createUser, deleteUser | Critical |
| src/utils/validation.ts | — | 0/6 | all | High |

#### Untested Code (by priority)

##### Critical — Integration Boundaries
- **src/routes/users.ts** — `createUser` (line 25), `deleteUser` (line 78)

##### High — Error Handling & Validation
- **src/utils/validation.ts** — No test file exists

#### Edge Case Gaps (tested but incomplete)
- **tests/payment.test.ts** → `processPayment`:
  - Missing: zero-amount test, currency mismatch test

**Summary:** 8 untested functions across 3 files. 4 edge case gaps.
```

### 适用标准

- `core-testing`（始终适用）
- `core-error-handling`（始终适用）

### 允许的工具

Read, Glob, Grep, Bash, WebFetch

---

## /vcp-test-plan

**为指定代码生成测试计划。**

### 用法

```
/vcp-test-plan <path>
```

path 参数为必填。如未提供，skill 会询问要为哪个文件或模块规划测试。

### 功能说明

1. 通过 `resolve-config.ts` 解析配置
2. 获取 `core-testing` 和 `core-error-handling` 标准
3. 读取目标代码并识别：
   - 入口点（导出函数、公共方法、API 端点）
   - 外部依赖（HTTP 客户端、数据库、文件系统、第三方 SDK）
   - 验证规则和错误条件
   - 状态转换
4. 检测使用中的测试框架
5. 生成结构化测试计划

### 输出格式

```
### VCP Test Plan — `src/services/payment.ts`

**Standards:** core-testing, core-error-handling
**Testing framework:** vitest

#### Summary
- **Entry points:** 4 functions
- **External dependencies:** PaymentGateway, database
- **Estimated tests:** 12 unit + 3 integration + 8 edge cases

#### Mock Guidance

**Mock these** (external boundaries):
- `PaymentGateway.charge()` — External payment API
- `db.query()` — Database connection

**Do NOT mock these** (internal logic):
- `PriceCalculator.calculate()` — Internal business logic
- `OrderValidator.validate()` — Internal validation

#### Unit Tests

##### `processPayment(orderId)` — line 25

| # | Test Case | Expected |
|---|-----------|----------|
| 1 | Valid payment | Returns success result |
| 2 | Zero amount | Throws ValidationError |
| 3 | Negative amount | Throws ValidationError |

#### Integration Tests
...

#### Edge Cases Checklist
- [ ] Null/undefined inputs
- [ ] Empty strings and arrays
- [ ] Network timeout on external calls

#### Error Path Tests
| # | Function | Error Condition | Expected |
|---|----------|-----------------|----------|
| 1 | processPayment | Gateway returns 500 | Throws PaymentError |
```

### 适用标准

- `core-testing`（始终适用）
- `core-error-handling`（始终适用）

### 允许的工具

Read, Glob, Grep, Bash, WebFetch

### 备注

- Mock 指导遵循 VCP core-testing Rule 4："Mock external services, not internal logic"
- 如果目标文件没有可测试的函数（类型、配置、常量），skill 会明确说明
