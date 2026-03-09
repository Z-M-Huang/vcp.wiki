# 功能开发 Pipeline

## 概览

功能开发 pipeline（`/dev-buddy-feature-implement`）通过需求收集、规划、评审、实现和代码评审的结构化序列编排多个 AI agent。

```
Requirements（基于团队）
    |
    v
Planning
    |
    v
Plan Reviews（顺序执行，可配置数量）
    |
    v
Implementation
    |
    v
Code Reviews（顺序执行，可配置数量）
    |
    v
完成
```

## 基于任务的执行

Pipeline 使用 Claude Code 的 `TaskCreate`/`TaskUpdate`/`TaskList` 工具通过显式任务依赖实现**结构化执行**。

| 方面 | 工作原理 |
|------|----------|
| **排序** | 每个任务通过 `blockedBy` 指向前一个任务 —— 数据约束，而非指令 |
| **可见性** | 用户可以实时查看任务进度 |
| **审计记录** | 带元数据的完整任务历史 |
| **动态任务** | 当评审返回 `needs_changes` 时创建修复 + 重新评审任务 |

编排器调用 `TaskList()` 找到下一个未阻塞的任务，通过 `TaskGet()` 读取其描述，然后生成相应的 agent。

## 编排器执行模型

需求收集阶段强制执行**严格的顺序执行**，防止 AI 并行化必须按顺序运行的步骤。

### 执行规则

1. **每步一次工具调用** —— 每个编号步骤产生一次工具调用，除非明确标记为并行
2. **等待返回** —— 每次工具调用后，等待结果再继续
3. **验证后继续** —— 检查每个结果；如果失败，按该步骤的错误处理执行
4. **绝不自动恢复** —— 如果任何操作失败，通过 `AskUserQuestion` 升级给用户（由用户决定恢复策略）
5. **用户中断意味着完全停止** —— 如果用户在 pipeline 运行中发送消息，先停下来回应再继续

### 执行标记

| 标记 | 含义 |
|------|------|
| `[PARALLEL OK]` | 可在单次响应中发出多个独立工具调用 |
| `[INTERACTIVE LOOP]` | 顺序消息中继循环 —— 接收、询问、等待、发送 —— 每次迭代内不并行 |
| *（无标记）* | 严格一次工具调用，等待，验证，然后下一步 |

---

## 阶段详解

### 阶段 1：需求收集（基于团队）

5 个专家队友被生成到 pipeline 团队中并行探索代码库。用户的功能描述通过 `--description-file` 传递给驱动器（防止 shell 注入），并包含在每个专家的提示中。

#### 专家任务简报

每个专家收到一个丰富的**任务简报（Mission Brief）**提示，包含：

| 部分 | 内容 |
|------|------|
| **角色** | 专家的领域焦点和专业能力 |
| **任务** | 用户的功能描述和分析目标 |
| **范围** | 特定领域的关注点和分析边界 |
| **输出 Schema** | 预期的 JSON 结构（`findings`、`questions_for_user`、`out_of_scope`、`assumptions`） |
| **团队** | 兄弟专家的名称（仅供知悉，非协调用途） |
| **Q&A 协议** | 分析期间如何向用户提出澄清问题 |
| **完成协议** | 如何通知分析已完成 |

安全专家额外收到 VCP 特定输出字段（`vcp_active`、`vcp_standards_referenced`、每个发现的 `vcp_rule`）。

| 专家 | 关注点 | 输出文件 |
|------|--------|----------|
| **Technical Analyst** | 现有代码、模式、约束、依赖 | `.vcp/task/analysis-technical.json` |
| **UX/Domain Analyst** | 用户工作流、边界情况、行业模式、可访问性 | `.vcp/task/analysis-ux-domain.json` |
| **Security Analyst** | OWASP 相关性、威胁模型、非功能性需求 | `.vcp/task/analysis-security.json` |
| **Performance Analyst** | 负载影响、可扩展性、资源使用、瓶颈 | `.vcp/task/analysis-performance.json` |
| **Architecture Analyst** | 设计模式、SOLID 原则、代码组织 | `.vcp/task/analysis-architecture.json` |

#### 步骤 2：生成专家 [PARALLEL OK]

所有 5 个专家并行生成（需求收集中唯一的并行点）。

#### 步骤 2.1：生成验证门控

