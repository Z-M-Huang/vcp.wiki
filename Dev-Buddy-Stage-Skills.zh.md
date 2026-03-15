# Stage Skills 指南

Dev Buddy 使用模块化的 **Stage Skills** 而非整体式流水线。每个阶段独立运行，从磁盘读取输入工件并写入输出工件。

## 可用 Stage Skills

| Skill | 命令 | 输入 | 输出 |
|-------|------|------|------|
| **需求** | `/dev-buddy-requirements` | 用户请求 | `user-story/manifest.json` |
| **根因分析** | `/dev-buddy-rca` | Bug 描述 | `rca-diagnosis.json` |
| **规划** | `/dev-buddy-plan` | `user-story/` | `plan/manifest.json` + `test-plan.json` |
| **评审** | `/dev-buddy-review --plan` | `user-story/` + `plan/` | `plan-review-*.json` |
| **实现** | `/dev-buddy-implement` | `user-story/` + `plan/` | `impl-result.json` |
| **代码评审** | `/dev-buddy-review --code` | 全部工件 | `code-review-*.json` |

## 典型工作流

### 功能开发

```
/dev-buddy-requirements 添加用户认证功能
/dev-buddy-plan
/dev-buddy-review --plan
/dev-buddy-implement        # TDD 循环
/dev-buddy-review --code
```

### Bug 修复

```
/dev-buddy-rca 登录时邮箱含加号导致500错误
/dev-buddy-requirements
/dev-buddy-plan
/dev-buddy-implement
```

## 核心架构

```
系统提示词 + AI 预设 + 模型 = 执行器 (Executor)
执行器被分配到阶段 (Stage)
Stage Skill 运行执行器并执行防漂移机制
```

## 合成器模式

当一个阶段有多个执行器时，**最后一个执行器**充当**合成器**：

1. 并行执行器同时调度
2. 串行执行器逐个调度
3. 最后一个执行器（合成器）最后运行——它执行自己的分析，并读取所有先前的输出

**验证规则：**
- 当 `executors.length > 1` 时，最后一个执行器必须为**非并行**
- 实现阶段限制为**最多 1 个执行器**
- 活跃流水线中的阶段必须至少有 1 个执行器

**各阶段类型的行为：**

| 阶段 | 合成器角色 |
|------|-----------|
| 需求 | 完整合成：自身分析 + 合并先前分析到 `user-story/` |
| 规划 | 完整合成：自身计划 + 合并先前变体计划到 `plan/` |
| 计划评审 | 自身评审 + 去重。**确定性聚合保留**（任何 `must_fix` = `needs_changes`） |
| 代码评审 | 与计划评审相同 |
| 根因分析 | 自身分析 + 整合。**用户仲裁保留**（存在分歧时） |

合成器在 Web 门户的 Stages 标签页中以 "Synthesizer" 徽章高亮显示。

## 防漂移机制

1. **原始请求注入** — 每个执行器提示词都包含原始请求
2. **TDD 循环** — 每步实现后运行测试
3. **步骤到验收标准映射** — 每个计划步骤引用验收标准
4. **证据绑定评审** — 阻塞性发现需要合同引用 + 证据
5. **需求溯源** — 每个验收标准追踪其来源
