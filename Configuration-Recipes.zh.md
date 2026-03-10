# 配置方案

针对常见场景的开箱即用配置，每个方案包含 VCP 和 Dev Buddy 配置文件及选择原因说明。

---

## 方案 1：个人开发者 — React + Express

**场景：** 单人开发全栈 Web 应用。仅使用 Claude Code 订阅（无 API 密钥）。

### VCP 配置 (`.vcp/config.json`)

```json
{
  "version": "1.0",
  "scopes": { "web-frontend": true, "web-backend": true, "database": false },
  "compliance": [],
  "frameworks": ["react", "express"],
  "exclude": ["node_modules/**", "dist/**", "build/**", "coverage/**"],
  "severity": "medium",
  "ignore": []
}
```

**选择原因：**
- `database: false` — 除非直接编写原始 SQL。Prisma/Sequelize 的类型化查询由后端规则覆盖。
- `compliance: []` — 个人项目无合规要求。

### Dev Buddy 流水线 (`~/.vcp/dev-buddy.json`)

```json
{
  "feature_pipeline": [
    { "type": "requirements", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "planning", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "plan-review", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "implementation", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "code-review", "provider": "anthropic-subscription", "model": "opus" }
  ],
  "bugfix_pipeline": [
    { "type": "rca", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "rca", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "implementation", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "code-review", "provider": "anthropic-subscription", "model": "opus" }
  ],
  "max_iterations": 5
}
```

**原因：** 更少阶段（5 个功能、4 个修复）= 更快迭代。`max_iterations: 5` — 个人开发快速升级。

---

## 方案 2：团队合规 — GDPR + 后端重点

**场景：** 团队构建处理欧盟用户数据的 SaaS 平台。需要 GDPR 合规。

### VCP 配置

```json
{
  "version": "1.0",
  "scopes": { "web-frontend": true, "web-backend": true, "database": true },
  "compliance": ["gdpr"],
  "frameworks": ["react", "express", "postgresql", "prisma"],
  "exclude": ["node_modules/**", "dist/**", "build/**", "coverage/**", "migrations/**"],
  "severity": "medium",
  "ignore": []
}
```

### Dev Buddy 流水线

```json
{
  "feature_pipeline": [
    { "type": "requirements", "provider": "anthropic-subscription", "model": "opus", "review_gate": true },
    { "type": "planning", "provider": "anthropic-subscription", "model": "opus", "review_gate": true },
    { "type": "plan-review", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "plan-review", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "implementation", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "code-review", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "code-review", "provider": "anthropic-subscription", "model": "opus" }
  ],
  "max_iterations": 10
}
```

**原因：** `review_gate: true` 让团队成员在自动审查前确认需求和计划。两轮计划审查 + 两轮代码审查提高合规敏感代码的信心。

---

## 方案 3：预算优先 — 最小化 API 使用

**场景：** 想要多 AI 审查多样性但最小化外部 API 成本。订阅处理大部分工作，API 仅用于最终代码审查。

```json
{
  "feature_pipeline": [
    { "type": "requirements", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "planning", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "plan-review", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "plan-review", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "implementation", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "code-review", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "code-review", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "code-review", "provider": "openrouter-budget", "model": "claude-sonnet-4-5-20250514" }
  ],
  "max_iterations": 10
}
```

**原因：** 订阅处理 90% 的工作。API 仅用于最终代码审查 — 每次流水线运行一次 API 调用。

---

## 方案 4：最严格 — 多提供商 + Codex 最终门控

**场景：** 企业团队。使用 Codex CLI 作为独立最终审查者。

```json
{
  "feature_pipeline": [
    { "type": "requirements", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "planning", "provider": "anthropic-subscription", "model": "opus", "review_gate": true },
    { "type": "plan-review", "provider": "anthropic-subscription", "model": "sonnet", "parallel": true },
    { "type": "plan-review", "provider": "anthropic-subscription", "model": "opus", "parallel": true },
    { "type": "plan-review", "provider": "codex-cli", "model": "o3" },
    { "type": "implementation", "provider": "anthropic-subscription", "model": "sonnet", "phased_reviews": [
      { "provider": "anthropic-subscription", "model": "sonnet" }
    ]},
    { "type": "code-review", "provider": "anthropic-subscription", "model": "sonnet", "parallel": true },
    { "type": "code-review", "provider": "anthropic-api", "model": "claude-opus-4-20250514", "parallel": true },
    { "type": "code-review", "provider": "codex-cli", "model": "o3" }
  ],
  "max_iterations": 10,
  "max_phased_iterations": 3,
  "review_interval": 1
}
```

**原因：** 并行计划审查 + Codex 门控 — 不同 AI 家族捕获不同问题。分阶段审查确保每步验证。三轮代码审查覆盖最大化。

---

## 方案 5：仅修复 Bug 工作流

```json
{
  "bugfix_pipeline": [
    { "type": "rca", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "rca", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "rca", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "plan-review", "provider": "anthropic-subscription", "model": "opus" },
    { "type": "implementation", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "code-review", "provider": "anthropic-subscription", "model": "sonnet" },
    { "type": "code-review", "provider": "anthropic-subscription", "model": "opus" }
  ],
  "max_iterations": 5,
  "rca_review_gate": true
}
```

**原因：** 三个 RCA 阶段增加诊断信心。`rca_review_gate: true` 在修复前审批诊断。

---

## 方案 6：Chatroom 架构决策

```json
{
  "participants": [
    { "preset": "openrouter", "model": "claude-sonnet-4-5-20250514" },
    { "preset": "openai-api", "model": "gpt-4.1" },
    { "preset": "minimax", "model": "MiniMax-M2.5" }
  ],
  "max_rounds": 3
}
```

三个外部参与者 + Claude（内置）= 4 个 AI 视角。不同 AI 家族提供最大思维多样性。

---

## 混合搭配

| 目标 | 修改 |
|------|------|
| 更快的流水线 | 减少审查阶段，全用 sonnet |
| 更便宜 | 全用 subscription，不用 API 预设 |
| 更高信心 | 增加代码审查阶段，审查用 opus |
| 用户检查点 | 在 requirements/planning 上加 `review_gate: true` |
| 逐步验证 | 在 implementation 上加 `phased_reviews` |
| 快速升级 | 降低 `max_iterations` 到 3-5 |

---

## 另请参阅

- [[配置工作原理|How-Configuration-Works.zh]] — 每个设置的下游效果
- [[Dev Buddy 配置|Dev-Buddy-Configuration.zh]] — 完整配置模式
- [[Web 门户指南|Web-Portal-Guide.zh]] — 通过 Web 门户进行可视化配置
