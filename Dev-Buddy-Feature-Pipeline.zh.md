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

## 阶段详解

### 阶段 1：需求收集（基于团队）

5 个专家队友被生成到 pipeline 团队中并行探索代码库：

| 专家 | 关注点 | 输出文件 |
|------|--------|----------|
| **Technical Analyst** | 现有代码、模式、约束、依赖 | `.vcp/task/analysis-technical.json` |
| **UX/Domain Analyst** | 用户工作流、边界情况、行业模式、可访问性 | `.vcp/task/analysis-ux-domain.json` |
| **Security Analyst** | OWASP 相关性、威胁模型、非功能性需求 | `.vcp/task/analysis-security.json` |
| **Performance Analyst** | 负载影响、可扩展性、资源使用、瓶颈 | `.vcp/task/analysis-performance.json` |
| **Architecture Analyst** | 设计模式、SOLID 原则、代码组织 | `.vcp/task/analysis-architecture.json` |

专家探索期间：
1. 编排器接收专家消息（自动传递）
2. 使用发现结果通过 `AskUserQuestion` 向用户提出有针对性的问题
3. 将用户回答发送回相关专家

所有分析文件写入后，**requirements-gatherer** agent 在综合模式下运行 —— 读取所有分析文件，与用户验证范围，然后写入 `user-story.json`。

随后关闭专家（pipeline 团队在剩余阶段持续存在）。

### 阶段 2：规划

**planner** agent（架构师 + 全栈开发者混合）读取 `user-story.json` 并生成 `plan-refined.json`，包含：
- 技术方案和步骤
- 测试计划
- 风险评估
- 完成承诺

### 阶段 3：计划评审（顺序执行）

Pipeline 配置中的每个 plan-review 阶段顺序运行。默认 pipeline 有 3 次计划评审（Sonnet → Opus → Sonnet），但可配置。

每个评审者读取 `user-story.json` 和 `plan-refined.json`，然后将评审写入 `plan-review-{N}.json`，包含：
- `status`：`approved`、`needs_changes`、`needs_clarification` 或 `rejected`
- `requirements_coverage`：验收标准到计划步骤的映射

如果评审者返回 `needs_changes`，编排器为**同一阶段索引**（不是下一个评审者）创建修复任务 + 重新评审任务。

### 阶段 4：实现

**implementer** agent 读取用户故事和计划，然后编写代码。输出到 `impl-result.json`。

implementer 可以通过保留的上下文恢复，用于迭代修复。

### 阶段 5：代码评审（顺序执行）

每个 code-review 阶段顺序运行。默认有 3 次代码评审（Sonnet → Opus → Sonnet），可配置。

每个评审者检查：
- OWASP Top 10 安全检查清单
- 错误处理、资源管理、配置
- 代码质量、并发、日志
- 验收标准验证（`user-story.json` 中的每个 AC 必须被验证）

### 阶段 6：完成

所有评审通过后：
1. 向用户报告结果
2. 删除 pipeline 团队（清理任务状态）
3. 关闭 session manager

## 动态修复任务和重新评审

当评审返回 `needs_changes` 时：

1. 创建**修复任务**，被当前评审阻塞
2. 为**同一阶段索引**创建**重新评审任务**，被修复阻塞
3. Pipeline 中的下一个阶段被重新评审阻塞

重新评审覆写相同的输出文件（例如 `code-review-2.json`）。下一个评审者在当前评审者批准之前无法开始。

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
| `user-story.json` | Requirements gatherer | 标题、需求、验收标准、范围 |
| `plan-refined.json` | Planner | 技术方案、步骤、测试计划、风险评估 |
| `plan-review-{N}.json` | Plan reviewer | 状态、摘要、需求覆盖 |
| `impl-result.json` | Implementer | 状态、已更改文件、测试结果 |
| `code-review-{N}.json` | Code reviewer | 状态、检查清单、问题、AC 验证 |
| `analysis-*.json` | 专家队友 | 特定领域的分析发现 |
