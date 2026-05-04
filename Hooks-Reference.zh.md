# Hooks 参考

VCP 注册 4 个 hook。Dev Buddy 在 v0.6.0 注册 0 个 hook；原先的顺序控制 hook 已由 state machine 和脚本 gate 替代。

## Hook 概览

| Hook | Event | Matcher | 是否阻塞 | 用途 |
|------|-------|---------|----------|------|
| `security-context.ts` | `SessionStart` | 全部 | 否 | 注入 VCP 标准上下文 |
| `security-gate.ts` | `PreToolUse` | `Write|Edit`, `Bash` | 是，exit 2 | 拦截危险模式 |
| `test-quality-warning.ts` | `PostToolUse` | `Write|Edit` | 否 | 警告测试中的 mock 滥用模式 |
| `stop-reminder.ts` | `Stop` | 全部 | 否 | 提醒运行 VCP 检查 |

## security-context.ts

通过 `@vcp-lib/runtime-adapter` 读取宿主项目根目录，加载全局/项目配置，获取适用标准，并输出紧凑规则摘要。如果宿主没有可靠注入 SessionStart 输出，可手动运行 `/vcp-context` 或 `$vcp-context`。

## security-gate.ts

在 Write/Edit/Bash 前运行。检查 9 类 CWE 的 21 个正则模式：

- CWE-798 硬编码秘密
- CWE-89 SQL 注入
- CWE-95 eval/code 注入
- CWE-79 `innerHTML` XSS
- CWE-502 不安全反序列化
- CWE-643 XPath 注入
- CWE-1321 原型污染
- CWE-1336 服务端模板注入
- CWE-116 shell 混淆

退出码：

| 代码 | 含义 |
|------|------|
| 0 | 允许 |
| 2 | 阻塞并将发现打印到 stderr |

全局和项目 ignore 数组合并。添加 `"CWE-798"` 会抑制全部 CWE-798 gate 模式，并在宿主支持 `systemMessage` 时发出警告。

## test-quality-warning.ts

当生成的测试文件包含以下模式时发出警告：

- 过度 mock 设置
- 只有 mock 断言
- 同义反复 mock 断言

它是建议型；更深评审请运行 `/vcp-review-tests`。

## stop-reminder.ts

提醒提交前运行 `/vcp-audit`、`/vcp-review-tests` 或 `/vcp-pre-commit-review`。

## hooks.json

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Write|Edit", "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-gate.ts", "timeout": 10 }] },
      { "matcher": "Bash", "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-gate.ts", "timeout": 10 }] }
    ],
    "PostToolUse": [
      { "matcher": "Write|Edit", "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/test-quality-warning.ts", "timeout": 10 }] }
    ],
    "SessionStart": [
      { "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/security-context.ts", "timeout": 15 }] }
    ],
    "Stop": [
      { "hooks": [{ "type": "command", "command": "bun ${CLAUDE_PLUGIN_ROOT}/hooks/stop-reminder.ts" }] }
    ]
  }
}
```

## 诊断日志

当 `~/.vcp/config.json` 中 `debug` 为 true 时，hook 写入 `.vcp/vcp.log`。请将 `.vcp/*.log` 加入 `.gitignore`。