所有生成调用返回后，编排器验证结果：
- 构建 `spawned_specialists` 列表（成功）和 `failed_specialists` 列表（错误/超时）
- **如果全部成功：** 进入交互循环
- **如果有失败：** 升级给用户，提供重试、跳过失败专家继续、或中止选项

`approved_specialists` 列表会传递到后续步骤，决定期望哪些分析文件。

#### 步骤 3：带 Q&A 中继的交互循环 [INTERACTIVE LOOP]

交互循环监控专家消息并将澄清问题中继给用户。专家可以通过在 `SendMessage` 摘要中标记 `[QUESTION]` 来提问。

**Q&A 中继流程：**

```
专家 → SendMessage(summary: "[QUESTION] 项目使用什么认证框架?") → Lead
     ↓
receive_messages → 驱动器检测 [QUESTION] → 追加到 pending_questions[]
     ↓
next() → 驱动器弹出第一个问题 → 发出 ask_user
     ↓
ask_user report（用户回答）→ 驱动器将答案存入 active_relay
     ↓
next() → 驱动器发出 send_message 将答案发给专家
     ↓
send_message report → 持久化到 qa_transcript[]，清除 active_relay
     ↓
如果 pending_questions[] 还有更多 → 弹出下一个 → 重复
否则 → 恢复 receive_messages 轮询
```

**关键行为：**
- 问题在 FIFO 数组（`pending_questions[]`）中排队 —— 不会丢弃任何问题
- 每次中继一个问题（保持每次 `next()` 一个命令的模式）
- **延迟完成：** 如果专家在同一次轮询中同时发送 `[QUESTION]` 和完成信号，驱动器会推迟标记其为 `completed`，直到所有待处理问题得到回答
- **两遍消息处理：** 第 1 遍收集轮询中的所有问题，第 2 遍在已知排队问题的情况下处理完成信号（防止顺序相关的 bug）
- 所有已回答的 Q&A 对持久化在 `qa_transcript[]` 中供综合阶段使用

#### 步骤 4：验证分析文件

交互循环结束后（所有专家已完成/关闭/失败且无待处理问题），编排器验证分析文件的存在性和 JSON 结构（specialist 字段、带 area 字段的 findings 数组）。

#### 步骤 4.1：完成验证门控

将验证的文件与 `approved_specialists` 列表对比：
- **如果所有已批准专家都有有效文件：** 进入综合阶段
- **如果有缺失或无效：** 升级给用户，提供等待、使用部分数据继续、或中止选项

#### 步骤 5：综合

**requirements-gatherer** agent 在综合模式下运行。其提示包含：
- 用户的**功能描述**（`FEATURE REQUEST:`）
- **已批准专家**列表
- 专家交互中的 **Q&A 记录**（已回答的问题，使 gatherer 避免重复提问）

它读取所有分析文件，与用户验证范围，并写入 `user-story/` 多文件目录（`manifest.json`、`meta.json`、`requirements.json`、`acceptance-criteria.json`、`scope.json`、`test-criteria.json`）。

requirements-gatherer 还执行自身的纵深防御预检查 —— 验证提示中包含已批准专家列表，以及预期文件存在后才继续。

#### 步骤 6：关闭

验证 `user-story/manifest.json` 存在且有效后，关闭专家并将需求任务标记为完成。控制权返回主循环（编排器不手动启动下一阶段）。

### 阶段 2：规划

**planner** agent（架构师 + 全栈开发者混合）读取 `user-story/` 目录并生成 `plan/` 多文件目录，包含：
- `meta.json` — 技术方案、实现配置
- `steps/` — 逐步实现文件（每步一个文件）
- `test-plan.json`、`risk-assessment.json`、`dependencies.json`、`files.json`
- `manifest.json`（最后写入 — 标志完成，包含完成承诺）

### 阶段 3：计划评审（顺序或并行执行）

Plan-review 阶段默认顺序运行。配置了 `parallel: true` 的阶段形成并行组 — 同一组内的阶段并发运行，下一阶段等待所有组成员完成。默认 pipeline 有 3 次计划评审（Sonnet → Opus → Sonnet），但可配置。

每个评审者读取 `user-story/acceptance-criteria.json` 和 `plan/manifest.json`（含步骤文件），然后将评审写入 `plan-review-{provider}-{model}-{N}-v{V}.json`，包含：
- `status`：`approved`、`needs_changes`、`needs_clarification` 或 `rejected`
- `requirements_coverage`：验收标准到计划步骤的映射

