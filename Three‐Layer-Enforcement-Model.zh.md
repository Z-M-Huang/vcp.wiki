# 三层执行模型

VCP 通过三个互补的层级来执行标准，从主动预防到被动响应。每一层在开发周期的不同阶段捕获不同类别的问题。

## 概览

```
Session Start                    During Coding                    Before Commit
     │                                │                                │
     ▼                                ▼                                ▼
┌─────────────┐              ┌─────────────────┐              ┌────────────────┐
│   Layer 1   │              │    Layer 3      │              │    Layer 2     │
│  Proactive  │              │   Real-Time     │              │   On-Demand    │
│   Context   │              │   Blocking      │              │   Scanning     │
│             │              │                 │              │                │
│ Inject VCP  │              │ Block dangerous │              │ Deep analysis  │
│ rules into  │              │ patterns before │              │ against all    │
│ AI context  │              │ code is written │              │ applicable     │
│             │              │                 │              │ standards      │
└─────────────┘              └─────────────────┘              └────────────────┘
```

## Layer 1：主动上下文注入

**目标：** 在 AI 编写代码时使其感知规则，从源头预防违规。

### 工作原理

在会话启动时，`security-context.ts` 钩子执行以下步骤：

1. 加载全局配置（`~/.vcp/config.json`）和项目配置（`.vcp/config.json`）
2. 解析标准 URL（项目覆盖 → 全局配置 → 不可用）
3. 从解析后的 URL 获取标准 manifest
4. 将全局默认值（严重程度、忽略规则合并）应用到项目配置
5. 根据配置的作用域和合规要求确定适用的标准
6. 提取规则摘要（每项标准中的粗体祈使语气标题）
7. 将其格式化为紧凑的、按作用域分组的上下文块
8. 追加 **Standard References** 部分，包含完整标准文档的 URL，使 AI 能够按需获取详细指导、代码示例和反模式
9. 输出到 stdout，注入 AI 的上下文中

### Token 预算

上下文注入设计为紧凑格式——在不过度消耗上下文的前提下提供规则感知：

| 配置 | 预算 | 近似字符数 |
|--------------|--------|----------------------|
| 仅核心规则 | ~1,200 tokens | ~4,800 字符 |
| 核心 + 所有作用域 | ~2,500 tokens | ~10,000 字符 |

如果输出超出预算，将按严重程度优先级截断规则：优先保留 critical 标准，然后是 high，最后是 medium。

### 手动刷新

随时运行 `/vcp-context` 可重新注入规则。这在长会话中上下文压缩后特别有用——会话开始时注入的规则可能已被摘要化。

### 已知限制

