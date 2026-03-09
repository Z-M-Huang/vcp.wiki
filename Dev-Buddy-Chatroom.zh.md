# Dev Buddy Chatroom (PK Stage)

## 什么是 Chatroom？

Chatroom 是一个**独立编排 skill**，用于多 AI 竞争性辩论。它将一个话题同时发送给所有已配置的 AI 参与者和 Claude，综合最佳方案，然后迭代直至达成共识或达到最大轮数。

与功能开发和 bug 修复 pipeline 不同，chatroom 直接管理自己的多轮讨论循环 —— 不依赖 pipeline-driver、无任务基础设施、无分阶段执行。

**适用场景：**
- 架构和设计决策
- 多方案权衡分析
- 获取技术策略的多元视角
- 在实现前验证计划

## 使用方法

```
/dev-buddy-chatroom <话题>
```

### 示例

```
/dev-buddy-chatroom 我们应该如何为 API 设计缓存层架构？
/dev-buddy-chatroom 为支付服务设计一个重试策略
/dev-buddy-chatroom 从 REST 迁移到 GraphQL 的最佳方案是什么？
```

## 工作原理

Chatroom 遵循 6 步流程：

1. **解析与加载配置** —— 提取话题，加载 `~/.vcp/dev-buddy-chatroom.json`，验证参与者和 preset，生成 session ID
2. **开场轮（分发）** —— 将话题并行发送给所有参与者，同时 Claude 内联生成自己的立场
3. **收集响应** —— **逐个**顺序轮询每个参与者的响应（记录任何失败）
4. **综合与共识检查** —— 结合最佳观点，检查 AGREE/DISAGREE/PARTIAL 关键词
5. **后续轮次** —— 如果仍有分歧，优化综合方案并重复分发（回到第 2 步模式）
6. **展示结果与清理** —— 显示最终综合结果和参与者立场，清理 session 文件

### Claude 作为参与者

Claude **始终是辩论的参与者**。当外部参与者作为后台任务被调度时，Claude 在分发步骤中内联生成自己的开场立场。这意味着每次辩论至少有 Claude 的分析加上外部响应。

### 参与者类型

参与者可以是 Dev Buddy 支持的任何 preset 类型：

| 类型 | 运行方式 |
|------|----------|
| **Subscription** | Claude Code 子代理（Task 工具）—— 进程内运行 |
| **API** | One-shot runner → API task runner —— 生成外部进程 |
| **CLI** | One-shot runner → CLI 工具（如 Codex）—— 生成外部进程 |

