# Stage Skills 指南

Dev Buddy 使用 **Ralph 循环架构**——6-stage pipeline 加上 plan-lint 与可选 unit-review，两个嵌套循环（build 内循环、UAT 外循环），从 discovery 到验收测试。状态保存在**磁盘上的计划文件**和逐单元 JSON 中。

## 可用 Skills

| Skill | 命令 | 用途 |
|-------|------|------|
| **Ralph 编排器** | `/dev-buddy-ralph <描述>` | 完整功能开发——串联 Ralph pipeline、plan-lint、build/review/UAT 循环 |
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
    INIT --> Q1

    Q1[["CC → Bash: ralph-state-machine.ts --action next<br/>⬇ JSON: 下一步动作 + 状态"]]

    Q1 -->|"invoke_skill: discover"| D
    D["DISCOVER — 多 AI 执行器<br/>🔧 CC → Bash: stage-runner.ts"]
    D --> D_VAL{"对抗性<br/>验证<br/>🔧 CC 验证<br/>合成结果"}
    D_VAL -->|失败，剩余重试| D
    D_VAL -->|通过 / 耗尽| D_UC{"用户<br/>检查点<br/>🔧 CC → AskUser"}
    D_UC -->|批准| Q1
    D_UC -->|拒绝 / 补充上下文| D

    Q1 -->|"invoke_skill: requirements"| R
    R["REQUIREMENTS + UAT — 多 AI 执行器<br/>🔧 CC → Bash: stage-runner.ts"]
    R --> R_VAL{"对抗性<br/>验证<br/>6 个反压门控"}
    R_VAL -->|失败，剩余重试| R
    R_VAL -->|通过 / 耗尽| R_UC{"用户<br/>检查点"}
    R_UC -->|批准| Q1
    R_UC -->|拒绝 / 补充上下文| R

    Q1 -->|"invoke_skill: decompose"| DC
    DC["DECOMPOSE — 多 AI 执行器<br/>🔧 CC → Bash: stage-runner.ts"]
    DC --> DC_VAL{"对抗性<br/>验证<br/>+ 章节检查"}
    DC_VAL -->|失败，剩余重试| DC
    DC_VAL -->|通过 / 耗尽| DC_UC{"用户<br/>检查点"}
    DC_UC -->|批准| Q1
    DC_UC -->|拒绝 / 补充上下文| DC

    Q1 -->|"invoke_skill: plan-lint"| PL
    PL["PLAN-LINT — 沙箱测试验证<br/>🔧 CC → Bash: plan-lint.ts"]
    PL -->|通过| Q1
    PL -->|"拒绝（功能已存在<br/>或测试无法编译）"| DC

    Q1 -->|"invoke_skill: ralph-build"| BUILD_ENTRY

    subgraph BUILD_MECHANICAL["build-loop-runner.ts — 控制循环中无编排器 LLM"]
        BUILD_ENTRY["CC → Bash: build-loop-runner.ts<br/>(单次调用，拥有整个构建循环)"]
        B_SM["import: state-machine main ⟶ 下一单元"]
        B_DISPATCH["subprocess: stage-runner.ts<br/>⟶ 已配置的执行器"]
        B_BP{"spawnSync: 反压<br/>test, typecheck, lint"}
        B_WRITE_PASS["写入 Status: done<br/>+ Attempts 到单元文件"]
        B_WRITE_FAIL["写入 Status: pending/failed<br/>+ Attempts 到单元文件"]
        B_MORE{"更多<br/>单元?"}

        BUILD_ENTRY --> B_SM
        B_SM --> B_DISPATCH
        B_DISPATCH --> B_BP
        B_BP -->|失败，剩余尝试| B_WRITE_FAIL
        B_WRITE_FAIL --> B_SM
        B_BP -->|通过| B_WRITE_PASS
        B_WRITE_PASS --> B_MORE
        B_MORE -->|是| B_SM
    end

    B_MORE -->|"全部完成 ⟶ JSON: build_loop_complete"| Q1

    Q1 -->|"invoke_skill: review"| CR
    CR["CODE REVIEW — 多 AI 流追踪<br/>🔧 CC → Bash: stage-runner.ts"]
    CR -->|approved| Q1
    CR -->|needs_changes| BUILD_ENTRY
    CR -->|rejected| STOP([升级给用户])

    Q1 -->|"invoke_skill: uat"| UAT
    UAT["UAT — Playwright + 完整反压<br/>🔧 CC → Bash: stage-runner.ts"]
    UAT -->|全部通过| DONE([完成])
    UAT -->|任意失败| BUILD_ENTRY
