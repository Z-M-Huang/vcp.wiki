# Hooks 参考

两个插件注册了 hooks：**VCP**（4 个 hooks）和 **Dev Buddy**（3 个 hooks）。所有 hooks 都是由 Bun 执行的 TypeScript 文件。

## security-context.ts

**第 1 层：会话启动时的主动上下文注入。**

| 属性 (Property) | 值 (Value) |
|----------|-------|
| 事件 (Event) | `SessionStart` |
| 触发条件 (Trigger) | 每次会话启动（新建、恢复、清除、压缩） |
| 超时 (Timeout) | 15 秒 |
| 退出码 (Exit code) | 始终为 0（从不拦截） |
| 命令 (Command) | `bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-context.ts` |

### 行为

1. 读取 `CLAUDE_PROJECT_DIR` 环境变量（回退到 `cwd()`）
2. 调用 `vcp-context-core.ts` 中的 `generateContext(projectRoot)`，加载全局配置（`~/.vcp/config.json`）以解析标准 URL 并应用全局默认值
3. 将格式化的 VCP 规则摘要输出到 stdout
4. 遇到任何错误（网络故障、配置缺失）时输出回退消息

### 回退消息

如果无法获取清单文件或发生任何错误：

```
VCP active but not fully initialized. Run /vcp-init to configure, then /vcp-audit before committing.
```

如果不存在全局配置：

```
VCP active but not initialized. Run /vcp-init to configure.
```

### 已知问题

