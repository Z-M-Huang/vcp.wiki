# Dev Buddy 配置

## 配置文件

**位置:** `~/.vcp/dev-buddy.json`

**格式:** v3（基于执行器）。首次加载时自动从 v2 迁移并备份。

**管理方式:** 使用 `/dev-buddy-config` Web 门户或直接编辑 JSON。

## v3 配置结构

```json
{
  "version": "3.0",
  "executors": {
    "opus-planner": {
      "system_prompt": "planner",
      "preset": "anthropic-subscription",
      "model": "opus"
    }
  },
  "stages": {
    "requirements": { "executors": [{ "name": "default-requirements" }] },
    "planning": { "executors": [{ "name": "opus-planner" }] },
    "plan-review": { "executors": [{ "name": "sonnet-reviewer" }] },
    "implementation": { "executors": [{ "name": "default-implementer" }] },
    "code-review": { "executors": [{ "name": "sonnet-reviewer", "parallel": true }, { "name": "codex-reviewer", "parallel": true }] },
    "rca": { "executors": [{ "name": "default-rca-sonnet", "parallel": true }, { "name": "default-rca-opus", "parallel": true }] }
  },
  "feature_pipeline": ["requirements", "planning", "plan-review", "implementation", "code-review"],
  "bugfix_pipeline": ["rca", "requirements", "planning", "plan-review", "implementation", "code-review"],
  "max_iterations": 10,
  "max_tdd_iterations": 5
}
```

## 配置部分

### 执行器 (Executors)

| 字段 | 必填 | 描述 |
|------|------|------|
| `system_prompt` | 是 | 系统提示词名称 |
| `preset` | 是 | AI 预设名称 |
| `model` | 是 | 模型标识符 |

### 阶段 (Stages)

6 种固定阶段类型。`parallel: true` 的相邻执行器同时运行。

`rca` 阶段仅允许在 bugfix pipeline 中使用。

### 验证规则

- **实现阶段：** 最多 1 个执行器（`max_executors: 1`）
- **合成器规则：** 如果一个阶段有超过 1 个执行器，最后一个执行器必须为 `parallel: false`（或省略 `parallel`）。它充当合成器。
- **活跃流水线阶段：** `feature_pipeline` 或 `bugfix_pipeline` 中引用的每个阶段必须至少有 1 个执行器
- **Parallel 字段：** 存在时必须为布尔值

### 设置

| 设置 | 默认值 | 描述 |
|------|--------|------|
| `max_iterations` | 10 | 每次流水线运行的最大修复/重审迭代 |
| `max_tdd_iterations` | 5 | 每个实现步骤的最大测试失败重试次数 |

## 从 v2 迁移

首次加载时自动迁移，v2 配置备份到 `~/.vcp/dev-buddy.json.v2.backup`。无需手动操作。
