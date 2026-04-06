# Stage Skills 指南

Dev Buddy 使用 **Ralph 循环架构**——6 个阶段，两个嵌套循环（build 内循环、UAT 外循环），从 discovery 到验收测试。状态保存在**磁盘上的计划文件**中：一个主计划加逐单元计划。

## 可用 Skills

| Skill | 命令 | 用途 |
|-------|------|------|
| **Ralph 编排器** | `/dev-buddy-ralph <描述>` | 完整功能开发——串联全部 6 个阶段，包含循环逻辑 |
| **Discover** | `/dev-buddy-discover` | 在修改前探索代码库和运行中的应用 |
| **Requirements** | `/dev-buddy-requirements` | 定义验收标准 + 设计 UAT 场景 |
| **Decompose** | `/dev-buddy-decompose` | 将功能分解为小的、可独立测试的单元 |
| **Build** | `/dev-buddy-build` | 全新上下文逐单元实现，带机械反压 |
| **Code Review** | `/dev-buddy-code-review` | 多 AI 语义漂移检测，带 AC 追踪 |
| **UAT** | `/dev-buddy-uat` | 对运行中的应用执行 UAT 测试和机械反压 |
| **Once** | `/dev-buddy-once` | 使用任意 AI provider 运行单个任务 |
| **Chatroom** | `/dev-buddy-chatroom` | 多 AI 竞争辩论 |
| **Config** | `/dev-buddy-config` | Web 配置门户 |

## Ralph 循环架构

```mermaid
---
config:
  flowchart:
    curve: linear
---
flowchart TD
    START(["/dev-buddy-ralph"]) --> INIT["创建计划文件 + 阶段任务"]
    INIT --> D

    D["DISCOVER — 多 AI 执行器"]
    D --> D_VAL{"对抗性<br/>验证"}
    D_VAL -->|失败，剩余重试| D
    D_VAL -->|通过 / 耗尽| D_UC{"用户<br/>检查点"}
    D_UC -->|批准| R
    D_UC -->|拒绝 / 补充上下文| D

    R["REQUIREMENTS + UAT — 多 AI 执行器"]
    R --> R_VAL{"对抗性<br/>验证<br/>6 个反压门控"}
    R_VAL -->|失败，剩余重试| R
    R_VAL -->|通过 / 耗尽| R_UC{"用户<br/>检查点"}
    R_UC -->|批准| DC
    R_UC -->|拒绝 / 补充上下文| R

    DC["DECOMPOSE — 多 AI 执行器"]
    DC --> DC_VAL{"对抗性<br/>验证"}
    DC_VAL -->|失败，剩余重试| DC
    DC_VAL -->|通过 / 耗尽| DC_UC{"用户<br/>检查点"}
    DC_UC -->|批准| BUILD
    DC_UC -->|拒绝 / 补充上下文| DC

    BUILD["BUILD — 逐单元全新上下文 + 实现"]
    BUILD --> BP{"反压<br/>test, typecheck, lint"}
    BP -->|失败，剩余尝试| BUILD
    BP -->|通过| MORE{"更多<br/>单元?"}
    MORE -->|是| BUILD
    MORE -->|全部完成| CR

    CR["CODE REVIEW — 多 AI AC 追踪"]
    CR -->|approved| UAT
    CR -->|needs_changes| BUILD
    CR -->|rejected| STOP([升级给用户])

    UAT["UAT — Playwright + 完整反压"]
    UAT -->|全部通过| DONE([完成])
    UAT -->|任意失败| BUILD
```

### 内循环（BUILD -> CODE REVIEW）

逐单元工作：
1. 从磁盘读取单元计划文件（全新上下文）
2. 分发单一实现执行器
3. 编排器独立运行反压（测试、类型检查、lint）
4. 通过：标记完成，下一个单元
5. 失败：追加失败详情，全新上下文重试（上限 `max_build_attempts`）

