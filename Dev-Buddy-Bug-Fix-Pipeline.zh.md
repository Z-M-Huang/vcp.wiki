# Bug 修复 Pipeline

## 概览

Bug 修复 pipeline（`/dev-buddy-bug-fix`）通过根因分析、汇总、验证、实现和代码评审的结构化序列诊断和修复 bug。

```
RCA 阶段（顺序执行，可配置数量）
    |
    v
编排器汇总（内联操作，不是任务）
    |
    v
Plan Review（可选验证）
    |
    v
Implementation（最小化修复）
    |
    v
Code Reviews（顺序执行，可配置数量）
    |
    v
完成
```

## 与功能开发 Pipeline 的关键差异

| 方面 | 功能开发 Pipeline | Bug 修复 Pipeline |
|------|-------------------|-------------------|
| **早期阶段** | 需求收集 + 规划 | RCA 阶段 + 内联汇总 |
| **Agent** | requirements-gatherer, planner | root-cause-analyst（无 requirements/planner agent） |
| **汇总** | 不适用 | 内联编排器操作（不是任务） |
| **修复范围** | 完整功能实现 | 最小化改动 |
| **执行方式** | 所有阶段顺序执行 | 所有阶段顺序执行 |
| **验收标准** | 来自用户故事 | 固定：bug 已解决、回归测试、无损坏测试、根因已解决 |

## 阶段详解

### 阶段 1：根因分析（顺序执行）

多个 RCA agent **顺序**运行（非并行），每个独立诊断 bug。默认 pipeline 使用 2 个 RCA 阶段（Sonnet → Opus），但可配置。

每个 root-cause-analyst：
- **自主运行** —— 无用户交互，不使用 `AskUserQuestion`
- **只读** —— 无法编辑源文件（无 Edit 工具），只写诊断输出
- 遵循 5 个阶段的流程：理解 → 复现 → 定位 → 根因 → 记录
- 将结构化输出写入 `rca-{provider}-{model}-{N}-v{V}.json`，包含：
  - `root_cause.summary` —— 一句话诊断
  - `root_cause.root_file` —— bug 发源的文件
  - `root_cause.confidence` —— high / medium / low
  - `root_cause.category` —— bug 分类（logic_error、race_condition、missing_validation 等）
  - `impact_analysis` —— 受影响文件、影响范围、回归风险
  - `fix_constraints` —— 必须/不得更改的内容
  - `recommended_approach` —— 建议的修复方向

### 阶段 2：编排器汇总（内联操作）

最后一个 RCA 阶段完成后，编排器**内联**汇总发现（这不是任务，也不委托给 agent）。

**如果所有 RCA 一致**（相同根文件、相同诊断方向）：
- 使用共享诊断，高置信度
- 采用最详细的解释
- 合并受影响文件、修复约束和影响分析

**如果 RCA 不一致**（不同根文件或类别）：
- 通过 `AskUserQuestion` 向用户展示两种诊断
- 用户选择哪个诊断正确，或选择"全部可能是贡献因素"

编排器随后写入两个多文件目录：

- **`user-story/`** —— Bug 修复用户故事，包含 4 个固定验收标准：
  1. Bug 已解决 —— 预期行为已恢复
  2. 回归测试覆盖了确切的 bug 场景
  3. 修复没有破坏现有测试
  4. 根因已被解决，而非仅修补症状

- **`plan/`** —— 最小化修复计划，强调最小可能的改动

### 阶段 3：Plan Review（可选验证）

如果配置了 plan-review 阶段，评审者验证 RCA 诊断和修复计划。对于基于 CLI 的评审者（如 Codex），拒绝时会要求用户提供更多上下文或重新检查 bug。

### 阶段 4：实现

Implementer agent 应用解决根因的**最小化修复**。不重构，不做修复本身以外的清理。输出写入 `impl-result.json`。

#### 分步评审（可选）

当 implementation 阶段配置了 `phased_reviews` 时，编排器切换到**逐步执行**模式 —— 每个计划步骤单独实现，每 `review_interval` 个步骤（默认 1）触发一次评审。这与功能开发 pipeline 应用相同的增量验证，但使用 bug 修复特定的措辞（针对根因的最小化修复）。

详情请参阅 [[分步评审|Dev-Buddy-Phased-Reviews.zh]]。

### 阶段 5：代码评审（顺序执行）

代码评审者针对 4 个验收标准验证修复。与功能开发 pipeline 相同的评审流程 —— 默认顺序执行（配置了并行组的阶段并发运行），`needs_changes` 时创建动态修复任务。

### 阶段 6：完成

与功能开发 pipeline 相同 —— 报告结果并清理 pipeline 团队。

## RCA 汇总触发条件

汇总触发在**最后一个连续 RCA 阶段**完成后触发。检测逻辑：

```
完成任务后：
  1. 检查已完成任务是否为 'rca' 类型
  2. 检查 pipeline 中的下一个任务是否不是 'rca' 类型（或没有下一个任务）
  3. 如果两者都为真 → 立即运行汇总
```

这正确处理了任意数量的连续 RCA 阶段（不仅限于 2 个）。

## 终态

| 状态 | 含义 | 操作 |
|------|------|------|
| `complete` | 所有评审通过 | 报告成功 |
| `max_iterations_reached` | 超过最大重新评审次数 | 升级给用户 |
| `code_rejected` | CLI 评审者拒绝了代码 | 需要用户决策 |
| `implementation_failed` | 实现被阻塞 | 需要用户决策 |

## 输出工件

| 文件 | 创建者 | 内容 |
|------|--------|------|
| `pipeline-tasks.json` | 编排器 | 团队名称、已解析配置、阶段映射 |
| `rca-{provider}-{model}-{N}-v{V}.json` | Root-cause-analyst | 根因、置信度、影响分析、修复约束 |
| `user-story/` | 编排器（汇总） | Bug 修复用户故事，4 个固定 AC（多文件目录） |
| `plan/` | 编排器（汇总） | 最小化修复计划（多文件目录） |
| `plan-review-{provider}-{model}-{N}-v{V}.json` | Plan reviewer | 状态、RCA + 计划验证 |
| `impl-result.json` | Implementer | 状态、已更改文件、测试结果 |
| `impl-steps/impl-step-{N}-v{V}.json` | Implementer（分步） | 逐步实现结果 |
| `phased-reviews/phased-review-{provider}-{model}-step-{N}-v{V}.json` | Phased reviewer | 批次评审裁定 |
| `code-review-{provider}-{model}-{N}-v{V}.json` | Code reviewer | 状态、检查清单、AC 验证 |
