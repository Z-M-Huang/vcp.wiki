# Dev Buddy 配置

## 配置文件

**位置:** `~/.vcp/dev-buddy.json`

**格式:** v5（Ralph 循环格式）。首次加载时自动从 v2/v3/v4 迁移并备份。

**管理方式:** 使用 `/dev-buddy-config` Web 门户或直接编辑 JSON。

## v5 配置结构

```json
{
  "version": "5.0",
  "stages": {
    "discovery": {
      "executors": [{ "system_prompt": "discoverer", "preset": "anthropic-subscription", "model": "sonnet" }]
    },
    "ralph-requirements": {
      "executors": [{ "system_prompt": "ralph-requirements-analyst", "preset": "anthropic-subscription", "model": "opus" }]
    },
    "decomposition": {
      "executors": [{ "system_prompt": "decomposer", "preset": "anthropic-subscription", "model": "opus" }]
    },
    "ralph-build": {
      "executors": [{ "system_prompt": "unit-builder", "preset": "anthropic-subscription", "model": "sonnet" }]
    },
    "ralph-code-review": {
      "executors": [{ "system_prompt": "ralph-code-reviewer", "preset": "anthropic-subscription", "model": "sonnet" }]
    },
    "ralph-uat": {
      "executors": [{ "system_prompt": "uat-evaluator", "preset": "anthropic-subscription", "model": "sonnet" }]
    }
  },
  "pipelines": {
    "ralph": ["discovery", "ralph-requirements", "decomposition", "ralph-build", "ralph-code-review", "ralph-uat"]
  },
  "max_iterations": 10,
  "max_build_attempts": 3,
  "max_outer_iterations": 3
}
```

## 配置部分

### 执行器 (Executors)

执行器在阶段中内联定义：

```json
{
  "system_prompt": "ralph-code-reviewer",
  "preset": "anthropic-subscription",
  "model": "sonnet",
  "parallel": true
}
```

| 字段 | 必填 | 描述 |
|------|------|------|
| `system_prompt` | 是 | 角色提示词名称（来自 `system-prompts/built-in/` 或 `~/.vcp/system-prompts/`） |
| `preset` | 是 | AI preset 名称（来自 `~/.vcp/ai-presets.json`） |
| `model` | 是 | 模型标识符 |
| `parallel` | 否 | 为 `true` 时与其他并行执行器同时运行 |

### 阶段 (Stages)

6 种固定的 Ralph 阶段类型：

| 阶段类型 | 描述 | 最大执行器数 |
|---------|------|------------|
| `discovery` | 多 AI 代码库和应用探索 | 无限制 |
| `ralph-requirements` | AC 和 UAT 场景设计 | 无限制 |
| `decomposition` | 任务分解为约 50 行代码单元 | 无限制 |
| `ralph-build` | 逐单元实现 | 1 |
| `ralph-code-review` | 多 AI 语义漂移检测 | 无限制 |
| `ralph-uat` | Playwright 测试执行 | 1 |

### 验证规则

- **ralph-build 和 ralph-uat：** 最多 1 个执行器（`max_executors: 1`）
- **合成器规则：** 如果阶段有超过 1 个执行器，最后一个执行器必须为 `parallel: false`（或省略 `parallel`）
- **活跃 pipeline 阶段：** pipeline 中引用的每个阶段必须至少有 1 个执行器
- **system_prompt 验证：** 必须匹配已有的内置或自定义角色提示词名称

### 设置

| 设置 | 默认值 | 描述 |
|------|--------|------|
| `max_iterations` | 10 | code review 最大修复/重审迭代 |
| `max_build_attempts` | 3 | 每个单元的最大 build 重试次数（由 `build-loop-runner.ts` 机械执行） |
| `max_outer_iterations` | 3 | 最大 UAT 外循环迭代（UAT -> BUILD -> REVIEW -> UAT） |
| `max_discovery_iterations` | 3 | discovery 内部对抗性验证最大迭代 |
| `max_requirements_iterations` | 3 | requirements 内部对抗性验证最大迭代 |
| `max_decomposition_iterations` | 2 | decomposition 内部对抗性验证最大迭代 |

## 文件位置

| 文件 | 用途 |
|------|------|
| `~/.vcp/dev-buddy.json` | 主配置（v5 格式） |
| `~/.vcp/ai-presets.json` | AI provider preset |
| `~/.vcp/system-prompts/*.md` | 自定义系统提示词 |
| `.vcp/plan/ralph-{slug}.md` | 主计划 — 状态、Discovery、Requirements、单元表 |
| `.vcp/plan/ralph/{slug}/unit-{N}.md` | 每单元计划 — 静态 LLM 撰写的规格 + runner 尾部（状态、尝试次数、审查反馈、最新构建尝试） |

## 迁移

配置在首次加载时自动迁移到 v5。旧阶段类型映射到 Ralph 等价物：

| 旧阶段 | 新阶段 |
|--------|--------|
| requirements | ralph-requirements |
| planning | decomposition |
| plan-review | discovery |
| implementation | ralph-build |
| code-review | ralph-code-review |
| rca | discovery |

旧 pipeline 替换为 `ralph` pipeline。原配置备份到 `~/.vcp/dev-buddy.json.{version}.backup`。

所有迁移无需手动操作。
