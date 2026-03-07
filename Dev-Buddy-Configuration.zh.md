# Dev Buddy 配置

## 配置文件位置

| 文件 | 用途 | 创建方式 |
|------|------|----------|
| `~/.vcp/dev-buddy.json` | Pipeline 阶段配置（哪些阶段、provider、模型） | 首次运行时自动创建默认配置 |
| `~/.vcp/ai-presets.json` | AI provider preset（subscription、API、CLI） | 自动创建 `anthropic-subscription` 默认值 |
| `~/.vcp/dev-buddy-chatroom.json` | Chatroom 参与者和最大轮数 | 首次运行时自动创建默认配置 |

## Pipeline 配置 Schema

Pipeline 通过 `~/.vcp/dev-buddy.json` 配置。包含两个有序的阶段数组 —— 一个用于功能开发，一个用于 bug 修复 —— 以及全局设置。

```json
{
  "feature_pipeline": [
    { "type": "requirements", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "planning", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "plan-review", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "plan-review", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "plan-review", "provider": "my-codex-preset", "model": "o3" },
    { "type": "implementation", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "code-review", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "code-review", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "code-review", "provider": "my-codex-preset", "model": "o3" }
  ],
  "bugfix_pipeline": [
    { "type": "rca", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "rca", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "plan-review", "provider": "my-codex-preset", "model": "o3" },
    { "type": "implementation", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "code-review", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "code-review", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "code-review", "provider": "my-codex-preset", "model": "o3" }
  ],
  "max_iterations": 10,
  "team_name_pattern": "pipeline-{BASENAME}-{HASH}"
}
```

## 阶段类型

每个阶段条目有三个必需字段：`type`、`provider` 和 `model`。

| 类型 | 单例 | 允许用于 | Agent | 输出文件 |
|------|------|----------|-------|----------|
| `requirements` | 是 | 仅 feature | requirements-gatherer | `user-story/`（多文件目录） |
| `planning` | 是 | 仅 feature | planner | `plan/`（多文件目录） |
| `plan-review` | 否 | feature, bugfix | plan-reviewer | `plan-review-{provider}-{model}-{index}-v{V}.json` |
| `implementation` | 是 | feature, bugfix | implementer | `impl-result.json` |
| `code-review` | 否 | feature, bugfix | code-reviewer | `code-review-{provider}-{model}-{index}-v{V}.json` |
| `rca` | 否 | 仅 bugfix | root-cause-analyst | `rca-{provider}-{model}-{index}-v{V}.json` |

### 阶段条目格式

```json
{ "type": "<stage-type>", "provider": "<preset-name>", "model": "<model-id>" }
```

- **`type`** —— 上述 6 种阶段类型之一
- **`provider`** —— 在 `~/.vcp/ai-presets.json` 中定义的 preset 名称
- **`model`** —— 模型标识符（必须匹配 `/^[a-zA-Z0-9._-]+$/`）
- **`parallel`** *（可选）* —— 设置为 `true` 可与相邻的 parallel 阶段并发运行（形成并行组）

### 约束条件

- **单例阶段**（`requirements`、`planning`、`implementation`）每个 pipeline 最多出现一次
- **`requirements` 和 `planning`** 仅限 feature —— 不允许在 bugfix pipeline 中使用
- **`rca`** 仅限 bugfix —— 不允许在 feature pipeline 中使用
- 每个 pipeline 必须有**至少一个** `implementation` 阶段
- **`model`** 在每个阶段条目上都是必需的

### 配置验证

`loadPipelineConfig()` 在 pipeline 启动时验证配置文件：
- 每个阶段必须有 `type`、`provider` 和 `model`
- 强制执行单例约束
- 阶段类型针对 6 种允许的类型进行验证
- 检查 pipeline 特定的阶段限制
- 如果文件缺失，返回出厂默认值

## 默认 Pipeline

### 功能开发 Pipeline（9 个阶段）

| 阶段 | 类型 | Agent | 模型 |
|------|------|-------|------|
| 1 | requirements | requirements-gatherer | opus |
| 2 | planning | planner | opus |
| 3 | plan-review | plan-reviewer | sonnet |
| 4 | plan-review | plan-reviewer | opus |
| 5 | plan-review | plan-reviewer | sonnet |
| 6 | implementation | implementer | sonnet |
| 7 | code-review | code-reviewer | sonnet |
| 8 | code-review | code-reviewer | opus |
| 9 | code-review | code-reviewer | sonnet |

### Bug 修复 Pipeline（7 个阶段）

| 阶段 | 类型 | Agent | 模型 |
|------|------|-------|------|
| 1 | rca | root-cause-analyst | sonnet |
| 2 | rca | root-cause-analyst | opus |
| 3 | plan-review | plan-reviewer | sonnet |
| 4 | implementation | implementer | sonnet |
| 5 | code-review | code-reviewer | sonnet |
| 6 | code-review | code-reviewer | opus |
| 7 | code-review | code-reviewer | sonnet |

