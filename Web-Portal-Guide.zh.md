# Web 门户指南

Dev Buddy Web 门户（`/dev-buddy-config`）提供了管理 AI 预设、执行器、阶段、流水线、系统提示词和设置的可视化界面。

## 启动门户

```bash
/dev-buddy-config
```

默认浅色主题，可通过标题栏按钮切换暗色模式。

## 标签页

### AI Presets
管理 AI 提供商凭证。支持 Subscription、API、CLI 三种类型。

### System Prompts
查看内置系统提示词（只读），管理自定义提示词。

### Executors
创建和管理执行器（系统提示词 + 预设 + 模型的组合）。

### Stages
为 6 种阶段类型分配执行器。支持并行/串行配置。

- **合成器徽章：** 当一个阶段有多个执行器时，最后一行显示 "Synthesizer" 徽章。其并行复选框自动禁用。
- **最大执行器数：** 实现阶段的"添加执行器"按钮被禁用（最多 1 个执行器）。

### Pipelines
创建和管理自定义命名流水线。每条流水线是阶段的有序列表。

**默认流水线：**
- **feature** — requirements → planning → plan-review → implementation → code-review
- **bug-fix** — rca → requirements → planning → plan-review → implementation → code-review

**CRUD 操作：**
- **创建** — 添加新流水线，自定义名称和阶段序列
- **重命名** — 更改流水线名称（更新所有引用）
- **删除** — 移除流水线（需确认）
- **编辑** — 在流水线内添加、移除和重新排序阶段

**流水线命名规则：** 必须匹配 `/^[a-z0-9][a-z0-9-]*$/`（小写字母数字 + 连字符，最多 50 字符）。

任何阶段类型都可以出现在任何流水线中——没有按阶段的流水线限制。

### Settings
全局设置：最大迭代次数、TDD 最大迭代次数。

### Chatroom
配置多 AI 竞争辩论的参与者。

- **系统提示词（角色）：** 每个参与者可以选择性地设置系统提示词，赋予其特定的 AI 角色（如 "code-reviewer"、"planner"）。从下拉菜单中选择，或保留 "No Persona" 以使用通用行为。

## 安全性

- 仅限本地访问（CORS 限制）
- API 密钥默认遮蔽
- 60 分钟无活动自动关闭
