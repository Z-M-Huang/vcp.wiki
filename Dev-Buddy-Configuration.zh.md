# Dev Buddy 配置

## 文件

| 文件 | 用途 |
|------|------|
| `~/.vcp/dev-buddy.json` | v5 阶段、pipeline 和重试设置 |
| `~/.vcp/ai-presets.json` | v2 provider presets，支持 subscription、API、CLI executor |
| `~/.vcp/system-prompts/*.md` | 可选自定义 role prompt |
| `.vcp/plan/` | legacy stage-skill Ralph 计划和逐单元 JSON 状态 |
| `.vcp/ralph/<run-id>/` | MCP 骨架 Ralph run 状态 |

## v5 Schema

```json
{
  "version": "5.0",
  "stages": {
    "discovery": { "executors": [{ "system_prompt": "discoverer", "preset": "anthropic-subscription", "model": "sonnet" }] },
    "ralph-requirements": { "executors": [{ "system_prompt": "ralph-requirements-analyst", "preset": "anthropic-subscription", "model": "opus" }] },
    "decomposition": { "executors": [{ "system_prompt": "decomposer", "preset": "anthropic-subscription", "model": "opus" }] },
    "ralph-build": { "executors": [{ "system_prompt": "unit-builder", "preset": "anthropic-subscription", "model": "sonnet" }] },
    "ralph-code-review": { "executors": [{ "system_prompt": "ralph-code-reviewer", "preset": "anthropic-subscription", "model": "sonnet" }] },
    "ralph-uat": { "executors": [{ "system_prompt": "uat-evaluator", "preset": "anthropic-subscription", "model": "sonnet" }] },
    "unit-review": { "executors": [] }
  },
  "pipelines": {
    "ralph": ["discovery", "ralph-requirements", "decomposition", "ralph-build", "ralph-code-review", "ralph-uat"]
  },
  "max_iterations": 10,
  "max_build_attempts": 3,
  "max_outer_iterations": 3,
  "max_discovery_iterations": 3,
  "max_requirements_iterations": 3,
  "max_decomposition_iterations": 2
}
```

`plan-lint` 是 decomposition 和 build 之间的 gate，不列在 `pipelines.ralph` 中。`unit-review` 是可选阶段；当 executor 数组为空时禁用。

## Stage 类型

| Stage | Role Prompt | 说明 |
|-------|-------------|------|
| `discovery` | `discoverer` | 多 AI 代码库和运行应用探索 |
| `ralph-requirements` | `ralph-requirements-analyst` | AC、UAT 场景、风险 |
| `decomposition` | `decomposer` | 单元计划、合约、反压命令 |
| `plan-lint` | 仅 stage definition | 沙箱验证，无 executor 配置 |
| `ralph-build` | `unit-builder` | 单个 build executor，逐单元循环 |
| `unit-review` | `unit-reviewer` | 可选逐单元语义审查 |
| `ralph-code-review` | `ralph-code-reviewer` | 多 AI 流追踪 |
| `ralph-uat` | `uat-evaluator` | 单个 UAT executor |

## Executor 格式

```json
{
  "system_prompt": "ralph-code-reviewer",
  "preset": "openai-api",
  "model": "gpt-5.4",
  "parallel": true
}
```

规则：
- `system_prompt`、`preset`、`model` 必填。
- 相邻且 `parallel: true` 的 executor 会并行运行。
- 多 executor 阶段的最后一个 executor 是 synthesizer，不能并行。
- `ralph-build` 和 `ralph-uat` 是单 executor 阶段。

## 迁移

`pipeline-config.ts` 首次加载时会将 v2、v3、v4 配置自动迁移到 v5，并在原文件旁写入备份。旧的 feature/bugfix pipeline 会变成 `pipelines.ralph`；旧 stage 名称映射到以上 Ralph stage 名。

## 管理

```text
/dev-buddy-config
```

Codex 使用 `$dev-buddy-config`。

CLI 验证：

```bash
bun plugins/dev-buddy/scripts/pipeline-config.ts validate --cwd /path/to/project
```