### 评审门控（CODE REVIEW）

多执行器分发：
- 每个评审者独立追踪 AC 到代码（file:line 证据）
- 编排器综合发现
- 裁定：**approved** -> UAT，**needs_changes** -> 回到 BUILD，**rejected** -> 用户

### 外循环（UAT）

1. 运行需求阶段设计的 Playwright UAT 测试
2. 运行所有机械反压
3. 全部通过：完成
4. 任意失败：定位受影响单元，回到 BUILD -> CODE REVIEW -> UAT（上限 `max_outer_iterations`）

## 计划文件布局

状态保存在项目本地 `.vcp/plan/` 目录中：

```
{PROJECT}/.vcp/plan/
  ralph-{slug}.md              <- 主计划（状态、discovery、requirements、单元表、UAT 结果）
  ralph/{slug}/
    unit-1.md                  <- 逐单元实现规格、尝试次数、反压
    unit-2.md
    ...
```

### 主计划结构

```markdown
# Ralph: {功能标题}

**Status:** discover
**Created:** {日期}

---

## Discovery
（discovery 阶段的发现）

## Requirements
（验收标准、UAT 场景、风险注册表）

## Units of Work
| Unit | Title | Status | Attempts |
|------|-------|--------|----------|
| 1 | ... | pending | 0 |
| 2 | ... | pending | 0 |

## Code Review
(pending)

## UAT Results
（每个场景的通过/失败）
```

### 状态转换

主计划的 **Status:** 字段跟踪当前阶段：

| 状态 | 当前阶段 | 允许的 Skill | 允许的 `--stage-type` |
|------|---------|-------------|---------------------|
| `discover` | Discovery | `dev-buddy-discover` | `discovery` |
| `requirements` | Requirements + UAT | `dev-buddy-requirements` | `ralph-requirements` |
| `decompose` | Decomposition | `dev-buddy-decompose` | `decomposition` |
| `build` | Build | `dev-buddy-build` | `ralph-build` |
| `review` | Code Review | `dev-buddy-code-review` | `ralph-code-review` |
| `uat` | UAT | `dev-buddy-uat` | `ralph-uat` |
| `done` | 完成 | （无——阶段 skills 被阻止） | （无） |

无论状态如何始终允许的 Skills：`dev-buddy-ralph`、`dev-buddy-chatroom`、`dev-buddy-once`、`dev-buddy-config`。

## 用户检查点

Ralph 循环在三个点暂停等待用户批准：

- **Discovery 之后** — 发现结果直接打印到会话中。用户批准、拒绝或补充上下文。
- **Requirements 之后** — 所有 AC 和 UAT 场景直接打印到会话中。用户批准、拒绝或补充上下文。如被拒绝，阶段带反馈重新运行并重新呈现完整修订集。
- **Decompose 之后** — 用户审查单元分解，批准后才开始实现。

每个用户检查点提供三个选项：**批准**、**拒绝**、**补充上下文**。

编排器还会在以下情况升级给用户：
- `max_build_attempts` 或 `max_outer_iterations` 耗尽
- Code review 裁定为 **rejected**

## 执行栈

| 层 | 捕获 | 机制 |
|----|------|------|
| 单元计划提示词 | 意图漂移 | 实现者从磁盘读取，严格遵循 |
| 机械反压 | 编译、类型、lint 错误 | 编排器在每个单元后运行测试/类型检查/lint |
| 编排器验证 | 子 agent 虚假自我报告 | 编排器独立确认反压结果 |
| 代码评审（多 AI） | 语义漂移、集成空白 | 多个评审者追踪 AC 到 file:line 证据 |
| UAT（Playwright） | 真实用户场景失败 | 需求阶段设计的测试，UAT 阶段运行 |
| 用户检查点 | 以上全部遗漏的 | 用户在 decompose 后、耗尽时批准 |
| TaskManagement | 流程合规（不跳步） | 任务依赖链防止阶段回退 |
| 磁盘上的计划文件 | 上下文压缩后状态存活 | 主计划 + 单元计划跨上下文窗口持久化 |