每轮中所有参与者**并行启动**。但响应需要**逐个收集** —— 每次只轮询一个参与者 —— 这是由于 Claude Code 的限制（见下方[响应收集](#响应收集)）。

## Session 管理

每个 chatroom session 生成唯一的 session ID：`{PROJHASH}-{时间戳}-{随机数}`，其中：
- `{PROJHASH}` —— 项目目录 SHA-256 哈希的前 8 个字符
- `{时间戳}` —— session 开始时的 `Date.now()`
- `{随机数}` —— `crypto.randomBytes(2)` 生成的 4 位十六进制字符

参与者被分配从零开始的索引（`p0`、`p1`、`p2`、...）。

### Output ID 机制

API/CLI 参与者的结果通过 `one-shot-runner.ts` 的 `--output-id` 标志来捕获。每次分发获得唯一的 output ID：

```
cr-{SESSION_ID}-p{索引}-r{轮次}
```

One-shot runner 将结果 JSON 写入 `{TMPDIR}/.vcp/oneshot/{output-id}.json`，使用 `O_CREAT | O_EXCL | O_WRONLY`，权限模式 `0o600` —— 确保原子化、不覆盖、权限安全的文件创建。

### Heredoc 定界符安全

每个分发轮次生成随机的 heredoc 定界符（`VCPTASK_{8位十六进制}`）以防止任务内容的注入。固定定界符如 `TASK_EOF` 在提示文本包含相同字符串时会中断。

## 响应收集

**响应必须逐个轮询。** Claude Code 会将 `TaskOutput` 的失败级联传播到同一消息中的所有兄弟工具调用（"Sibling tool call errored"）。如果在一条消息中发起多个 `TaskOutput` 调用且其中一个失败，则全部失败。

Chatroom 对 API/CLI 参与者使用两阶段检索模式：

1. **等待完成** —— 调用 `TaskOutput(task_id, block: true, timeout: ...)` 并使用 preset 的超时时间（而非默认的 30 秒）
2. **读取输出文件** —— 读取 `{TMPDIR}/.vcp/oneshot/cr-{SESSION_ID}-p{i}-r{轮次}.json` 获取实际结果

**降级方案：** 如果 `TaskOutput` 本身出错（例如任务已被清理），则直接读取输出文件 —— 任务可能已经完成并写入了结果。

Subscription 参与者不需要轮询 —— 它们的结果由 Task 工具直接返回。

### CLI 输出规范化

CLI 工具（如 Codex）可能在实际响应旁边发出 ANSI 转义序列、横幅和进度输出。Chatroom 使用模式 `/\x1b\[[0-9;]*[a-zA-Z]/g` 剥离 ANSI 序列，并在响应的**任何位置**搜索共识关键词，而不仅仅是开头。

### 法定人数规则

Chatroom 至少需要 **1 个外部响应 + Claude 自身的响应**才能继续。如果所有外部参与者都失败，则报告错误并停止。

## 配置

Chatroom 通过 `~/.vcp/dev-buddy-chatroom.json` 配置。可使用 `/dev-buddy-config` Web 门户（Chatroom 标签页）或手动编辑此文件。

```json
{
  "participants": [
    { "preset": "minimax", "model": "MiniMax-M2.5" },
    { "preset": "Bailian", "model": "qwen3.5-plus" },
    { "preset": "Bailian", "model": "kimi-k2.5" }
  ],
  "max_rounds": 3
}
```

### 字段

| 字段 | 类型 | 必需 | 默认值 | 约束 |
|------|------|------|--------|------|
| `participants` | 数组 | 是 | `[]` | 0–10 个对象 |
| `max_rounds` | 整数 | 是 | `3` | 1–10 |

### 参与者对象

| 字段 | 类型 | 必需 | 描述 |
|------|------|------|------|
| `preset` | 字符串 | 是 | `~/.vcp/ai-presets.json` 中的 AI preset 名称 |
| `model` | 字符串 | 是 | 模型标识符（必须匹配 `/^[a-zA-Z0-9._-]+$/`） |

用作 chatroom 参与者的 CLI preset 必须配置 `one_shot_args_template`。

完整配置详情请参阅 [[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]，preset 设置请参阅 [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets.zh]]。

## 讨论轮次

每一轮遵循以下模式：

1. Claude 提出综合方案（或在第 1 轮生成自己的分析）
2. 所有参与者收到带有讨论提示的话题/综合方案
3. 每个参与者以 **AGREE**、**DISAGREE** 或 **PARTIAL** 回应，后跟分析
4. 如果全部同意 → 达成共识，进入结果展示
5. 如果有人不同意且仍有剩余轮数 → Claude 优化综合方案并开始下一轮
6. 如果达到最大轮数 → 无论如何进入结果展示

### 共识检测

Chatroom 在每个响应的**任何位置**搜索共识关键词（不仅仅是开头）：

- **AGREE** —— 参与者接受综合方案
- **DISAGREE: `<原因>`** —— 参与者提出具体反对理由
- **PARTIAL: `<接受部分>` / `<争议部分>`** —— 部分同意

如果未找到关键词，则解读整体倾向来分类为同意/不同意/部分同意。

### 轮次提示

**第 1 轮**要求参与者就话题提供分析、建议和推理。

**后续轮次**包含原始话题、辩论历史摘要、当前综合方案，并要求参与者以 AGREE/DISAGREE/PARTIAL 回应。

## 错误处理

| 场景 | 行为 |
|------|------|
| 无配置文件 | 报错 —— 建议编辑 `~/.vcp/dev-buddy-chatroom.json` |
| 0 个参与者 | 报错 —— 至少需要 1 个参与者 |
| 配置验证失败 | 报告具体错误 |
| Preset 未找到 | 报错 —— 报告缺少哪个 preset |
| 模型不在 preset 中 | 报错 —— 列出该 preset 的可用模型 |
| 参与者超时 | 记录超时，继续处理其他响应 |
| 参与者错误 | 记录错误，继续处理其他响应 |
| 所有参与者失败 | 报告所有失败（法定人数不足） |

失败或超时的参与者不会阻塞讨论 —— chatroom 将继续处理收集到的响应，前提是满足法定人数规则。

## 已知限制

1. **参与者仓库修改：** API 参与者（通过 api-task-runner 的 Write/Edit/Bash 工具）和 CLI 参与者（通过其原生 shell 访问，如 Codex `--full-auto`）尽管有提示指令要求只读取和分析，仍然保留修改仓库的能力。这仅是提示级别的强制执行。

2. **CLI 输出噪音：** CLI 工具可能在实际响应旁边发出横幅、ANSI 序列、进度输出或调试文本。Chatroom 会剥离 ANSI 并在响应的任何位置搜索共识关键词，但噪音输出仍可能干扰综合。

3. **Web 门户：** 配置已支持通过 `/dev-buddy-config` Web 门户（Chatroom 标签页）或手动编辑 `~/.vcp/dev-buddy-chatroom.json`。

## 与 Pipeline 的区别

| 方面 | Chatroom | Pipeline |
|------|----------|----------|
| **编排** | 自管理的讨论循环 | Pipeline-driver 状态机 |
| **任务跟踪** | 无 —— 不使用 TaskCreate/TaskUpdate | 完整的任务基础设施，带 `blockedBy` 依赖 |
| **Agent 团队** | 无 —— 独立 skill | 基于团队的执行，使用命名 agent |
| **输出** | 对话式综合结果 | 结构化工件（用户故事、计划、评审） |
| **轮次** | 多轮共识寻求 | 基于阶段的顺序/并行执行 |
| **用途** | 创意讨论、设计讨论、计划验证 | 功能实现、bug 修复 |