`SessionStart` 钩子可能受到上游 Claude Code 缺陷的影响（[#10373](https://github.com/anthropics/claude-code/issues/10373)、[#11509](https://github.com/anthropics/claude-code/issues/11509)、[#12151](https://github.com/anthropics/claude-code/issues/12151)）。`/vcp-context` 技能可作为可靠的手动替代方案。

## Layer 2：按需扫描

**目标：** 基于 AI 驱动的深度分析，对照所有适用标准检查代码。

### 技能列表

| 技能 (Skill) | 范围 (Scope) | 描述 (Description) |
|-------|-------|-------------|
| `/vcp-audit [path]` | 所有适用标准 | 针对安全、架构、质量和合规的全面审计。支持 `compliance` 和 `quick` 模式 |
| `/vcp-dependency-check` | 依赖管理标准 | 检查锁文件、版本范围、包是否存在、仿冒包检测 |
| `/vcp-pre-commit-review` | 所有适用标准 | 审查所有变更文件，输出 PASS/BLOCK 裁定 |
| `/vcp-root-cause-check` | 根因分析标准 | 分析 Bug 修复是否针对根因而非症状 |
| `/vcp-review-tests [path]` | 测试标准 | 检查 8 种测试反模式，对文件评级为 GOOD/NEEDS WORK/REWRITE |
| `/vcp-coverage-gaps [path]` | 测试 + 错误处理标准 | 映射源文件到测试文件，找出未测试的函数和边界情况缺口 |
| `/vcp-test-plan <path>` | 测试 + 错误处理标准 | 生成测试计划，包含单元/集成测试、边界情况和 Mock 指导 |

### 扫描工作原理

1. 技能调用 `resolve-config.ts` 获取解析后的配置（适用标准、忽略规则、严重程度阈值、排除模式）
2. 每个技能过滤出其相关的标准
3. 从 GitHub 获取标准并提取规则
4. AI 读取目标代码文件，逐条检查规则
5. 发现的问题按严重程度分组报告，附带文件路径和行号
6. 输出前应用忽略规则

### AI 驱动 vs 正则匹配

扫描技能使用 AI 驱动的分析，而非正则匹配。这意味着它们能够：
- 跨变量追踪数据流（例如，在变量中构建的 SQL 然后传给 `.query()`）
- 理解语义意图（例如，区分"这是服务层违规"和"这只是一个辅助函数"）
- 识别架构模式与违规
- 捕获正则表达式根本无法检测的问题

## Layer 3：实时拦截

**目标：** 在代码写入磁盘之前，即时捕获最危险的模式。

### 工作原理

`security-gate.ts` 钩子通过 `PreToolUse` 事件在每次 `Write`、`Edit` 和 `Bash` 工具调用时运行。它的流程如下：

1. 从 stdin 读取工具输入 JSON
2. 提取正在写入的内容或正在执行的命令
3. 与 9 个 CWE 类别的 21 个正则模式进行匹配
4. 如果匹配任一模式：以退出码 2（拦截）退出，并将发现输出到 stderr（作为错误消息反馈给 Claude）
5. 如果模式被 CWE 忽略规则抑制：以退出码 0 退出，并将 JSON 警告输出到 stdout（通过 `systemMessage` 展示给用户）
6. 如果无匹配：以退出码 0（放行）退出

### 拦截内容

| CWE | 类别 (Category) | 匹配模式 (Patterns) |
|-----|----------|----------|
| CWE-798 | 硬编码密钥 | 密码、API 密钥、AWS 密钥、私钥、JWT 令牌、数据库连接字符串、Bearer 令牌、Google/GitHub API 密钥前缀 |
| CWE-89 | SQL 注入 | 字符串拼接、模板字面量注入 |
| CWE-95 | 代码注入 | 带用户输入的 `eval()`、带变量的 shell `eval` |
| CWE-79 | XSS | 带变量赋值的 `innerHTML` |
| CWE-502 | 不安全反序列化 | pickle、不安全 YAML、node-serialize |
| CWE-643 | XPath 注入 | `.xpath()` 调用中的字符串拼接 |
| CWE-1321 | 原型污染 | `__proto__` 赋值、`constructor.prototype` 赋值 |
| CWE-1336 | 服务端模板注入 | Jinja2 `Template()` 使用变量、`env.from_string()` 使用变量、Handlebars `.compile()` 使用变量 |
| CWE-116 | Shell 混淆 | 编码数据通过管道传递给 shell 执行 |

完整模式参考请参阅 [[Security Gate Patterns.zh]]。

### CWE 忽略

安全网关同时读取 `~/.vcp/config.json`（全局）和 `.vcp/config.json`（项目），合并两者的忽略数组。来自任一配置的 CWE 级别条目将抑制对应的模式。例如，如果 `"CWE-798"` 出现在全局 `defaults.ignore` 或项目 `ignore` 列表中，硬编码密钥模式将不会被拦截。

## 三层如何协同工作

| 场景 | Layer 1 | Layer 2 | Layer 3 |
|----------|---------|---------|---------|
| 开发者即将编写 SQL 拼接 | AI 知道规则，改用参数化查询 | — | 如果写出来会被拦截 |
| 复杂组件中隐藏的 XSS | AI 基于规则意识编写更安全的代码 | `/vcp-audit` 发现问题 | `innerHTML` 模式被拦截 |
| 架构违规（绕过服务层） | AI 知道应使用服务层 | `/vcp-audit` 捕获问题 | 正则无法检测 |
| 硬编码 API 密钥 | AI 知道不应硬编码密钥 | `/vcp-audit` 标记问题 | 写入磁盘前被拦截 |
| 代码中使用了虚构的 npm 包 | — | `/vcp-dependency-check` 验证包不存在 | — |
| 提交前审查 | — | `/vcp-pre-commit-review` 检查所有变更文件 | — |

**没有任何单一层能捕获所有问题。** Layer 3 快速但浅层（仅正则匹配）。Layer 2 深入但需手动触发。Layer 1 具有预防性但依赖 AI 遵循规则。三者结合提供纵深防御。