### `--allowed-tools` 结构性执行

通过 `api-task-runner.ts` 分发的 API 执行器接收基于阶段定义 `tools` frontmatter 的 `--allowed-tools`。这在结构上限制了 API 执行器可以调用的工具。

| 阶段 | 允许的工具 |
|------|-----------|
| `discovery` | Read, Glob, Grep |
| `ralph-requirements` | Read, Glob, Grep |
| `decomposition` | Read, Glob, Grep |
| `ralph-build` | Read, Write, Edit, Bash, Glob, Grep |
| `ralph-code-review` | Read, Glob, Grep |
| `ralph-uat` | Read, Bash, Glob, Grep |

工具注册表在 Anthropic 和 OpenAI 工具名称约定之间映射：

| Anthropic | OpenAI |
|-----------|--------|
| Read | read_file |
| Write | write_file |
| Edit | edit_file |
| Bash | bash |
| Glob | glob |
| Grep | grep |

**限制：** 订阅执行器（Agent 工具）和 CLI 执行器无法在结构上限制——仅依赖提示词级别的执行。

## Stage Skills 工作原理

### 1. 加载配置

每个 skill 读取 `~/.vcp/dev-buddy.json`（v5 格式）确定其阶段使用哪些执行器。

### 2. 解析执行器

每个执行器是角色提示 + AI preset + 模型的组合。阶段定义在分发时与角色提示组合。

### 3. 分发

- **订阅：** `Task(subagent_type: "general-purpose", model, prompt)` 组合阶段定义 + 角色提示
- **API：** `api-task-runner.ts` 子进程，带 `--stage-type`、`--system-prompt <角色名>`、`--allowed-tools`
- **CLI：** `one-shot-runner.ts` 子进程，使用 CLI 工具命令

### 4. 阶段门控执行

三个 hooks 保障 pipeline 完整性：
- **`ralph-stage-gate.ts`**（PreToolUse on Skill|Bash）——通过检查主计划的 **Status:** 字段来阻止乱序的阶段调用。还会运行前置条件检查（例如，decompose 要求 AC 和 UAT 已存在）。
- **`dispatch-gate.ts`**（PreToolUse on Edit|Write）——除非存在执行器分发证明，否则阻止修改检查点阶段的计划文件。
- **`uat-completion-gate.ts`**（PreToolUse on Edit|Write）——除非所有 UAT 场景均显示 PASS，否则阻止 `uat→done` 状态转换。

详见 [[Hooks 参考|Hooks-Reference.zh]]。

### 5. 追加到计划文件

执行器完成后，**skill**（非执行器）读取执行器输出并更新主计划或单元计划文件。执行器输出写入临时文件，不直接写入计划文件。

## 关键设计原则

### 1. 每次尝试全新上下文

每次 build 尝试从磁盘在全新上下文中读取单元计划。这防止累积上下文导致实现漂移。失败尝试将失败详情追加到单元计划，使下一次尝试从中学习。

### 2. 基于单元的分解

功能被分解为约 50 行代码的单元，每个可独立测试，带特定反压命令。单元形成依赖 DAG——不允许循环。第一个单元编写 UAT 测试脚手架（TDD 风格）。

### 3. 机械反压

编排器通过运行 test/typecheck/lint 命令独立验证 build 结果。这捕获子 agent 虚假自我报告（"测试通过"但实际没通过）。

### 4. 多 AI 多样性

多个执行器可分配给评审和分析阶段。不同 AI 模型捕获不同问题——编排器综合所有评审者的发现。

### 5. TaskManagement 进度跟踪

- 编排器为每个阶段创建一个任务，带 `blockedBy` 链
- Build 为每个单元创建一个任务
- `TaskList()` 支持上下文压缩后恢复