> **状态值自动规范化：** API 模型可能返回同义值（如 `passed`、`pass`、`completed`、`done`、`changes_needed`）。Pipeline 会自动将这些规范化为上述标准值。状态匹配不区分大小写。如果顶层 `status` 字段缺失，Pipeline 还会检查 `review.status` 作为回退。

如果评审者返回 `needs_changes`，编排器为**同一阶段索引**（不是下一个评审者）创建修复任务 + 重新评审任务。

### 阶段 4：实现

**implementer** agent 读取用户故事和计划，然后编写代码。输出到 `impl-result.json`。

implementer 可以通过保留的上下文恢复，用于迭代修复。

#### 分步评审（可选）

当 implementation 阶段配置了 `phased_reviews` 时，编排器切换到**逐步执行**模式：每个计划步骤单独实现，每 `review_interval` 个步骤（默认 1）触发一次评审。这可以在缺陷引入处附近就捕获它们。

详情请参阅 [[分步评审|Dev-Buddy-Phased-Reviews.zh]]。

### 阶段 5：代码评审（顺序或并行执行）

Code-review 阶段默认顺序运行。配置了 `parallel: true` 的阶段形成并行组 — 同一组内的阶段并发运行，下一阶段等待所有组成员完成。默认有 3 次代码评审（Sonnet → Opus → Sonnet），可配置。

每个评审者检查：
- OWASP Top 10 安全检查清单
- 错误处理、资源管理、配置
- 代码质量、并发、日志
- 验收标准验证（`user-story/acceptance-criteria.json` 中的每个 AC 必须被验证）

### 阶段 6：完成

所有评审通过后：
1. 向用户报告结果
2. 删除 pipeline 团队（清理任务状态）

## 动态修复任务和重新评审

当评审返回 `needs_changes` 时：

1. 创建**修复任务**，被当前评审阻塞
2. 为**同一阶段索引**创建**重新评审任务**，被修复阻塞
3. Pipeline 中的下一个阶段被重新评审阻塞

重新评审创建带递增版本号的新文件（例如 `code-review-anthropic-subscription-sonnet-2-v1.json` → `...-v2.json`）。之前的版本会被保留（仅追加）。下一个评审者在当前评审者批准之前无法开始。

所有阶段的总重新评审次数达到 `max_iterations` 后，pipeline 升级给用户处理。

## 渐进式上下文注入

在标记每个任务完成之前，编排器从输出文件中提取关键上下文（最多 500 字符）并附加到下一个任务的描述中。这使每个 agent 获得前一阶段的相关上下文，无需重新读取完整工件。

## 终态

| 状态 | 含义 | 操作 |
|------|------|------|
| `complete` | 所有评审通过 | 报告成功 |
| `max_iterations_reached` | 超过最大重新评审次数 | 升级给用户 |
| `plan_rejected` | CLI 评审者拒绝了计划 | 需要用户决策 |
| `code_rejected` | CLI 评审者拒绝了代码 | 需要用户决策 |
| `implementation_failed` | 实现被阻塞 | 需要用户决策 |

## 输出工件

| 文件 | 创建者 | 内容 |
|------|--------|------|
| `pipeline-tasks.json` | 编排器 | 团队名称、已解析配置快照、阶段到任务的映射 |
| `user-story/` | Requirements gatherer | 多文件目录：`manifest.json`、`meta.json`、`requirements.json`、`acceptance-criteria.json`、`scope.json`、`test-criteria.json` |
| `plan/` | Planner | 多文件目录：`manifest.json`、`meta.json`、`steps/`、`test-plan.json`、`risk-assessment.json`、`dependencies.json`、`files.json` |
| `plan-review-{provider}-{model}-{N}-v{V}.json` | Plan reviewer | 状态、摘要、需求覆盖 |
| `impl-result.json` | Implementer | 状态、已更改文件、测试结果 |
| `impl-steps/impl-step-{N}-v{V}.json` | Implementer（分步） | 逐步实现结果 |
| `phased-reviews/phased-review-{provider}-{model}-step-{N}-v{V}.json` | Phased reviewer | 批次评审裁定 |
| `code-review-{provider}-{model}-{N}-v{V}.json` | Code reviewer | 状态、检查清单、问题、AC 验证 |
| `analysis-*.json` | 专家队友 | 特定领域的分析发现 |