上游 Claude Code 的 bug 可能导致 hook 的输出未被注入到模型上下文中。参见 [#10373](https://github.com/anthropics/claude-code/issues/10373)、[#11509](https://github.com/anthropics/claude-code/issues/11509)、[#12151](https://github.com/anthropics/claude-code/issues/12151)。可使用 `/vcp-context` 作为手动备选方案。

---

## security-gate.ts

**第 3 层：实时拦截危险代码模式。**

| 属性 (Property) | 值 (Value) |
|----------|-------|
| 事件 (Event) | `PreToolUse` |
| 触发条件 (Trigger) | `Write\|Edit` 和 `Bash`（两个独立的匹配器） |
| 超时 (Timeout) | 10 秒 |
| 退出码 (Exit code) | 0 = 放行，2 = 拦截 |
| 命令 (Command) | `bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-gate.ts` |

### 输入

从 stdin 读取如下结构的 JSON：

```json
{
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/file.ts",
    "content": "..."
  }
}
```

对于 `Edit`：检查 `old_string` 和 `new_string` 字段。
对于 `Bash`：检查 `command` 字段。Bash 特有的模式（CWE-95 shell eval、CWE-116 混淆执行）仅适用于 Bash 工具调用。

### 输出

**拦截时（退出码 2）：** 写入 stderr（作为错误消息传递给 Claude）：

```
VCP Security Gate — BLOCKED:
  CWE-798: Hardcoded secret detected. Use environment variables or a secret manager.
```

**抑制时（退出码 0）：** 将 JSON 输出到 stdout（通过 `systemMessage` 展示给用户）：

```json
{"systemMessage":"VCP Security Gate — WARNING: Suppressed 1 finding(s) via .vcp/config.json ignore (CWE-798)."}
```

### CWE 忽略

读取 `CLAUDE_PROJECT_DIR` 下的 `~/.vcp/config.json`（全局）和 `.vcp/config.json`（项目）。合并两个配置的 ignore 数组（取并集）。根据合并后的 ignore 列表中的 CWE 条目过滤模式。例如，任一配置的 ignore 列表中包含 `"CWE-798"` 将禁用所有硬编码密钥模式。被抑制的发现会通过 stdout JSON 发出警告，以便用户知晓。

该 hook 优雅地处理全局配置缺失的情况——如果 `~/.vcp/config.json` 不存在，则仅使用项目级忽略规则。

### 模式

完整的 21 个模式参考请参见 [[Security Gate Patterns.zh]]。

---

## test-quality-warning.ts

**当 AI 生成的测试代码包含 mock 滥用模式时发出警告。**

| 属性 (Property) | 值 (Value) |
|----------|-------|
| 事件 (Event) | `PostToolUse` |
| 触发条件 (Trigger) | `Write\|Edit`（仅测试文件） |
| 超时 (Timeout) | 10 秒 |
| 退出码 (Exit code) | 始终为 0（从不拦截——仅提供信息） |
| 命令 (Command) | `bun ${CLAUDE_PLUGIN_ROOT}/hooks/test-quality-warning.ts` |

### 输入

从 stdin 读取如下结构的 JSON：

```json
{
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/test_file.py",
    "content": "..."
  }
}
```

仅处理文件路径匹配测试文件模式的 `Write` 和 `Edit` 工具调用（`*.test.*`、`*.spec.*`、`test_*.*`、`__tests__/`、`*_test.go`、`*Test.java`、`*_test.rb`、`*_spec.rb`、`*_test.rs`）。非测试文件会被静默跳过。

### 模式

该 hook 检测 3 种 mock 滥用模式：

1. **过度 mock** — 超过 3 个 mock/stub 设置调用（`mock()`、`jest.fn()`、`vi.fn()`、`patch()`、`stub()`、`spyOn()`、`.mockReturnValue()`、`.mockResolvedValue()`、`.mockImplementation()`、`.return_value =`、`sinon.stub/mock/fake`）。对应 core-testing 规则 4。

2. **仅 mock 断言** — 测试包含 mock 断言（`.assert_called`、`.toHaveBeenCalled`、`.calledWith` 等）但没有值断言（`.toEqual`、`.toBe`、`assert`、`assertEqual` 等）。对应 core-testing 规则 5。

3. **同义反复的 mock 断言** — 测试断言 mock 返回的正是其配置的返回值（例如 `.mockReturnValue(42)` 后跟 `.toEqual(42)`）。对应 core-testing 规则 3。

### 输出

将警告以 JSON 格式输出到 stdout（通过 `systemMessage` 展示给用户）：

```json
{"systemMessage":"VCP Test Quality Warning — 2 issue(s) in tests/test_payments.py:\n  - Excessive mocking: 7 mock setup calls detected. VCP standard core-testing Rule 4: \"Mock external services, not internal logic.\" Consider reducing mocks to external boundaries only.\n  - Mock-only assertions: 3 mock assertion(s) found but no value assertions. VCP standard core-testing Rule 5: \"When you mock, verify the contract — not the call.\" Add assertions on return values or state changes."}
```

### 备注

- PostToolUse hooks 通过带有 `systemMessage` 的 JSON stdout 传递问题信息——这是 Claude Code 向用户展示 hook 输出的方式
- 警告仅提供信息；用户可以选择是否处理
- 该 hook 运行速度快（基于正则表达式，除 stdin 外无 I/O）

---

## stop-reminder.ts

**在提交前提醒运行 VCP 检查。**

| 属性 (Property) | 值 (Value) |
|----------|-------|
| 事件 (Event) | `Stop` |
| 触发条件 (Trigger) | AI 完成任务时 |
| 超时 (Timeout) | 无（快速，无 I/O） |
| 退出码 (Exit code) | 始终为 0 |
| 命令 (Command) | `bun ${CLAUDE_PLUGIN_ROOT}/hooks/stop-reminder.ts` |

### 输出

将 JSON 输出到 stdout（通过 `systemMessage` 展示给用户）：

```json
{"systemMessage":"Reminder: Run /vcp-audit, /vcp-review-tests, or /vcp-pre-commit-review before committing."}
```

---

## 诊断日志

在全局配置（`~/.vcp/config.json`）中启用 `debug` 后，所有 hooks 会将诊断条目写入项目根目录的 `.vcp/vcp.log`。该日志记录了每个 hook 的检查内容和决策结果，便于验证 hooks 是否在运行以及诊断问题。默认情况下 `debug` 为 `false`，不生成日志文件。

启用方式：`/vcp-config global set debug true` 或在 `~/.vcp/config.json` 中设置 `"debug": true`。

### 日志格式

```
2026-02-16T10:30:45.123Z [SessionStart] security-context: info — Generated context (9876 chars)\n--- BEGIN CONTEXT ---\n## VCP Standards Context\n...\n--- END CONTEXT ---
2026-02-16T10:31:02.456Z [PreToolUse] security-gate: allow — No findings
2026-02-16T10:31:05.789Z [PreToolUse] security-gate: block — CWE-798
2026-02-16T10:31:10.012Z [PreToolUse] security-gate: warn — Suppressed 1 finding(s) (CWE-798)
2026-02-16T10:32:00.345Z [PostToolUse] test-quality-warning: warn — 2 issue(s) in /src/foo.test.ts
2026-02-16T10:35:00.890Z [Stop] stop-reminder: info — Reminder shown
```

每行格式：`ISO_TIMESTAMP [event] source: decision — details`

### 备注

- `.vcp/*.log` 应添加到 `.gitignore`（VCP 自身的 `.gitignore` 已包含该条目）
- 日志记录采用尽力而为的策略——如果项目根路径不可用或非绝对路径，日志记录会被静默跳过
- 日志记录器通过 `vcp-logger.ts` 在 hooks 和 lib 模块间共享

---

## hooks.json 结构

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-gate.ts", "timeout": 10 }]
      },
      {
        "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-gate.ts", "timeout": 10 }]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/test-quality-warning.ts", "timeout": 10 }]
      }
    ],
    "SessionStart": [
      {
        "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-context.ts", "timeout": 15 }]
      }
    ],
    "Stop": [
      {
        "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/stop-reminder.ts" }]
      }
    ]
  }
}
```

### 环境变量

| 变量 (Variable) | 可用范围 (Available To) | 描述 (Description) |
|----------|-------------|-------------|
| `CLAUDE_PLUGIN_ROOT` | hooks.json 命令模板 | 在注册时解析为插件目录 |
| `CLAUDE_PROJECT_DIR` | 运行时的 hook 脚本 | 用户的项目根目录 |

注意：`CLAUDE_PLUGIN_ROOT` 是在 hooks.json 中展开的模板变量，而非脚本运行时可用的环境变量。Skills 使用 `.vcp/config.json` 中的 `pluginRoot` 替代。

---

---

# Dev Buddy Hooks

Dev Buddy 通过 `plugins/dev-buddy/hooks/hooks.json` 注册了 **3 个 hooks**。

## ralph-stage-gate.ts

**根据主计划的状态阻止乱序的阶段 skill 调用。**

| 属性 (Property) | 值 (Value) |
|----------|-------|
| 事件 (Event) | `PreToolUse` |
| 触发条件 (Trigger) | `Skill\|Bash` |
| 超时 (Timeout) | 10 秒 |
| 退出码 (Exit code) | 0 = 放行，2 = 拦截 |
| 命令 (Command) | `bun ${CLAUDE_PLUGIN_ROOT}/hooks/ralph-stage-gate.ts` |

### 行为

1. 从 stdin 读取 JSON（`{ tool_name, tool_input }`）
2. 在 `.vcp/plan/`（`CLAUDE_PROJECT_DIR` 下）查找最近的 `ralph-*.md` 主计划文件
3. 解析计划中的 **Status:** 字段
4. 对于 `Skill` 工具调用：检查调用的 dev-buddy skill 是否与当前状态匹配
5. 对于 `Bash` 工具调用：检查 runner 命令中的 `--stage-type` 是否与当前状态匹配

### 失败开放设计

以下情况下 hook 放行（退出 0）：
- 无计划文件
- 计划中无 **Status:** 字段
- 输入不可解析
- 工具调用不是 dev-buddy skill 或 runner 命令
- 状态值无法识别

### 状态到 Skill 的映射

| 计划状态 | 允许的 Skill | 允许的 `--stage-type` |
|---------|-------------|---------------------|
| `discover` | `dev-buddy-discover` | `discovery` |
| `requirements` | `dev-buddy-requirements` | `ralph-requirements` |
| `decompose` | `dev-buddy-decompose` | `decomposition` |
| `build` | `dev-buddy-build` | `ralph-build` |
| `review` | `dev-buddy-code-review` | `ralph-code-review` |
| `uat` | `dev-buddy-uat` | `ralph-uat` |
| `done` | （无——所有阶段 skills 被阻止） | （无） |

### 始终允许的 Skills

无论计划状态如何，以下 skills 不会被阻止：
- `dev-buddy-ralph`
- `dev-buddy-chatroom`
- `dev-buddy-once`
- `dev-buddy-config`

非 dev-buddy skills（如 VCP skills）始终放行。

### 前置条件检查

当 hook 允许阶段 skill（状态匹配）时，还会验证前一阶段已产出预期的产物。这些检查仅在 `Skill` 调用时触发，不在 `Bash` runner 调用时触发。

| 当前状态 | 前置条件 | 失败消息 |
|---------|---------|---------|
| `requirements` | `## Discovery` 部分不是 `(pending)` | 先完成 /dev-buddy-discover |
| `decompose` | `## Requirements` 部分不是 `(pending)` 且存在 `### AC-N:` 和 `### UAT-N:` 条目 | 先完成 /dev-buddy-requirements |
| `build` | `ralph/{slug}/` 中存在单元计划文件（`unit-*.md`） | 先完成 /dev-buddy-decompose |
| `review` | 所有单元计划文件状态为 `done` | 所有单元必须为 Status: done |
| `uat` | 计划内容中存在 `**Verdict:** approved` | 先完成 /dev-buddy-code-review |

