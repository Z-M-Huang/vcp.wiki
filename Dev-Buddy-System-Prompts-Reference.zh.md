# 系统提示词参考

系统提示词是驱动 Dev Buddy 执行器的可重用代理定义。

## 内置系统提示词

位于 `plugins/dev-buddy/system-prompts/built-in/`，只读。

| 名称 | 描述 | 工具 | 阶段 |
|------|------|------|------|
| `requirements-gatherer` | 业务分析师 + 产品经理混合角色 | Read, Write, Glob, Grep, AskUserQuestion, WebSearch | requirements |
| `planner` | 高级架构师，含 TDD 测试生成 | Read, Write, Edit, Glob, Grep, LSP | planning |
| `plan-reviewer` | 架构 + 安全 + QA 验证 | Read, Write, Glob, Grep, LSP | plan-review |
| `code-reviewer` | 安全 + 性能 + 质量评审 | Read, Write, Glob, Grep, Bash, LSP | code-review |
| `implementer` | 全栈开发，TDD 纪律 | Read, Write, Edit, Glob, Grep, Bash, LSP | implementation |
| `root-cause-analyst` | 自主 Bug 诊断（不修复） | Read, Write, Glob, Grep, Bash, LSP | rca |

## 自定义系统提示词

存储在 `~/.vcp/system-prompts/`。使用 `/dev-buddy-create-prompt` 创建。

### 前置元数据格式

```markdown
---
name: my-custom-reviewer
description: 专注于性能优化的自定义评审器
tools: Read, Glob, Grep, LSP
model: inherit
---

你是一位性能评审专家...
```

自定义提示词名称不能与内置名称重复。

## 连接关系

```
系统提示词 + 预设 + 模型 = 执行器
执行器 → 分配到阶段 → 由 Stage Skill 调度
```
