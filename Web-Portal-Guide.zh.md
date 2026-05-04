# Web 门户指南

`/dev-buddy-config` 启动 Dev Buddy 配置门户。Codex 使用 `$dev-buddy-config`。

## 管理内容

| 区域 | 文件 |
|------|------|
| Dev Buddy stages 和 settings | `~/.vcp/dev-buddy.json` v5 |
| AI provider presets | `~/.vcp/ai-presets.json` v2 |
| 自定义系统提示词 | `~/.vcp/system-prompts/*.md` |

## Stages

门户编辑以下 stage 的 executor 列表：

- `discovery`
- `ralph-requirements`
- `decomposition`
- `ralph-build`
- `ralph-code-review`
- `ralph-uat`
- `unit-review`

`plan-lint` 是 stage definition gate，不需要 executor。

## Presets

Preset 类型：

| 类型 | 用途 |
|------|------|
| `subscription` | Claude Code subscription 路径 |
| `api` | Anthropic/OpenAI 的 Vercel AI SDK provider 路径 |
| `cli` | 外部 CLI 进程路径 |

在 host-native subscription tool 外运行的 script-first flow 需要 API preset。

## Settings

重要值：

- `max_build_attempts`
- `max_outer_iterations`
- `max_discovery_iterations`
- `max_requirements_iterations`
- `max_decomposition_iterations`
- `config_port`
- `theme`

## 验证

门户写入 v5 配置并使用 `pipeline-config.ts` 验证：

- active pipeline stage 必须有 executor
- 可选 `unit-review` 可以为空
- singleton stage 保持单 executor
- 多 executor 阶段的最终 synthesizer 不能并行

## 故障排除

如果门户无法启动：

```bash
bun plugins/dev-buddy/scripts/pipeline-config.ts validate --cwd /path/to/project
```

如果端口被占用，修改 `~/.vcp/dev-buddy.json` 中的 `config_port`。
