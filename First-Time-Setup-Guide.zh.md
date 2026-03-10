# 首次配置指南

本指南逐步引导您完成 VCP 和 Dev Buddy 的完整配置流程。完成后，两个插件都将配置就绪。

## 推荐配置顺序

```
1. 安装 VCP 插件              →  /plugin install vcp@vcp
2. 运行 /vcp-init             →  配置项目标准
3. 安装 Dev Buddy 插件        →  /plugin install vcp@dev-buddy
4. 运行 /dev-buddy-config     →  配置 AI 预设和流水线
5. 运行第一个流水线           →  /dev-buddy-feature-implement <描述>
```

VCP 和 Dev Buddy 可以独立安装。VCP 不依赖 Dev Buddy，Dev Buddy 也不依赖 VCP（但安装 VCP 后，Dev Buddy 的需求分析会获得安全规则增强）。

---

## 第 1 步：添加 Marketplace

```
/plugin marketplace add Z-M-Huang/vcp
```

注册 VCP marketplace，只需执行一次。

## 第 2 步：安装 VCP 插件

```
/plugin install vcp@vcp
```

**安装后立即生效的功能：**
- `security-context.ts` 钩子（`SessionStart`）— 每次会话开始时自动注入 VCP 规则摘要
- `security-gate.ts` 钩子（`PreToolUse`）— 对每次 Write、Edit、Bash 调用检查 21 种危险代码模式
- `test-quality-warning.ts` 钩子（`PostToolUse`）— 对生成的测试代码中的 mock 滥用模式发出警告
- `stop-reminder.ts` 钩子（`Stop`）— Claude 完成任务时提醒运行 VCP 检查

这些功能无需配置即可工作。在运行 `/vcp-init` 之前，上下文钩子输出初始化提醒而非完整项目规则。

## 第 3 步：运行 /vcp-init

```
/vcp-init
```

这是一个交互式流程。以下是每一步的详细说明：

### 3a：全局配置检查

**首次在此机器上运行 `/vcp-init`：**

Skill 会询问：

> 您想使用默认的 VCP 公共标准，还是自定义仓库 URL？

**如何选择：**
- **默认（推荐）** — 使用 `https://raw.githubusercontent.com/Z-M-Huang/vcp/main/standards/manifest.json`。除非您的组织有自定义标准，否则选择此项。
- **自定义 URL** — 指向您自己的标准仓库。仅适用于有自定义安全策略的企业。

这将创建 `~/.vcp/config.json`（全局配置），在此机器上所有项目共享。

**如果您已在其他项目上运行过 `/vcp-init`：**

Skill 检测到现有的 `~/.vcp/config.json` 并直接复用，跳过全局配置步骤。

### 3b：项目扫描

Skill 扫描项目根目录的依赖清单文件：

| 发现的文件 | 检测到的框架 |
|-----------|------------|
| `package.json` | React、Vue、Express、Next.js 等 |
| `requirements.txt` / `pyproject.toml` | Django、Flask、FastAPI 等 |
| `go.mod` | Go 模块 |
| `Cargo.toml` | Rust crate |
| `pom.xml` / `build.gradle` | Java/Kotlin 框架 |
| `Gemfile` | Ruby gem |
| `Dockerfile` / `.github/workflows/` | DevOps 工具 |

### 3c：作用域选择

根据扫描结果，Skill 会推荐启用哪些作用域：

**如何判断：**

| 作用域 | 何时启用 | 效果 |
|--------|---------|------|
| `web-frontend` | 有客户端代码（React、Vue、Svelte、Angular） | 增加 4 个前端标准 |
| `web-backend` | 有服务端代码（Express、Django、FastAPI、Rails） | 增加 6 个后端标准 |
| `database` | 直接编写 SQL 或使用带原始查询的 ORM | 增加 2 个数据库标准 |
| `mobile` | 构建原生或跨平台移动应用 | 增加 2 个移动端标准 |
| `desktop` | 构建 Electron 或 Tauri 应用 | 增加 1 个桌面端标准 |
| `cli` | 项目是命令行工具 | 增加 1 个 CLI 标准 |
| `devops` | 有 Dockerfile、CI/CD、Terraform 或 Kubernetes 配置 | 增加 4 个 DevOps 标准 |
| `agentic-ai` | 构建 AI 代理或工具 | 增加 4 个代理安全标准 |

**核心标准（安全、架构、质量、错误处理、测试、依赖管理、根因分析）始终启用，不受作用域设置影响。**

### 3d：合规性和严重性

Skill 会询问合规框架和严重性阈值：

- **仅在项目确实需要时才添加合规框架。** 每个框架都会增加大量规则。
- **推荐：** 从 `medium`（默认值）开始。

### 3e：确认和写入

Skill 展示完整的配置方案并请求确认。确认后写入 `.vcp/config.json`。

### 3f：验证

运行快速测试：

```
/vcp-context
```

如果看到按作用域分组的规则，说明一切正常。

## 第 4 步：安装 Dev Buddy

```
/plugin install vcp@dev-buddy
```

Dev Buddy 在首次使用时自动创建配置文件，无需手动初始化。

## 第 5 步：运行 /dev-buddy-config

```
/dev-buddy-config
```

这将在浏览器中启动 Web 配置门户。门户有三个标签页：AI 预设、流水线配置、Chatroom。

### 5a：配置 AI 预设

默认已有一个预设：`anthropic-subscription`（您的 Claude Code 订阅，无需 API 密钥）。

如果只使用 Claude 订阅，跳到流水线配置。如果要添加外部提供商（API 或 CLI），请参阅 [[Web 门户指南|Web-Portal-Guide.zh]]。

### 5b：配置流水线阶段

切换到 **Pipeline Config** 标签页，您会看到默认流水线。可以通过拖拽重排、添加/删除阶段、更改提供商和模型。

### 5c：启用团队制需求收集（推荐）

```bash
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```

启用 5 个专家代理并行探索代码库。

## 第 6 步：运行第一个流水线

```
/dev-buddy-feature-implement 添加使用邮箱和密码的登录页面
```

参阅 [[运行第一个流水线|Running-Your-First-Pipeline.zh]] 了解每个阶段的详情。

## 第 7 步：运行第一次 VCP 审计

```
/vcp-audit src/
```

---

## 只需要一个插件？

### 仅 VCP（标准执行）

安装 VCP，运行 `/vcp-init`，使用 `/vcp-audit`、`/vcp-pre-commit-review`、`/vcp-dependency-check`、`/vcp-context`。安全门自动运行。

### 仅 Dev Buddy（流水线编排）

安装 Dev Buddy 后直接运行流水线。VCP 是可选增强，不是必需依赖。

---

## Docker 用户

使用 VCP Docker 镜像（`zhironghuang/vcp:latest`），Bun、Claude Code、Codex CLI 和 Gemini CLI 已预装。在容器内按相同步骤配置。

---

## 后续步骤

- [[配置工作原理|How-Configuration-Works.zh]] — 了解每个设置的下游效果
- [[配置方案|Configuration-Recipes.zh]] — 常见场景的配置示例
- [[Web 门户指南|Web-Portal-Guide.zh]] — Dev Buddy Web 门户详细指南
- [[运行第一个流水线|Running-Your-First-Pipeline.zh]] — 流水线执行详情
- [[日常 VCP 工作流|Daily-VCP-Workflow.zh]] — 推荐的日常使用模式
