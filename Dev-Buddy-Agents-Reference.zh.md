# Agent 参考

Dev Buddy 在其 pipeline 中使用 8 种专业 agent 类型。模型选择由编排器通过 Task 工具控制，而非在 agent 定义中硬编码。

## 概览

| Agent | 角色 | 模型 | 用于 |
|-------|------|------|------|
| **requirements-gatherer** | Business Analyst + Product Manager 混合 | opus | Feature pipeline |
| **planner** | 架构师 + 全栈开发者混合 | opus | Feature pipeline |
| **plan-reviewer** | 架构师 + 安全 + QA 混合 | sonnet, opus | Feature, Bug-fix |
| **implementer** | 全栈 + TDD + 质量混合 | sonnet | Feature, Bug-fix |
| **code-reviewer** | 安全 + 性能 + QA 混合 | sonnet, opus | Feature, Bug-fix |
| **phased-reviewer** | 轻量级逐步评审 | sonnet | Feature, Bug-fix（phased） |
| **root-cause-analyst** | 调试 + 故障隔离 | sonnet, opus | 仅 Bug-fix |
| **cli-executor** | CLI 工具包装器 | external | Feature, Bug-fix |

---

## requirements-gatherer

**用途：** 收集和综合需求为结构化的用户故事。

**工具：** Read, Write, Glob, Grep, Bash, LSP, AskUserQuestion

**用于：** Feature pipeline（需求阶段）

**关键行为：**
- 在**综合模式**下运行 —— 读取专家队友的分析文件（`.vcp/task/analysis-*.json`）
- **综合提示上下文：** 接收用户的功能描述（`FEATURE REQUEST:`）、已批准专家列表，以及专家探索期间已回答问题的 Q&A 记录（避免重复提问）
- **综合预检查（纵深防御）：** 读取文件前，验证编排器的 `APPROVED SPECIALISTS` 列表存在于提示中，检查每个已批准专家是否有对应的有效分析文件，如果有预期文件缺失且未批准部分数据则停止
- 通过 `AskUserQuestion` 与用户验证范围
- 在写入最终用户故事之前获取用户明确批准
- 生成 `user-story/` 多文件目录（`manifest.json`、`meta.json`、`requirements.json`、`acceptance-criteria.json`、`scope.json`、`test-criteria.json`）

---

## planner

**用途：** 根据用户故事创建详细的实现计划。

**工具：** Read, Write, Edit, Glob, Grep, LSP

**用于：** Feature pipeline（规划阶段）

**关键行为：**
- 读取 `user-story/` 目录并探索代码库
- 生成 `plan/` 多文件目录（`manifest.json`、`meta.json`、`steps/`、`test-plan.json`、`risk-assessment.json`、`dependencies.json`、`files.json`）
- 包含完成承诺（`<promise>IMPLEMENTATION_COMPLETE</promise>`）
- 将每个验收标准映射到具体的实现步骤

---

## plan-reviewer

**用途：** 评审计划的完整性、可行性、安全性和过度工程。

**工具：** Read, Write, Glob, Grep, LSP

**用于：** Feature pipeline（计划评审）、Bug-fix pipeline（RCA + 计划验证）

**评审标准：**
- 完整性 —— 是否覆盖了所有需求？
- 可行性 —— 能否按描述实现？
- 技术方案 —— 方案是否合理？
- 安全性 —— 是否解决了 OWASP Top 10 考虑？
- 过度工程 —— 方案对于问题是否过于复杂？

**决策规则：**
- 任何 `error` 关注 → `needs_changes`
- 2 个以上 `warning` 关注 → `needs_changes`
- 仅有 `suggestion` 关注 → `approved`

**输出格式：** `plan-review-{provider}-{model}-{N}-v{V}.json`，包含状态、摘要、关注点和需求覆盖映射。

---

## implementer

**用途：** 根据批准的计划实现功能或 bug 修复。

**工具：** Read, Write, Edit, Glob, Grep, Bash, LSP, TaskCreate, TaskUpdate, TaskList

**用于：** Feature pipeline（实现）、Bug-fix pipeline（实现）

**关键行为：**
- 读取 `user-story/` 和 `plan/` 目录（支持回退到旧版 `user-story.json` / `plan-refined.json`）
- 编写实际代码更改
- 可通过保留的上下文恢复，用于迭代修复
- 对于 bug 修复：应用解决根因的最小化改动
- 生成 `impl-result.json`，包含状态和已更改文件列表

