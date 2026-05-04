# 系统提示词参考

Dev Buddy 将**阶段定义**（每个 pipeline 阶段发生什么）与**角色提示词**（驱动执行器的可重用代理角色定义）分离。v0.6.0 有 8 个 stage definition 文件：6 个 Ralph pipeline 阶段、`plan-lint`、可选 `unit-review`；并有 7 个内置 role prompt。角色提示词定义 AI agent 的角色、能力和输出格式——它们与 preset 和模型一起分配给执行器。

## 内置角色提示词

位于 `plugins/dev-buddy/system-prompts/built-in/`，只读——用户不可编辑。

| 名称 | 描述 | 使用阶段 |
|------|------|---------|
| `discoverer` | 代码库和应用探索者——代码考古 + 运行时分析 | discovery |
| `ralph-requirements-analyst` | 需求和 UAT 分析师——AC 设计 + 可执行测试场景编写 | ralph-requirements |
| `decomposer` | 任务分解专家——将功能分解为小的可独立测试单元 | decomposition |
| `unit-builder` | 专注的单元实现者——读取计划文件，精确实现其指定内容 | ralph-build |
| `unit-reviewer` | 逐单元 AC 验证器——追踪 AC、验证合约、检测同义反复测试 | unit-review（可选） |
| `ralph-code-reviewer` | 语义漂移检测器——AC 追踪 + 意图验证 + 集成分析 | ralph-code-review |
| `uat-evaluator` | 悲观主义 UAT 执行者——运行真实测试，报告详细通过/失败结果 | ralph-uat |

## 阶段定义

位于 `plugins/dev-buddy/stages/`。每个阶段定义有 YAML 前置元数据，指定阶段类型、描述和允许的工具。

| 阶段类型 | 文件 | 工具 | 禁止的工具 |
|---------|------|------|-----------|
| `discovery` | `discovery.md` | Read, Glob, Grep | — |
| `ralph-requirements` | `ralph-requirements.md` | Read, Glob, Grep | — |
| `decomposition` | `decomposition.md` | Read, Glob, Grep | — |
| `plan-lint` | `plan-lint.md` | Read, Bash, Glob, Grep | Write/Edit |
| `ralph-build` | `ralph-build.md` | Read, Write, Edit, Bash, Glob, Grep | — |
| `ralph-code-review` | `ralph-code-review.md` | Read, Glob, Grep | Edit |
| `ralph-uat` | `ralph-uat.md` | Read, Bash, Glob, Grep | Edit, Write |
| `unit-review`（可选） | `unit-review.md` | Read, Glob, Grep | Edit, Write, Bash |

`tools` 和 `disallowedTools` 前置元数据字段由 `api-task-runner.ts` 用于为 API 执行器结构性执行 `--allowed-tools`。

## 自定义角色提示词

用户在 `~/.vcp/system-prompts/` 中创建自定义角色提示词。

### 前置元数据格式

```markdown
---
name: my-custom-reviewer
description: 专注于性能优化的自定义评审器
model: inherit
---

你是一位性能评审专家...
```

**字段：**
- `name`（必需）— 唯一标识符，小写加连字符
- `description`（必需）— 何时使用此提示词
- `model` — 设为 `inherit`（使用执行器的模型设置）

### 名称冲突

自定义提示词名称不能与内置名称相同。系统会拒绝冲突。

### 发现

```bash
bun system-prompts.ts list    # 列出所有提示词（内置 + 自定义）
bun system-prompts.ts discover # 完整详情
```

## 角色提示词如何连接到执行器

```
角色提示词 (decomposer.md) + Preset (anthropic-subscription) + 模型 (opus) = 执行器
```

执行器在 `~/.vcp/dev-buddy.json` 的阶段中内联定义：

```json
{
  "stages": {
    "decomposition": {
      "executors": [{
        "system_prompt": "decomposer",
        "preset": "anthropic-subscription",
        "model": "opus"
      }]
    }
  }
}
```

在分发时，阶段定义（来自 `stages/*.md`）与角色提示词组合形成完整的系统提示词。

## 关键设计原则

1. **阶段定义定义发生什么** — Ralph pipeline 阶段，加上 plan-lint 和可选 unit-review
2. **角色提示词定义 agent 的身份** — 角色、流程、输出格式
3. **执行器组合角色提示词 + preset + 模型** — 定义谁来做
4. **阶段将执行器分配给阶段定义** — 定义何时运行
5. **Skills 定义如何做** — 编排、循环逻辑、执行

角色提示词通过 `general-purpose` 子 agent 分发，提示词内容嵌入其中——它们**不**注册为 Claude Code agent。这防止了在执行器系统之外被自动调用。