---

## dispatch-gate.ts

**在检查点阶段阻止计划文件编辑，除非存在执行器分发证明。**

| 属性 (Property) | 值 (Value) |
|----------|-------|
| 事件 (Event) | `PreToolUse` |
| 触发条件 (Trigger) | `Edit\|Write` |
| 超时 (Timeout) | 10 秒 |
| 退出码 (Exit code) | 0 = 放行，2 = 拦截 |
| 命令 (Command) | `bun ${CLAUDE_PLUGIN_ROOT}/hooks/dispatch-gate.ts` |

### 行为

1. 从 stdin 读取 JSON（`{ tool_name, tool_input }`）
2. 仅拦截目标为 `.vcp/plan/ralph-*.md` 主计划文件的 `Edit`/`Write` 调用
3. 读取计划文件并解析 `**Status:**` 字段
4. 仅对检查点状态执行：`discover`、`requirements`、`decompose`
5. 检查 `.vcp/plan/.dispatch/{slug}-proof.json` 中的分发证明

### 失败开放设计

以下情况下 hook 放行（退出 0）：
- 输入不可解析
- 文件不是主计划（`.vcp/plan/` 下的 `ralph-*.md`）
- `Write` 一个尚不存在的文件（初始创建）
- 计划文件无法读取
- 状态缺失、未知，或不是检查点状态

