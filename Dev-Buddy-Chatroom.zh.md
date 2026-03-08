# Dev Buddy Chatroom

## 什么是 Chatroom？

Chatroom 是一个**独立编排 skill**，用于多模型讨论。它将一个话题发送给 N 个已配置的 AI 模型进行分析和讨论，迭代直至达成共识或达到最大轮数，然后向用户展示综合结果。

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

Chatroom 遵循 7 步流程：

1. **解析话题** —— 从用户消息中提取讨论话题
2. **加载配置** —— 读取 `~/.vcp/dev-buddy-chatroom.json`，验证参与者和 preset
3. **拟定草案** —— Claude 撰写初始方案/设计/分析
4. **分发** —— 将草案并行发送给所有已配置的参与者
5. **收集** —— **逐个**轮询每个参与者的响应（记录任何失败）
6. **评估共识** —— 检查 AGREE/DISAGREE；若存在分歧且仍有剩余轮数，更新草案并从第 4 步重复
7. **展示** —— 显示完整的讨论历史和最终综合结果

### 参与者类型

参与者可以是 Dev Buddy 支持的任何 preset 类型：

| 类型 | 运行方式 |
|------|----------|
| **Subscription** | Claude Code 子代理（Task 工具）—— 进程内运行 |
| **API** | One-shot runner → API task runner —— 生成外部进程 |
| **CLI** | One-shot runner → CLI 工具（如 Codex）—— 生成外部进程 |

每轮中所有参与者**并行启动**。但响应需要**逐个收集** —— 每次只轮询一个参与者 —— 这是由于 Claude Code 的限制（见下方[响应收集](#响应收集)）。

## 响应收集

**响应必须逐个轮询。** Claude Code 会将 `TaskOutput` 的失败级联传播到同一消息中的所有兄弟工具调用（"Sibling tool call errored"）。如果在一条消息中发起多个 `TaskOutput` 调用且其中一个失败，则全部失败。

Chatroom 对 API/CLI 参与者使用两阶段检索模式：

1. **等待完成** —— 调用 `TaskOutput(task_id, block: true, timeout: ...)` 并使用 preset 的超时时间（而非默认的 30 秒）
2. **读取输出文件** —— 读取 `/tmp/.vcp/oneshot/<output-id>.json` 获取实际结果（后台任务的 stdout 捕获不可靠）

**降级方案：** 如果 `TaskOutput` 本身出错（例如任务已被清理），则直接读取输出文件 —— 任务可能已经完成并写入了结果。

Subscription 参与者不需要轮询 —— 它们的结果由 Task 工具直接返回。

## 配置

Chatroom 通过 `~/.vcp/dev-buddy-chatroom.json` 配置。使用 `/dev-buddy-config` 通过 Web 门户的 Chatroom 标签页进行管理。

```json
{
  "participants": [
    { "preset": "MiniMax-API", "model": "MiniMax-M2.5" },
    { "preset": "Qwen-API", "model": "qwen3.5-plus" },
    { "preset": "Kimi-API", "model": "kimi-k2.5" }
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

完整配置详情和 Web 门户请参阅 [[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]。

## 讨论轮次

每一轮遵循以下模式：

1. Claude 提出草案（或基于先前反馈更新的草案）
2. 所有参与者收到带有讨论提示的草案
3. 每个参与者以 **AGREE** 或 **DISAGREE** 开头回应，后跟分析
4. 如果全部同意 → 达成共识，进入综合阶段
5. 如果有人不同意且仍有剩余轮数 → Claude 更新草案并开始下一轮
6. 如果达到最大轮数 → 无论如何进入综合阶段

### 共识检测

Chatroom 在每个响应的开头查找明确的 **AGREE** 或 **DISAGREE** 声明。如果含糊不清，则解读整体倾向。

### 轮次提示

**第 1 轮**要求参与者：
- 明确表示 AGREE 或 DISAGREE
- 识别优点
- 识别不足或改进点
- 如果不同意，提出替代方案

**后续轮次**包含对话历史，询问更新后的方案是否解决了先前的问题。

## 错误处理

| 场景 | 行为 |
|------|------|
| 无配置文件 | 报错 —— 建议使用 `/dev-buddy-config` |
| 0 个参与者 | 报错 —— 执行至少需要 1 个参与者 |
| Preset 未找到 | 报错 —— 报告缺少哪个 preset |
| 模型不在 preset 中 | 报错 —— 列出该 preset 的可用模型 |
| 参与者超时 | 记录超时，继续处理其他响应 |
| 参与者错误 | 记录错误，继续处理其他响应 |
| 所有参与者失败 | 报告所有失败，建议检查 preset 配置 |

失败或超时的参与者不会阻塞讨论 —— chatroom 将继续处理收集到的响应。

## 与 Pipeline 的区别

| 方面 | Chatroom | Pipeline |
|------|----------|----------|
| **编排** | 自管理的讨论循环 | Pipeline-driver 状态机 |
| **任务跟踪** | 无 —— 不使用 TaskCreate/TaskUpdate | 完整的任务基础设施，带 `blockedBy` 依赖 |
| **Agent 团队** | 无 —— 独立 skill | 基于团队的执行，使用命名 agent |
| **输出** | 对话式综合结果 | 结构化工件（用户故事、计划、评审） |
| **轮次** | 多轮共识寻求 | 基于阶段的顺序/并行执行 |
| **用途** | 创意讨论、设计讨论、计划验证 | 功能实现、bug 修复 |