---

## code-reviewer

**用途：** 根据安全标准、质量检查清单和验收标准评审代码。

**工具：** Read, Write, Glob, Grep, Bash, LSP

**用于：** Feature pipeline（代码评审）、Bug-fix pipeline（代码评审）

**评审检查清单（12 个类别）：**

| 类别 | 严重性 |
|------|--------|
| 安全（OWASP Top 10） | error |
| 错误处理 | error/warning |
| 资源管理 | error/warning |
| 配置 | error/warning |
| 代码质量 | warning/suggestion |
| 并发 | error/warning |
| 日志 | error/warning |
| 依赖 | warning |
| API 设计 | warning/suggestion |
| 向后兼容 | warning |
| 测试 | warning/suggestion |
| 过度工程 | warning |

**决策规则：**
- 任何 `error` → `needs_changes`
- 2 个以上 `warning` → `needs_changes`
- 仅有 `suggestion` → `approved`

**要求：** 所有评审必须验证 `user-story/acceptance-criteria.json`（或旧版 `user-story.json`）中的每个验收标准。`SubagentStop` hook 强制执行此要求 —— 跳过 AC 验证的评审会被拦截。

**输出格式：** `code-review-{provider}-{model}-{N}-v{V}.json`，包含状态、检查清单结果、问题和验收标准验证详情。

---

## phased-reviewer

**用途：** 在分步实现过程中进行轻量级逐步代码评审，实现增量质量验证。

**工具：** Read, Write, Glob, Grep, Bash

**用于：** Feature pipeline（分步实现）、Bug-fix pipeline（分步实现）

**关键行为：**
- 每次评审**一个或多个计划步骤**，取决于 `review_interval`（默认 1 = 每步评审）
- 读取批次内的计划步骤文件和对应的 impl-step 输出
- 产出裁定：`approved` 或 `needs_changes`（附带具体问题）
- 在下一批次开始前运行 —— 缺陷在引入处附近即被捕获
- 多个 phased-reviewer 可并行运行（配置 `parallel: true` 时）

**输出格式：** `phased-reviews/phased-review-{provider}-{model}-step-{N}-v{V}.json`，包含状态、问题和摘要。

详情请参阅 [[分步评审|Dev-Buddy-Phased-Reviews.zh]]。

---

## root-cause-analyst

**用途：** 通过系统化故障隔离自主诊断 bug。

**工具：** Read, Write, Glob, Grep, Bash, LSP（无 Edit —— 只读）

**用于：** Bug-fix pipeline（RCA 阶段）

**关键特征：**
- **自主运行** —— 无用户交互，不使用 `AskUserQuestion`
- **只读** —— 无法编辑源文件，只写诊断输出
- **基于证据** —— 需要根因的代码证据，报告置信度
- **双重视角** —— 多个实例（如 Sonnet + Opus）顺序运行以获得独立诊断

**5 阶段流程：**
1. **理解** —— 阅读 bug 描述和相关代码
2. **复现** —— 确定复现步骤
3. **定位** —— 缩小到具体代码位置
4. **根因** —— 识别根本原因
5. **记录** —— 写入结构化诊断输出

**输出格式：** `rca-{provider}-{model}-{N}-v{V}.json`，包含根因摘要、根文件/行、置信度、类别、影响分析、修复约束和建议方案。

---

## cli-executor

**用途：** 调用外部 CLI 工具（如 Codex）进行评审的薄包装器。

**工具：** Read, Bash, Glob

**用于：** Feature pipeline（CLI 评审阶段）、Bug-fix pipeline（CLI 评审阶段）

**关键行为：**
- 运行 `cli-executor.ts`，传递 `--preset`、`--model` 和 `--output-file` 标志
- **Preset 名称区分大小写，必须精确匹配** —— 例如 `"Codex CLI"`（不是 `"codex-cli"`）。脚本在 `~/.vcp/ai-presets.json` 中直接查找键名，不做任何规范化处理
- Preset 的 `args_template` 在运行时用实际值替换
- 不通过 Task 工具接收 `model` 参数 —— 模型通过命令标志传递给 CLI 工具
- 可配置的超时时间（默认 20 分钟）
