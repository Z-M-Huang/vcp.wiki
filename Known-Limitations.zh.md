# 已知限制

## Security Gate

### 正则表达式无法进行污点追踪

Security gate 使用正则表达式进行模式匹配。它只能检查单个工具调用的内容，无法跨变量追踪数据流。

**会遗漏的示例：** 在第 10 行通过变量拼接构建 SQL 查询，然后在第 50 行传给 `.query()`。正则表达式看到的是 `.query(variable)`，但无法得知该变量包含了拼接的 SQL。

**缓解措施：** 使用 `/vcp-audit` 或 `/vcp-pre-commit-review` 进行 AI 驱动的分析，它们可以追踪数据流。

### Bash 混淆：不常见的手法

Bash 混淆检查 (CWE-116) 可以捕获"解码后执行"的模式：
- Base64/xxd 解码内容通过管道传给 sh/bash
- `sh -c` 结合解码子 shell
- `$SHELL` 接收解码输入

**无法捕获的情况：**
- `python -c "..."` 中包含编码载荷
- `perl -e "..."` 中包含编码载荷
- 变量间接引用 (`${!var}`)
- `$'\x...'` 十六进制转义
- 跨多个命令的多阶段混淆

### Prisma 标签模板故意不标记

Prisma 的 `$queryRaw` 使用标签模板字面量时是参数化的，本身安全。只有使用括号调用的 `$queryRawUnsafe()` 和 `$executeRawUnsafe()` 才会被标记。这是设计决策，而非限制。

## 标准

### 从可变的 main 分支获取

默认情况下，skills 从 `https://raw.githubusercontent.com/.../main/...` 获取标准，该地址指向可变的 main 分支。强制推送或仓库被入侵可能改变所有用户接收到的内容。

**缓解措施：** 在 v1.0 版本中，标准将固定到打标签的发布版本。使用自定义规则仓库的组织（`~/.vcp/config.json` -> `standards_url`）可以指向打标签的发布版本或内部镜像以确保稳定性。

**当前风险：** 低 — 仓库由 VCP 作者维护，强制推送到 main 不是正常工作流的一部分。

## Hooks

### SessionStart hook 可能无法注入上下文

三个上游 Claude Code bug 可能导致 SessionStart hook 的输出无法注入到模型上下文中：

