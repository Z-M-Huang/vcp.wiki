# 日常 VCP 工作流

VCP 技能在日常开发中的使用指南 — 何时使用每个技能、使用顺序，以及它们如何配合。

## 简要版

```
会话开始     →  （自动）上下文注入
编码过程     →  （自动）安全门阻止危险模式
编码过程     →  （自动）测试质量警告（mock 滥用检测）
长会话       →  /vcp-context 刷新规则
提交前       →  /vcp-pre-commit-review 获取 PASS/BLOCK 裁定
定期审查     →  /vcp-audit src/ 全面扫描
测试质量     →  /vcp-review-tests + /vcp-coverage-gaps
修复 Bug     →  /vcp-root-cause-check 验证修复
新增依赖     →  /vcp-dependency-check
```

---

## 会话开始：自动上下文注入

启动新会话时，`SessionStart` 钩子（`security-context.ts`）自动注入 VCP 规则摘要。让 AI **在编写代码时**就意识到安全、架构和质量规则。注意：如果 VCP 已安装但尚未初始化（无 `.vcp/config.json`），钩子输出初始化提醒而非完整规则。

**如果不生效**（已知上游 bug）：
```
/vcp-context
```

---

## 编码过程：安全门

安全门在**每次** Write、Edit、Bash 调用时自动运行，检查 9 个 CWE 类别的 21 种危险模式：

| CWE | 捕获内容 |
|-----|---------|
| CWE-798 | 硬编码密钥 |
| CWE-89 | SQL 注入 |
| CWE-95 | 代码注入（eval） |
| CWE-79 | XSS（innerHTML） |
| CWE-643 | XPath 注入 |
| CWE-1321 | 原型污染 |
| CWE-1336 | 服务端模板注入 |
| CWE-502 | 不安全反序列化 |
| CWE-116 | 混淆 Shell 执行 |

安全门阻止工具调用。修复代码模式后重试。如果模式确实不适用于您的项目，可以通过 `/vcp-config ignore CWE-798` 抑制特定 CWE（全局和项目忽略列表合并）。文档文件（`.md`、`.mdx`、`.txt`、`.rst`）自动跳过。

---

## 长会话：刷新上下文

会话压缩后 VCP 规则可能丢失。运行 `/vcp-context` 重新注入完整规则集。

---

## 每次提交前：预提交审查

```
/vcp-pre-commit-review
```

扫描所有暂存和已修改文件，产生明确裁定：

- **PASS** — 无高于阈值的发现。可以安全提交。
- **BLOCK** — 有问题。列出每个问题及文件、行号、规则和严重性。

**工作流：** `/vcp-pre-commit-review` → 修复阻塞问题 → 再次运行 → 通过后提交。

---

## 定期：全面审计

```
/vcp-audit src/
```

比预提交审查更深入：扫描整个目录、团队模式并行、验证每个发现以消除误报。

### 快速发布检查

```
/vcp-audit quick
```

仅检查严重和高优先级规则，产生 READY/NOT READY 裁定。

### 合规审计

```
/vcp-audit compliance gdpr
```

---

## 测试质量

### 审查现有测试

```
/vcp-review-tests tests/
```

检查 8 种反模式：同义反复测试、过度 mock、仅 mock 断言、缺少边界情况等。每个文件评级：**GOOD**、**NEEDS WORK** 或 **REWRITE**。

### 查找覆盖缺口

```
/vcp-coverage-gaps src/
```

映射源文件到测试文件，找到未测试的公共函数和缺少边界情况覆盖的已测试函数。

### 生成测试计划

```
/vcp-test-plan src/services/payment.ts
```

产出 mock 指导、单元测试用例、集成测试建议和边界情况清单。

---

## 修复 Bug：根因检查

```
/vcp-root-cause-check
```

分析提议的修复：追踪数据流 → 应用 5 问决策框架 → 产出 **ROOT-CAUSE FIX** 或 **SYMPTOM-PATCH** 裁定。

---

## 新增依赖：验证

```
/vcp-dependency-check
```

验证 lockfile 已提交、无危险版本范围、每个依赖在官方注册表存在、无仿冒候选。

---

## 配置管理

```
/vcp-config show                          # 查看当前配置
/vcp-config enable database scope         # 启用作用域
/vcp-config set severity to high          # 设置严重性
/vcp-config ignore core-architecture/rule-5  # 忽略规则
```

---

## VCP + Dev Buddy 结合

### 功能开发
```
/dev-buddy-feature-implement <描述>       # 构建功能
/vcp-pre-commit-review                    # 提交前验证
```

### Bug 修复
```
/dev-buddy-bug-fix <描述>                 # 诊断和修复
/vcp-root-cause-check                     # 双重检查根因
/vcp-pre-commit-review                    # 提交前验证
```

### 架构决策
```
/dev-buddy-chatroom <问题>                # 多 AI 视角
/vcp-audit src/                           # 审计当前状态
```

---

## 技能决策指南

| 我想要... | 使用 |
|----------|------|
| 提交前扫描已修改文件 | `/vcp-pre-commit-review` |
| 全面代码库审计 | `/vcp-audit src/` |
| 快速发布就绪检查 | `/vcp-audit quick` |
| 合规特定审计 | `/vcp-audit compliance gdpr` |
| 检查依赖问题 | `/vcp-dependency-check` |
| 验证修复针对根因 | `/vcp-root-cause-check` |
| 审查测试质量 | `/vcp-review-tests` |
| 查找未测试代码 | `/vcp-coverage-gaps` |
| 生成测试用例 | `/vcp-test-plan src/file.ts` |
| 刷新上下文中的 VCP 规则 | `/vcp-context` |
| 查看/修改 VCP 配置 | `/vcp-config` |
| 多 AI 流水线构建功能 | `/dev-buddy-feature-implement` |
| 多 AI 诊断修复 Bug | `/dev-buddy-bug-fix` |
| 多 AI 辩论 | `/dev-buddy-chatroom` |
| 用特定提供商运行单任务 | `/dev-buddy-once` |
| 可视化配置 Dev Buddy | `/dev-buddy-config` |
| CLI 管理预设 | `/dev-buddy-manage-presets` |

---

## 另请参阅

- [[Skill 参考|Skills-Reference.zh]] — 所有 VCP 技能详细文档
- [[首次配置指南|First-Time-Setup-Guide.zh]] — 初始配置指南
- [[配置方案|Configuration-Recipes.zh]] — 不同场景的配置示例