### 证明验证

执行时，hook 验证：
1. 证明文件存在于 `.vcp/plan/.dispatch/{slug}-proof.json`
2. 证明是有效 JSON，包含 `stage` 字段
3. 证明的 stage 匹配当前计划状态
4. 证明有有效的 `executor_type`（`subscription`、`api` 或 `mixed`）
5. 对于非订阅执行器：`/tmp/.vcp/oneshot/` 中至少存在一个输出文件

---

## uat-completion-gate.ts

**除非所有 UAT 场景均显示 PASS，否则阻止 `uat→done` 状态转换。**

| 属性 (Property) | 值 (Value) |
|----------|-------|
| 事件 (Event) | `PreToolUse` |
| 触发条件 (Trigger) | `Edit\|Write` |
| 超时 (Timeout) | 10 秒 |
| 退出码 (Exit code) | 0 = 放行，2 = 拦截 |
| 命令 (Command) | `bun ${CLAUDE_PLUGIN_ROOT}/hooks/uat-completion-gate.ts` |

### 行为

1. 从 stdin 读取 JSON（`{ tool_name, tool_input }`）
2. 仅拦截 `.vcp/plan/ralph-*.md` 主计划文件上的 `Edit`/`Write` 调用
3. 对于 `Edit`：检查 `old_string` 是否包含 `**Status:** uat`，`new_string` 是否包含 `**Status:** done`
4. 对于 `Write`：读取现有文件检查当前状态是否为 `uat`，检查新内容是否设置状态为 `done`
5. 读取计划内容，从 `## Requirements` 中提取所有 `### UAT-N:` 定义
6. 查找最后一个 `## UAT Results` 部分，提取 `PASS` 条目
7. 如果任何已定义的 UAT 场景缺少 PASS 结果则拦截

### 失败开放设计

以下情况下 hook 放行（退出 0）：
- 输入不可解析
- 文件不是计划文件
- 编辑不是 `uat→done` 状态转换
- 计划中未找到 UAT 定义
- 计划文件无法读取
- 任何意外错误

### hooks.json 结构（Dev Buddy）

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Skill|Bash",
        "hooks": [
          {
            "type": "command",
            "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/ralph-stage-gate.ts",
            "timeout": 10
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/dispatch-gate.ts",
            "timeout": 10
          },
          {
            "type": "command",
            "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/uat-completion-gate.ts",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```
