# Dev Buddy Hooks 参考

Dev Buddy 使用两个 hook 进行 pipeline 执行。与 VCP 的 security gate（拦截危险代码模式）不同，这些 hook 提供 pipeline 特定的指导和评审验证。

## guidance-hook.ts

| 属性 | 值 |
|------|------|
| **文件** | `hooks/guidance-hook.ts` |
| **事件** | `UserPromptSubmit` |
| **行为** | 建议性（从不拦截） |
| **退出码** | 始终为 0 |

### 用途

通过读取 `.vcp/task/` 中的工件文件检测当前 pipeline 阶段，并将建议性指导注入 AI 的上下文。这帮助编排器保持方向，而无需记忆阶段特定的指令。

### 阶段检测

Hook 通过检查哪些 `.vcp/task/*.json` 文件存在来确定当前阶段：

- 无 `pipeline-tasks.json` → 无活跃 pipeline，不提供指导
- 有 `pipeline-tasks.json` → 读取 `resolved_config` 以确定阶段类型和数量
- 检查哪些输出文件存在以确定哪些阶段已完成
- 对于 bug-fix pipeline：通过检查存在多少个 `rca-*.json` 文件来检测 RCA 进度

### 指导输出

通过 JSON 向 stdout 发出系统消息。指导包括：
- 当前阶段名称和描述
- 验收标准数量提醒（当 `user-story/` 目录存在时）
- 阶段特定提醒（例如"不要跳过 plan review"、"验证所有 AC"）

### 关键设计选择

- **无状态跟踪** —— 阶段由存在哪些工件文件隐式确定（无状态）
- **失败开放** —— 始终退出 0，从不阻塞 pipeline
- **读取 `resolved_config`** —— 从 pipeline-tasks.json 快照中派生阶段信息，而非从 `~/.vcp/dev-buddy.json`

---

## review-validator.ts

| 属性 | 值 |
|------|------|
| **文件** | `hooks/review-validator.ts` |
| **事件** | `SubagentStop` |
| **行为** | 执行（可拦截） |
| **退出码** | 0（允许）或返回 `{"decision": "block", "reason": "..."}` |

### 用途

当 agent 完成任务时验证评审者输出。确保评审彻底且在批准之前实际验证了所有验收标准。

### 验证内容

Hook 在以下 agent 类型完成时运行：`plan-reviewer`、`code-reviewer`、`phased-reviewer`、`cli-executor`。

**对于 plan review（`plan-review-{provider}-{model}-{N}-v{V}.json`）：**
- 评审必须包含 `status` 字段
- 评审必须包含 `requirements_coverage` 映射
- 如果 status 为 `approved`，需求覆盖不得有缺失项

**对于 code review（`code-review-{provider}-{model}-{N}-v{V}.json`）：**
- 评审必须包含 `status` 字段
- 评审必须包含 `acceptance_criteria_verification`
- `user-story/acceptance-criteria.json` 中的所有验收标准必须被验证
- 如果 status 为 `approved`，不得有 AC 缺失或标记为未实现
- 拦截批准但有未验证验收标准的评审

**对于 phased review（`phased-review-{provider}-{model}-step-{N}-v{V}.json`）：**
- 评审必须是有效的 JSON，包含 `status` 字段和 `issues` 数组
- 缺少 phased-review 输出文件会被拦截
- 不要求验收标准验证（比完整代码评审更轻量的验证）

**对于 CLI executor 评审：**
- 验证 CLI 脚本确实被执行（transcript 检查）
- 验证输出文件已写入且包含预期字段

### 拦截规则

当以下情况返回 `{"decision": "block", "reason": "..."}`：
- 评审批准但有未验证的验收标准
- 评审缺少必需字段（status、coverage/verification）
- CLI 评审输出文件缺失或格式错误

### 派生文件列表

Hook 从 `pipeline-tasks.json` 中的 `resolved_config` **动态**派生预期评审文件列表。它读取阶段类型和索引以确定预期的 `plan-review-{provider}-{model}-{N}-v{V}.json` 和 `code-review-{provider}-{model}-{N}-v{V}.json` 文件。

### 重新评审限制

每个评审者最多 10 次重新评审后升级给用户。这防止了评审者持续请求更改时的无限评审循环。