```

**脚本执行边界：**
- **ralph-state-machine.ts**（被动）— 被查询时计算下一步动作。CC 在每次阶段转换前通过 Bash 调用它。读取计划 + 单元文件，返回 JSON 格式的下一步动作。从不主动驱动执行。
- **stage-runner.ts**（分发）— 多执行器分发器。CC 通过 Bash 为 Ralph 阶段和 unit-review 调用它。加载配置，解析系统提示词，生成执行器（subscription/API/CLI），合成输出。
- **build-loop-runner.ts**（机械循环）— 拥有整个构建内循环。CC 通过 Bash 调用一次；它在内部循环：查询 SM（import），分发执行器（subprocess 到 stage-runner），运行反压（spawnSync），写入单元状态（fs）。完成时返回一个 JSON 数据包。
- **CC 主进程**（LLM）— 驱动外层 pipeline：查询 SM，调用脚本，验证合成结果，展示用户检查点，回放任务操作。不执行构建内循环。

### 内循环（BUILD -> CODE REVIEW）

构建内循环通过 `build-loop-runner.ts` 完全机械化——控制循环中无编排器 LLM：

1. CC 通过 Bash 调用 `build-loop-runner.ts` 一次
2. Runner 查询状态机（import）获取下一个单元
3. 调用 `ralph/build-actions.ts` 中的 `composeBuildDispatch`，预留尝试并组装提示词：静态计划 → `PRIOR MECHANICAL FAILURE`（来自磁盘 JSON 状态）→ `PRIOR REVIEW FEEDBACK` → 指令。
4. 通过 `stage-runner.ts`（subprocess）分发到已配置 executor，然后运行反压和 contract verification。
5. 调用 `recordAttemptResultAction`。机械通过且未配置 unit-review 时直接 `unit_done`；失败且仍有预算时 `retry_unit`；预算耗尽时 `unit_failed`；重复相同失败时 `escalate_stuck`。
6. 如果配置了 `unit-review`，BLR 调用 `stage-runner.ts --stage-type unit-review --unit N`，解析 PASS/NEEDS_CHANGES，并通过 `recordReviewResultAction` 写入结果。
7. BLR 输出 `attempt_start`、`review_start`、`review_verdict`、`complete` JSON 事件；最终状态为 `done|failed|stuck`。

### 评审门控（CODE REVIEW）

多执行器分发：
- 每个评审者在三个层级追踪 AC：定点检查（file:line）、流检查（逐跳数据路径验证）、意图检查（权威来源约束）
- 桩/孤立代码检测将新函数分类为已连接、桩或孤立
- 编排器综合发现并对 ADR/wiki 的绑定约束执行审后来源验证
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
    unit-1.md                  <- 逐单元实现规格（decompose 后不可变）
    unit-2.md
    ...
  .state/ralph-{slug}/
    plan.json
    units/unit-N.json
    progress/stage-progress-*.json
```

### 逐单元状态布局

`unit-N.md` 在 decompose 后不可变；动态状态存储在 `.vcp/plan/.state/ralph-{slug}/units/unit-N.json`：

```text
.state/ralph-{slug}/
├── plan.json
├── units/
│   ├── unit-1.json
│   └── unit-N.json
└── progress/
    └── stage-progress-*.json
```

所有对 `unit-N.json` 的写入都通过 `ralph/build-actions.ts` 中的 action 函数执行。机械摘录通过 `recordAttemptResultAction` 持久化，进程重启后仍能进入下一次尝试的 `--- PRIOR MECHANICAL FAILURE ---` 块。Review feedback 带 hash guard，避免旧反馈污染新单元文件。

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