| Bug | 影响 (Impact) |
|-----|--------|
| [#10373](https://github.com/anthropics/claude-code/issues/10373) | 新会话中 hook 输出被静默丢弃 |
| [#11509](https://github.com/anthropics/claude-code/issues/11509) | 从本地路径安装时无法发现插件 hooks |
| [#12151](https://github.com/anthropics/claude-code/issues/12151) | 即使被发现，插件 hook 的 stdout 仍被静默丢弃 |

**缓解措施：** 手动运行 `/vcp-context` 注入规则。该 skill 可以绕过上述三个 bug，因为 skills 和 hooks 使用不同的执行路径。

## Skills

### AI 驱动的分析具有非确定性

扫描类 skills 使用 AI 分析而非静态规则。同一段代码在不同运行中可能产生略有不同的发现。这是 AI 驱动分析的固有特性 — AI 可能会根据上下文注意到不同的模式。

**缓解措施：** 使用 `/vcp-pre-commit-review` 作为门禁 — 它的 PASS/BLOCK 判定提供了明确的通过/阻止决策。如果需要更高的置信度，可以多次运行。

### Skills 依赖 Bun 进行配置解析

所有扫描类 skills 通过 Bash 调用 `resolve-config.ts`，这需要 Bun 运行时。如果未安装 Bun，Bash 命令会失败，skill 将无法解析项目配置。

### pluginRoot 是一个由仓库控制的执行路径

`.vcp/config.json` 中的 `pluginRoot` 字段会被提交到仓库。理论上，恶意 PR 可以修改它以将执行重定向到非预期的脚本。

**已采取的缓解措施：**
1. Skills 验证 `pluginRoot` 是 `~/.claude/` 下的绝对路径
2. Skills 拒绝包含 shell 元字符的路径
3. Skills 验证路径下存在标记文件 `lib/vcp-context-core.ts`
4. Shell 命令使用双引号包裹参数

## 配置

### 扫描类 skills 没有自动检测回退机制

在 Issue #34 之前，扫描类 skills 在 `.vcp/config.json` 缺失时会自动检测 scopes。现在它们要求 `.vcp/config.json` 中包含 `pluginRoot` 字段。这是"快速失败"的设计理念 — 不明确的配置应立即暴露，而非静默降级。

### pluginRoot 因机器而异

`pluginRoot` 字段包含绝对路径，不同机器上的值不同。虽然 `.vcp/config.json` 应提交到版本控制，但 `pluginRoot` 的值需要在每台机器上通过运行 `/vcp-init` 来更新。

## Dev Buddy

### 需求收集的顺序执行是基于提示的

编排器的顺序执行规则、验证门控和交互循环标记通过提示工程实现，而非结构化机制。这显著降低了 AI 并行化步骤或自动恢复失败的概率，但无法在结构上保证。

**大多数情况下可防止：**
- 综合与文件检查同时运行
- 不询问用户就自行决定"使用 4/5 专家继续"
- 在验证当前步骤完成前启动下一阶段
- 用户中断后继续执行

**无法保证：**
- AI 偶尔可能将多个步骤合并到一次响应中
- 在上下文压力下，AI 可能跳过验证门控

**缓解措施：** requirements-gatherer agent 有自己的纵深防御预检查，独立于编排器验证已批准专家列表和文件完整性。主循环的 `blockedBy` 执行（用于规划、评审、实现）仍然是结构化的。

### 机械故障上下文：可能含敏感输出

当分发或反压以非零退出时，build-loop runner 会捕获 stdout+stderr 头尾摘录（每段 ≤1000 字符），并以内存变量形式传递给下次尝试，作为 `--- PRIOR MECHANICAL FAILURE ---` 块注入分发提示。摘录**原文**传递——不做脱敏处理。若构建工具把 Bearer token、JWT、PEM 私钥、DSN URI 或环境变量值回显到 stdout/stderr，该值会被插入到下次尝试的提示中。

**缓解：** 配置构建工具使其不回显密钥。摘录不持久化到磁盘（仅在 `runSingleUnit` 的重试期间存活），因此不是长期敏感文件问题——但会发送给处理重试的执行器。

### 机械故障上下文：进程重启后丢失

机械摘录通过 `runSingleUnit` 重试循环中的内存 `previousAttempt` 变量传递。如果进程在单元中途被杀死并重启，下次调用的第一次尝试实际上是"干净"的——即使之前运行失败也没有 `--- PRIOR MECHANICAL FAILURE ---` 块。通过单元文件 `<!-- RUNNER_TAIL_START -->` 尾部持久化的审查反馈不受影响。

**缓解：** 已记录的权衡。若进程崩溃中断重试循环，重新运行 `build-loop-runner.ts --unit N`；尾部的尝试计数器仍会递增，最大尝试预算会被遵守，但重启后的第一次尝试缺少诊断摘录，直到它运行并再次失败。

### 机械故障上下文：头尾摘录可能错过流中间的失败

部分工具会在真正错误之前输出 50KB 的铺陈内容，真正的故障行可能夹在 1000 字符头与 1000 字符尾之间。分发提示会包含横幅与总结，但会丢失关键的中段。

**缓解：** 已记录的权衡。变通方案：(a) 降低测试运行器的详尽程度，使真正错误靠近任一边缘；(b) 在 runner 捕获前先通过过滤器提取 `error:` / `FAIL` 等关键行。

### Claude Code TaskOutput 兄弟级联故障

当同一消息中发起多个 `TaskOutput` 调用时，如果其中一个失败（超时、任务未找到等），Claude Code 会将失败级联传播到该消息中的所有其他 `TaskOutput` 调用，显示 "Sibling tool call errored"。这会影响 chatroom 以及任何需要轮询多个后台任务的工作流。

**缓解措施：** Chatroom skill **逐个**轮询参与者（每条消息只调用一次 `TaskOutput`）。API/CLI 任务的结果写入输出文件（`/tmp/.vcp/oneshot/<id>.json`），因此即使 `TaskOutput` 失败，仍可直接从文件读取结果。

## 平台

### Windows 路径处理

VCP 在 Windows 上通过 WSL 或原生 Bun 运行。`pluginRoot` 验证同时接受 `/` 和 `\` 路径分隔符，并检查 `/.claude/` 或 `\.claude\`。但在 Windows 环境中，混合使用路径分隔符的边界情况可能仍然存在。

### 暂不支持非 Claude 工具

VCP 目前仅面向 Claude Code。对 OpenAI Codex CLI ([#19](https://github.com/Z-M-Huang/vcp/issues/19)) 和 Google Gemini CLI ([#20](https://github.com/Z-M-Huang/vcp/issues/20)) 的支持已在计划中，但尚未实现。
