# Web 门户指南

Dev Buddy Web 门户（`/dev-buddy-config`）提供了管理 AI 预设、流水线阶段和 chatroom 配置的可视化界面。本指南逐标签页介绍每个字段。

## 启动门户

```
/dev-buddy-config
```

门户在随机端口启动，尝试打开浏览器，60 分钟无活动后自动关闭。门户仅限 localhost 访问。

---

## 标签页 1：AI 预设

管理存储在 `~/.vcp/ai-presets.json` 中的 AI 提供商预设。

### 查看现有预设

每个预设显示为卡片，包含：预设名称、类型标签（subscription/api/cli）、显示名称、详细信息、操作按钮（Test、Edit、Remove）。

API 密钥**默认掩码**（显示前 3 个和最后 4 个字符，例如 `sk-***x789`）。点击 **Reveal** 临时显示完整密钥。

### 添加 Subscription 预设

Subscription 预设使用 Claude Code 订阅。默认的 `anthropic-subscription` 预设已自动创建。

1. 点击 **+ Add Preset**
2. 输入预设名称和显示名称
3. 选择 **Type: Subscription**
4. 点击 **Add Preset**

### 添加 API 预设

1. 点击 **+ Add Preset**
2. 选择 **Type: API**
3. 配置字段：

| 字段 | 说明 | 示例 |
|------|------|------|
| **API Format** | `Anthropic`（Claude 兼容）或 `OpenAI`（GPT 兼容） | Anthropic |
| **Base URL** | 提供商 API 端点（尾部 `/v1` 自动去除） | `https://openrouter.ai/api/v1` |
| **Provider Credential** | 此提供商的 API 密钥 | `sk-or-v1-abc123...` |
| **Models** | 逗号分隔的模型 ID（大小写敏感，仅允许字母/数字/点/连字符/下划线，不可用斜杠） | `claude-sonnet-4-5-20250514` |
| **Task Timeout** | 任务超时时间（分钟，默认 5） | `10` |

**仅 OpenAI 格式：** Reasoning Effort（可选）、Max Output Tokens（可选，默认 16384）。

4. 点击 **Test Connectivity** — 验证凭据，显示每个模型的通过/失败和延迟
5. 点击 **Add Preset**

### 添加 CLI 预设

1. 点击 **+ Add Preset**
2. 选择 **Type: CLI**
3. 配置字段：

| 字段 | 说明 | 示例 |
|------|------|------|
| **Command** | CLI 工具二进制名称（必须在 `$PATH` 上） | `codex` |
| **Args Template** | 流水线阶段命令模板。占位符：`{model}`、`{output_file}`、`{schema_path}`、`{prompt}` | `exec --full-auto --model {model} -o {output_file} {prompt}` |
| **One-Shot Args Template** | `/dev-buddy-once` 模板。占位符：`{model}`、`{prompt}` | `exec --full-auto --model {model} "{prompt}"` |
| **Models** | 逗号分隔的模型 ID | `o3, o4-mini` |
| **Timeout** | 超时时间（分钟，默认 20） | `30` |

4. 点击 **Test Command** — 验证命令是否在 `$PATH` 上
5. 点击 **Add Preset**

### 编辑和删除预设

点击 **Edit** 打开预填的表单。预设名称和类型锁定，其他字段可修改。点击 **Remove** 删除预设。

---

## 标签页 2：流水线配置

配置存储在 `~/.vcp/dev-buddy.json` 中的流水线阶段。

### 子标签页

- **Feature Pipeline** — 用于 `/dev-buddy-feature-implement`
- **Bug-Fix Pipeline** — 用于 `/dev-buddy-bug-fix`

### 阶段卡片

每个阶段显示为卡片：

```
[拖动手柄]  [阶段类型标签]  [提供商下拉]  [并行复选框]  [模型下拉]  [x 删除]
```

### 添加和重排阶段

底部的下拉菜单选择阶段类型，点击 **+ Add Stage**。拖动手柄重排阶段。

### 配置并行阶段

在相邻审查阶段上勾选 **Parallel** 复选框使其同时运行。

### 配置分阶段审查

在 **implementation** 阶段卡片上，展开 **Phased Reviews** 部分，点击 **+ Add Reviewer** 添加审查者。

### 流水线设置

| 设置 | 默认值 | 控制内容 |
|------|-------|---------|
| **Max Review Iterations** | 10 | 所有阶段的总重新审查次数 |
| **Max Phased Review Iterations per Step** | 3 | 分阶段实现中每步的修复/重审次数 |
| **Review Interval** | 1 | 多少实现步骤后触发一次分阶段审查 |
| **Team Name Pattern** | `pipeline-{BASENAME}-{HASH}` | 任务跟踪的团队命名模式 |

### 保存

点击 **Save Config** 保存。门户在保存前验证配置。

---

## 标签页 3：Chatroom

配置存储在 `~/.vcp/dev-buddy-chatroom.json` 中的 chatroom 参与者。

### 添加参与者

1. 点击 **+ Add Participant**
2. 选择预设和模型
3. 最多 10 个参与者

Claude 始终是内置参与者，无需添加。这里配置的是与 Claude 一起辩论的外部参与者。

**注意：** CLI 预设作为 chatroom 参与者时，必须配置了 `one_shot_args_template`。

### 设置最大轮数

调整 **Max Rounds**（1-10）。控制达成共识前的最大辩论轮数。

---

## 常见操作

| 目标 | 步骤 |
|------|------|
| 添加 OpenRouter 审查者 | AI 预设标签 → 添加 API 预设 → 流水线配置标签 → 添加 code-review 阶段 → 选择 OpenRouter 预设 |
| Codex 作为最终门控 | AI 预设标签 → 添加 CLI 预设 → 流水线配置标签 → 添加 code-review 阶段到底部 |
| 更快的流水线 | 流水线配置标签 → 删除多余审查阶段 |
| 分阶段实现审查 | 流水线配置标签 → 找到 implementation 卡片 → 展开 Phased Reviews → 添加审查者 |

---

## 另请参阅

- [[Dev Buddy 配置|Dev-Buddy-Configuration.zh]] — 完整配置模式参考
- [[AI Provider Presets|Dev-Buddy-AI-Provider-Presets.zh]] — 预设类型详情
- [[配置方案|Configuration-Recipes.zh]] — 常见场景的配置示例