## 执行栈（10 层）

| 层 | 捕获 | 机制 |
|----|------|------|
| 单元计划 + 合约 | 意图漂移、不完整接线 | 数据流追踪、接口合约、权威来源 |
| Plan-lint | 已满足测试、无法编译测试、无效单元形状 | build 前的 `plan-lint.ts` gate |
| 机械反压 | 编译、类型、lint 错误 | 编排器在每个单元后运行测试/类型检查/lint |
| 逐单元语义审查（可选） | AC 违规、合约不匹配、同义反复测试 | 反压通过后运行 `unit-review` stage |
| 编排器验证 | 子 agent 虚假自我报告、缺失章节 | 编排器独立确认必需产物 |
| 代码评审（多 AI） | 语义漂移、集成空白、孤立代码 | 流追踪（三级）、桩检测、跨单元集成 |
| UAT（Playwright） | 真实用户场景失败 | 需求阶段设计的测试，UAT 阶段运行 |
| 用户检查点 | 以上全部遗漏的 | 用户在 discovery、requirements、decompose 和耗尽时批准 |
| TaskManagement | 流程合规（不跳步） | 任务依赖链防止阶段回退 |
| 磁盘 JSON 状态 | 上下文压缩和进程重启后状态存活 | `.vcp/plan/.state/ralph-{slug}/` |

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

工具注册表将 PascalCase 名称（用于 `--allowed-tools`）映射到 agentool 键：

| Name | Key |
|------|-----|
| Read | read |
| Write | write |
| Edit | edit |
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

**进度跟踪：** 执行期间，stage runner 将进度文件写入 `.vcp/plan/.state/stage-progress-{stageType}-{pid}.json`。该文件在每个执行器状态转换时原子更新（`pending → running → done | failed`）。可从另一个终端轮询此文件以监控长时间运行的多执行器阶段：

```bash
cat .vcp/plan/.state/stage-progress-discovery-*.json | jq '{completed, failed, total, executors: [.executors[] | {index, status, duration_s}]}'
```

文件包含 `finished_at` 和 `outcome` 字段，用于区分活跃运行和已完成运行。Stderr 进度行（`[N/TOTAL] executor IDX ... done (Xs)`）仅在多执行器阶段输出（单执行器构建不产生额外输出）。

### 4. 阶段门控执行

Pipeline 完整性由 ralph 状态机（`ralph-state-machine.ts`）执行：
- **状态排序** — `computeNextAction()` 为当前状态返回正确的 skill。Review 门控状态（`discover-review`、`requirements-review`、`decompose-review`）发出 `user_checkpoint` 动作。
- **前置条件检查** — `checkPreconditions()` 在允许进入下一阶段前验证上一阶段的产物是否存在（例如，requirements 之前必须有 `## Discovery`，build 之前必须有单元文件）。
- **调用后验证** — 编排器（`dev-buddy-ralph`）验证阶段 skill 写入了正确的 `*-review` 状态，如有需要则修正。

**构建阶段特例：** 编排器逐单元调用 `build-loop-runner.ts --unit N`。BLR 通过 `stage-runner.ts` 分发，运行反压和 contract verification，可选运行 unit-review，并通过 `ralph/build-actions.ts` 记录所有状态。它流式输出 JSON 事件，最终返回 `done`、`failed` 或 `stuck`。

> **注意：** Dev Buddy 执行 hooks 已在 v0.5.0 中移除。当前模型见 [[Hooks 参考|Hooks-Reference.zh]]。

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

### 6. 外部真相锚定

Discovery 审计功能区域的权威文档（ADR、wiki、规格说明）。文档与代码之间的矛盾作为明确发现被呈现。Requirements 必须在定义 AC 之前使用来源优先级（`ADR > 规格说明 > wiki > README`）解决矛盾。单元文件携带来自外部来源的绑定约束，代码评审独立验证。
