# 快速入门

## 前置条件

- **[Claude Code](https://code.claude.com/)** —— Anthropic 推出的 Claude CLI 工具
- **[Bun](https://bun.sh/)** —— 跨平台 hook 执行所需。VCP 的 hook 是通过 `bun` 直接运行的 TypeScript 文件。

## 安装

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

## 初始化项目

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
6. **写入 `.vcp.json`** —— 将配置保存到项目根目录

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

### `.vcp.json` 示例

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

## 自动生效的功能

插件安装后，以下功能自动启用：

| 功能 | 触发时机 | 作用 |
|------|----------|------|
| **标准注入** | 会话启动时 | 将 VCP 规则摘要注入 AI 上下文，使其从一开始就编写更优质的代码 |
| **安全门禁** | 每次 Write/Edit/Bash 调用时 | 实时拦截硬编码密钥、SQL 注入、eval 注入及其他危险模式 |
| **停止提醒** | Claude 完成任务时 | 提醒你在提交前运行 VCP 检查 |

## 运行首次扫描

### 全面审计

对目录进行全部适用标准（安全、架构、质量）的扫描：

```
/vcp-audit src/
```

### 依赖检查

验证锁文件状态、版本范围和可疑包：

```
/vcp-dependency-check
```

### 提交前审查

在提交前审查所有已暂存和已修改的文件：

```
/vcp-pre-commit-review
```

这将产生 **PASS** 或 **BLOCK** 结论。

## 重新注入标准上下文

如果你正处于一个长会话中，希望刷新 AI 对 VCP 规则的感知（例如上下文压缩之后）：

```
/vcp-context
```

## 更新已有配置

如果你已有 `.vcp.json` 但缺少 `pluginRoot` 字段（共享 TypeScript 模块所需），请重新运行 `/vcp-init`。它会检测到缺失的字段并补充，不会更改其他设置。运行 `/vcp-init` 还会在全局配置（`~/.vcp/config.json`）缺失时自动创建。

## 后续步骤

- **[[Configuration.zh]]** —— 自定义作用域、合规要求、严重性阈值和忽略规则
- **[[Skills Reference.zh]]** —— 全部 10 个 skill 的详细文档
- **[[Three‐Layer Enforcement Model.zh]]** —— 了解三层机制如何协同工作