## `phased_reviews`（Implementation 阶段）

Implementation 阶段条目上的可选数组。配置逐步评审者，在下一步骤开始前验证每个计划步骤。

```json
{
  "type": "implementation",
  "provider": "anthropic-subscription",
  "model": "sonnet",
  "phased_reviews": [
    { "provider": "anthropic-subscription", "model": "sonnet" },
    { "provider": "my-api-preset", "model": "claude-sonnet-4", "parallel": true }
  ]
}
```

每个条目有 `provider`（字符串，必需）、`model`（字符串，必需）和 `parallel`（布尔值，可选）。每个 implementation 阶段最多 10 个条目。在非 implementation 阶段设置 `phased_reviews` 会导致验证失败。

详情请参阅 [[分步评审|Dev-Buddy-Phased-Reviews.zh]]。

## `max_phased_iterations`

控制分步实现期间**每个评审批次**的修复/重新评审循环最大次数。默认：`3`。

当 phased reviewer 返回 `needs_changes` 时，编排器为该批次创建修复 + 重新评审任务。达到 `max_phased_iterations` 次尝试后，pipeline 暂停并要求用户介入。批次被批准后计数器重置。

## `review_interval`

控制分步评审的触发频率。默认：`1`（每个步骤后评审）。

设为 `N` 则每 N 个步骤触发一次评审批次，而非每步都评审。例如 `"review_interval": 3` 表示每实现 3 个步骤后运行一次评审批次。

## `max_iterations`

控制所有 pipeline 阶段中修复/重新评审循环的最大次数。默认：`10`。

当评审者返回 `needs_changes` 时，编排器创建修复 + 重新评审任务。达到 `max_iterations` 次总重新评审后，pipeline 停止并询问用户。

## `team_name_pattern`

控制 pipeline 任务团队的命名模式。默认：`"pipeline-{BASENAME}-{HASH}"`。

- `{BASENAME}` —— 项目路径的最后一个目录组件（清洗后，最多 20 字符）
- `{HASH}` —— 规范化项目路径的 SHA-256 哈希的前 6 个字符

## Chatroom 配置

Chatroom 独立于 pipeline 配置，通过 `~/.vcp/dev-buddy-chatroom.json` 管理：

```json
{
  "participants": [
    { "preset": "MiniMax-API", "model": "MiniMax-M2.5" },
    { "preset": "Qwen-API", "model": "qwen3.5-plus" }
  ],
  "max_rounds": 3
}
```

### `participants`

0–10 个参与者对象的数组。每个参与者引用一个 AI preset 和模型：

| 字段 | 类型 | 必需 | 描述 |
|------|------|------|------|
| `preset` | 字符串 | 是 | `~/.vcp/ai-presets.json` 中的 preset 名称 |
| `model` | 字符串 | 是 | 模型标识符（必须匹配 `/^[a-zA-Z0-9._-]+$/`） |

用作参与者的 CLI preset 必须配置 `one_shot_args_template`。配置允许 0 个参与者用于保存，但 `/dev-buddy-chatroom` 执行时至少需要 1 个。

### `max_rounds`

整数 1–10。默认：`3`。控制在达成共识前的最大讨论轮数。

完整使用和工作流文档请参阅 [[Chatroom|Dev-Buddy-Chatroom.zh]]。

## Web 门户

启动可视化配置界面：

```
/dev-buddy-config
```

Web 门户提供：

| 标签页 | 功能 |
|--------|------|
| **AI Presets** | 列出、添加、更新、移除 preset；显示/隐藏 API 密钥；保存前后均可测试连通性 |
| **Pipeline Config** | 配置每个 pipeline 使用哪些阶段，支持拖拽排序 |
| **Chatroom** | 配置 chatroom 参与者（preset + 模型）和最大讨论轮数 |

门户运行在 localhost，自动打开浏览器，60 分钟无活动后自动关闭。

### 测试 Preset

你可以通过两种方式测试 preset 连通性：

- **已保存的 preset** —— 点击 preset 卡片上的 "Test" 按钮，使用已保存的凭据验证连通性
- **保存前测试** —— 在添加或编辑 preset 时，点击 "Test Connectivity"（API）或 "Test Command"（CLI）在保存前验证凭据

API preset 通过向 provider 端点发送最小请求来测试每个模型。CLI preset 验证命令是否存在于 `$PATH` 中。Subscription preset 无需连通性测试。

## CLI 管理

基于终端的 preset 管理：

```
/dev-buddy-manage-presets
```

提供列出、添加、更新和移除 AI provider preset 的操作。详情请参见 [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets.zh]]。
