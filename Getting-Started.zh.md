# 快速入门

## 前置条件

- **[Claude Code](https://code.claude.com/)** —— Anthropic 推出的 Claude CLI 工具
- **[Bun](https://bun.sh/)** —— 跨平台 hook 执行所需。VCP 的 hook 是通过 `bun` 直接运行的 TypeScript 文件。

**或者使用 Docker：** 跳过手动安装 —— 参见下方 [Docker 安装](#docker-安装)。

## 选择你的插件

VCP 提供两个插件。根据你的需求安装一个或两个：

| 插件 | 安装命令 | 适用于 |
|------|----------|--------|
| **VCP** | `/plugin install vcp@vcp` | 标准执行 —— 扫描、security gate、质量规则 |
| **Dev Buddy** | `/plugin install vcp@dev-buddy` | 多 AI pipeline 编排 —— 功能开发和 bug 修复 |

## 安装 VCP

### 从 Marketplace 安装

```bash
# 1. 添加 VCP marketplace
/plugin marketplace add Z-M-Huang/vcp

# 2. 安装插件
/plugin install vcp@vcp
```

### 从源码安装

克隆仓库并直接添加插件源：

```bash
git clone https://github.com/Z-M-Huang/vcp.git
# 然后在 Claude Code 配置中将 plugins/vcp 添加为插件源
```

### 初始化项目

在项目目录中运行初始化 skill：

```
/vcp-init
```

这将执行以下步骤：

1. **创建全局配置**（仅首次运行）—— 在 `~/.vcp/config.json` 中创建配置文件，包含标准 URL 和插件路径。会询问你使用默认的 VCP 公共标准还是自定义仓库 URL。
2. **扫描项目** —— 从依赖清单（`package.json`、`requirements.txt`、`pyproject.toml` 等）中检测框架、语言和工具
3. **确定作用域** —— 识别适用的 VCP 作用域：
   - `web-frontend` —— 客户端 Web 代码
   - `web-backend` —— 服务端 Web 代码
   - `database` —— 数据库交互
   - `mobile` —— 移动平台（React Native、Flutter、Swift、Kotlin）
   - `desktop` —— 桌面应用（Electron、Tauri）
   - `cli` —— 命令行工具
   - `devops` —— 容器、CI/CD、IaC、Kubernetes
4. **确认配置** —— 展示建议的配置方案，允许你调整作用域、框架、合规要求、排除模式和严重性阈值。同时显示全局配置中的标准 URL。
5. **发现插件路径** —— 定位 VCP 插件安装目录
6. **写入 `.vcp/config.json`** —— 将配置保存到项目根目录

### `~/.vcp/config.json` 示例

```json
{
  "$schema": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/schemas/vcp-global.schema.json",
  "standards_url": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/standards/manifest.json",
  "pluginRoot": "/home/user/.claude/plugins/vcp",
  "debug": false,
  "defaults": {}
}
```

### `.vcp/config.json` 示例

```json
{
  "$schema": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/schemas/vcp.schema.json",
  "version": "1.0",
  "scopes": {
    "web-frontend": true,
    "web-backend": true,
    "database": false
  },
  "compliance": [],
  "frameworks": ["react", "express", "postgresql"],
  "exclude": [
    "node_modules/**",
    "dist/**",
    "build/**"
  ],
  "severity": "medium",
  "ignore": [],
  "pluginRoot": "/home/user/.claude/plugins/vcp"
}
```

**注意：** 初始化第二个项目时，`/vcp-init` 会检测到已有的全局配置，自动复用标准 URL 和插件路径 —— 仅询问项目特定的设置。

完整 schema 文档请参阅 [[Configuration.zh]]。

### 自动生效的功能

插件安装后，以下功能自动启用：

| 功能 | 触发时机 | 作用 |
|------|----------|------|
| **标准注入** | 会话启动时 | 将 VCP 规则摘要注入 AI 上下文，使其从一开始就编写更优质的代码 |
| **安全门禁** | 每次 Write/Edit/Bash 调用时 | 实时拦截硬编码密钥、SQL 注入、eval 注入及其他危险模式 |
| **停止提醒** | Claude 完成任务时 | 提醒你在提交前运行 VCP 检查 |

### 运行首次扫描

#### 全面审计

对目录进行全部适用标准（安全、架构、质量）的扫描：

```
/vcp-audit src/
```

#### 依赖检查

验证锁文件状态、版本范围和可疑包：

```
/vcp-dependency-check
```

#### 提交前审查

在提交前审查所有已暂存和已修改的文件：

```
/vcp-pre-commit-review
```

这将产生 **PASS** 或 **BLOCK** 结论。

### 重新注入标准上下文

如果你正处于一个长会话中，希望刷新 AI 对 VCP 规则的感知（例如上下文压缩之后）：

```
/vcp-context
```

### 更新已有配置

如果你已有 `.vcp/config.json` 但缺少 `pluginRoot` 字段（共享 TypeScript 模块所需），请重新运行 `/vcp-init`。它会检测到缺失的字段并补充，不会更改其他设置。运行 `/vcp-init` 还会在全局配置（`~/.vcp/config.json`）缺失时自动创建。

## 安装 Dev Buddy

### 从 Marketplace 安装

```bash
# 1. 添加 VCP marketplace（如尚未添加）
/plugin marketplace add Z-M-Huang/vcp

# 2. 安装 Dev Buddy 插件
/plugin install vcp@dev-buddy
```

### 首次 Pipeline 运行

启动功能开发 pipeline：

```
/dev-buddy-feature-implement 添加一个带邮箱和密码的登录页面
```

或启动 bug 修复 pipeline：

```
/dev-buddy-bug-fix 用户提交联系表单时收到 500 错误
```

Dev Buddy 首次运行时自动创建配置文件（`~/.vcp/dev-buddy.json` 和 `~/.vcp/ai-presets.json`），使用合理的默认值。

> **基于团队的需求收集：** 要启用 5 个专家 agent 在需求收集阶段并行探索代码库，需设置环境变量 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`。未设置此变量时，需求收集将回退为单 agent 模式。

详细操作指南请参见 [[Dev Buddy 快速入门|Dev-Buddy-Quick-Start.zh]]。

## Docker 安装

VCP 提供开箱即用的 Docker 镜像（[`zhironghuang/vcp:latest`](https://hub.docker.com/r/zhironghuang/vcp)），预装 Claude Code、Codex CLI、Gemini CLI、Bun 及所有依赖。

### 前置条件

- [Docker](https://docs.docker.com/get-docker/) 和 Docker Compose

### 快速开始

```bash
# 克隆仓库（获取 docker-compose.yml 和 .env.example）
git clone https://github.com/Z-M-Huang/vcp.git
cd vcp/docker

# 配置环境
cp .env.example .env
# 编辑 .env —— 设置 HOST_PROJECTS_DIR 为你的代码目录，添加 API 密钥

# 启动容器
docker compose up -d

# 进入容器
docker exec -it vcp-docker bash
```

### 卷挂载

| 主机变量 | 容器路径 | 用途 |
|----------|---------|------|
| `HOST_PROJECTS_DIR` | `/app` | 你的项目代码 |
| `HOST_SSH_DIR` | `/home/devuser/.ssh` | Git SSH 密钥（只读） |
| `HOST_CLAUDE_DATA_DIR` | `/home/devuser/.claude` | Claude Code 插件、设置、记忆 |
| `HOST_TMP_DIR` | `/home/devuser/tmp` | 临时文件 |

Claude 数据目录在容器重启后保持不变。进入容器后，按照与本地安装相同的方式安装 VCP 插件：

```
/plugin marketplace add Z-M-Huang/vcp
/plugin install vcp@vcp
/vcp-init
```

完整文档请参阅 [`docker/README.md`](https://github.com/Z-M-Huang/vcp/blob/main/docker/README.md)，包括平台特定配置、tmux 使用和从源码构建。

## 后续步骤

### VCP
- **[[Configuration.zh]]** —— 自定义作用域、合规要求、严重性阈值和忽略规则
- **[[Skills Reference.zh]]** —— 全部 10 个 skill 的详细文档
- **[[Three‐Layer Enforcement Model.zh]]** —— 了解三层机制如何协同工作

### Dev Buddy
- **[[Dev Buddy 快速入门|Dev-Buddy-Quick-Start.zh]]** —— 安装和首次 pipeline
- **[[Dev Buddy 配置|Dev-Buddy-Configuration.zh]]** —— 配置 pipeline 阶段和 provider
- **[[AI Provider Presets|Dev-Buddy-AI-Provider-Presets.zh]]** —— 设置 Claude、API 和 CLI provider
