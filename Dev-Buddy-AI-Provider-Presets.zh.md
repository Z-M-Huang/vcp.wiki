# AI Provider Presets

Preset 配置每个 pipeline 阶段使用哪些 AI provider。存储于 `~/.vcp/ai-presets.json`。

## Preset 类型

Dev Buddy 支持三种 preset 类型：

### Subscription Preset

通过 Task 工具使用 Claude（你现有的 Claude Code 订阅）。无需 API 密钥。

```json
{
  "type": "subscription",
  "name": "My Claude Subscription"
}
```

这是默认值 —— 首次运行时自动创建 `anthropic-subscription` preset。支持 `sonnet`、`opus` 和 `haiku` 模型。

### API Preset

连接到任何 Anthropic 兼容或 OpenAI 兼容的端点。需要 API 密钥。

```json
{
  "type": "api",
  "name": "OpenRouter",
  "base_url": "https://openrouter.ai/api/v1",
  "api_key": "sk-or-...",
  "models": ["anthropic/claude-sonnet-4-5", "anthropic/claude-opus-4"]
}
```

API preset 使用按需调用的任务运行器（`api-task-runner.ts`），根据 `protocol` 字段使用 Vercel AI SDK 配合相应的 provider 构造器，执行单个任务，将 JSON 输出到 stdout 后退出。每次调用都是独立的 —— 多个实例可以安全并行运行。工具（read、write、edit、bash、glob、grep）由 `agentool` 库提供。

**可选 API 字段：**

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `protocol` | `'anthropic'` \| `'openai'` | `'anthropic'` | API 协议 —— 决定使用哪个 Vercel AI SDK provider 构造器 |
| `reasoning_effort` | string | — | 仅 OpenAI：`'minimal'`、`'low'`、`'medium'`、`'high'` 或 `'xhigh'` |
| `max_output_tokens` | number | 16384 | 仅 OpenAI：每次 API 调用的最大输出 token 数。必须为正整数且 ≤ 1,000,000 |
| `timeout_ms` | number | 300000 | 每任务超时时间（毫秒，默认 5 分钟） |

**协议路由：**

| 协议 | Vercel AI SDK Provider | API 风格 |
|------|----------------------|-----------|
| `anthropic`（默认） | `@ai-sdk/anthropic` | Anthropic Messages API |
| `openai` | `@ai-sdk/openai`（Chat Completions） | OpenAI Chat Completions API |

凭据（`api_key`、`base_url`）直接传递给 provider 构造器——无需环境变量映射。

**示例：OpenAI 兼容 API preset：**

```json
{
  "type": "api",
  "name": "My OpenAI Provider",
  "protocol": "openai",
  "base_url": "https://api.example.com",
  "api_key": "sk-...",
  "models": ["gpt-5"],
  "reasoning_effort": "medium",
  "max_output_tokens": 4096
}
```

`protocol` 字段在 Web 门户中始终可编辑。设置 `max_output_tokens` 后，连通性测试会使用该值；如果模型拒绝该值（HTTP 400 token 限制错误），门户会显示提示建议降低该值。Base URL 规范化会在保存时自动去除尾部的 `/v1` 或 `/v1/`。

### CLI Preset

调用外部 CLI 工具（如 Codex CLI），使用命令模板。

```json
{
  "type": "cli",
  "name": "OpenAI Codex CLI",
  "command": "codex",
  "args_template": "exec --full-auto --model {model} {prompt}",
  "models": ["o3", "o4-mini"]
}
```

**`args_template` 中的可用占位符：**
- `{model}` —— 来自阶段配置的模型名称（针对 `models[]` 验证）
- `{output_file}` —— 派生的输出文件路径
- `{schema_path}` —— 用于结构化输出验证的 JSON schema 路径
- `{prompt}` —— AI 生成的评审/任务提示
- `{reasoning_effort}` —— 推理力度级别（仅当 `supports_reasoning_effort` 为 true 时）

**可选 CLI 字段：**

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `resume_args_template` | string | — | 恢复会话的模板 |
| `supports_resume` | boolean | false | CLI 工具是否支持会话恢复 |
| `supports_reasoning_effort` | boolean | false | 工具是否支持推理力度配置 |
| `reasoning_effort` | string | — | 默认推理力度：`low`、`medium`、`high` 或 `xhigh` |
| `timeout_ms` | number | 1200000 | 自定义超时时间（毫秒，默认 20 分钟） |

## 完整 Preset 配置格式

```json
{
  "version": "2.0",
  "presets": {
    "anthropic-subscription": {
      "type": "subscription",
      "name": "Anthropic Subscription"
    },
    "openrouter": {
      "type": "api",
      "name": "OpenRouter",
      "base_url": "https://openrouter.ai/api/v1",
      "api_key": "sk-or-...",
      "models": ["anthropic/claude-sonnet-4-5"]
    },
    "my-openai-provider": {
      "type": "api",
      "name": "My OpenAI Provider",
      "protocol": "openai",
      "base_url": "https://api.example.com",
      "api_key": "sk-...",
      "models": ["gpt-5"],
      "reasoning_effort": "medium",
      "max_output_tokens": 4096
    },
    "codex-cli": {
      "type": "cli",
      "name": "OpenAI Codex CLI",
      "command": "codex",
      "args_template": "exec --full-auto --model {model} {prompt}",
      "models": ["o3", "o4-mini"]
    }
  }
}
```

## 管理 Preset

### Web 门户

```
/dev-buddy-config
```

AI Presets 标签页提供可视化界面管理所有 preset，具有安全的凭据处理（密钥默认脱敏，带速率限制的显示按钮）。你可以在保存前后测试连通性 —— 在添加/编辑表单中点击 "Test Connectivity" 即可在保存前验证凭据。

### CLI 管理

```
/dev-buddy-config
```

操作：
- **列出** —— 显示所有 preset，凭据已脱敏
- **添加** —— 创建新的 preset（API、subscription 或 CLI）
- **更新** —— 修改现有 preset 的字段（读取-合并-写入）
- **移除** —— 删除 preset（如果在 pipeline 配置中被引用则警告）

## 在 Pipeline 配置中使用 Preset

在任何 pipeline 阶段的 `provider` 字段中按名称引用 preset：

```json
{
  "type": "code-review",
  "provider": "codex-cli",
  "model": "o3"
}
```

`model` 值必须在 preset 的 `models` 数组中（对于 API/CLI preset）或是有效的 Claude 模型名称（对于 subscription preset）。

## 安全性

- **密钥脱敏** —— API 密钥在所有日志输出和 Web 门户显示中脱敏（仅显示最后 4 个字符）
- **仅限 Localhost** —— Web 门户 CORS 限制为确切的 `http://localhost:{port}` 来源
- **自动关闭** —— Web 门户在 60 分钟无活动后关闭
- **环境变量** —— 优先通过环境变量而非硬编码提供凭据
- **模型验证** —— 模型标识符必须匹配 `/^[a-zA-Z0-9._-]+$/` 以防止 shell 元字符注入
- **文件权限** —— Preset 文件（`~/.vcp/ai-presets.json`）以 `0o600` 权限写入（仅所有者可读写）
- **直接 API 调用** —— API 任务运行器通过 Vercel AI SDK 直接调用 provider API（API preset 不生成子进程）
