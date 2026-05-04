# 共享模块

v0.6.0 将通用运行时代码移动到 `lib/*` 下的 Bun workspace package。旧的插件本地文件在需要兼容旧 import 时保留为 shim。

## Workspace Packages

| Package | 用途 |
|---------|------|
| `@vcp-lib/config` | 全局/项目 VCP 配置加载、验证、合并语义 |
| `@vcp-lib/context-core` | standards manifest 获取、适用性解析、上下文格式化 |
| `@vcp-lib/logging` | hooks 和 Dev Buddy 脚本的结构化诊断日志 |
| `@vcp-lib/runtime-adapter` | 宿主中立的项目根目录检测 |
| `@vcp-lib/llm-runner` | preset 类型、preset I/O、API 和 CLI runner helper |
| `@vcp-lib/prompt-assets` | Dev Buddy stage definition 和 role prompt 加载 |

## 插件 Shim

`plugins/vcp/lib/` 保留 skill 和 MCP tool 使用的 CLI entrypoint：

```text
plugins/vcp/lib/
├── generate-context.ts
├── global-config.ts
├── resolve-config.ts
└── vcp-context-core.ts
```

Dev Buddy 为旧 import 保留兼容 shim：

```text
plugins/dev-buddy/types/stage-definitions.ts -> @vcp-lib/prompt-assets
plugins/dev-buddy/types/presets.ts           -> @vcp-lib/llm-runner
```

## MCP Prompt/Tool 模式

每个插件都通过自己的 MCP server 暴露工作流文本：

| 插件 | Prompt/resource namespace | Fallback tools |
|------|---------------------------|----------------|
| VCP | `vcp://prompts/<command>` | `get_prompt`, `resolve_config`, `detect_installation` |
| Dev Buddy | `dev-buddy://prompts/<command>` | `get_prompt`, `get_run_state`, `get_stage_definition`, `list_presets` |
| MCP Doc | `mcp-doc://prompts/<command>` | `get_prompt`, `get_host_instructions` |

这让 `SKILL.md` 保持精简，并显式处理宿主差异。

## 配置解析

VCP 配置解析顺序：

1. 项目 `.vcp/config.json`
2. 全局 `~/.vcp/config.json`
3. 内置默认值

`ignore` 数组合并为并集。项目未指定 `severity` 时回退到全局默认值。运行时作用域和合规由项目配置决定。

## 日志

`@vcp-lib/logging` 只在 debug 启用时写项目本地日志。VCP hooks 使用 `.vcp/vcp.log`；Dev Buddy 脚本使用 `.vcp/dev-buddy.log`。
