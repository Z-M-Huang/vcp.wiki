# 故障排除

常见错误、问题诊断方法和恢复指南。

## VCP 问题

### "Run /vcp-init first"

**症状：** VCP 技能提示运行 `/vcp-init` 后停止。

**原因：** 技能需要 `.vcp/config.json` 中有效的 `pluginRoot` 字段。

**修复：** 运行 `/vcp-init`。如果已有 `.vcp/config.json` 但缺少 `pluginRoot`，再次运行会补全此字段。

### 安全门阻止合法代码

**症状：** 安全门因 CWE 警告阻止了 Write/Edit/Bash 调用，但代码是安全的。

**原因：** 安全门使用正则匹配，可能产生误报。

**修复选项：**
1. 重构代码以避免匹配模式（首选）
2. 添加 CWE 忽略：`/vcp-config ignore CWE-798`
3. 将误报[报告为 GitHub issue](https://github.com/Z-M-Huang/vcp/issues)

### 会话开始时上下文未注入

**症状：** AI 写的代码忽略 VCP 规则。

**修复：** `/vcp-context` — 手动注入规则。

### 审计显示无标准

**症状：** `/vcp-audit` 报告加载了 0 个标准。

**修复：**
1. 检查网络连接
2. 验证 `standards_url`：`/vcp-config global show`
3. 验证至少启用了一个作用域：`/vcp-config show`

---

## Dev Buddy 问题

### 流水线卡住

**诊断：** 查看 `.vcp/task/pipeline-tasks.json` 和最近的产物文件。

**修复选项：**
- 等待 — 修复循环自动运行
- 重置：`rm -rf .vcp/task/` 然后重新运行

### "Team not found"

**原因：** 流水线团队被清理或未成功创建。

**修复：** 删除 `.vcp/task/` 后重新开始。

### 监控长时间运行的阶段进度

**症状：** 多执行器阶段（discovery、requirements 等）长时间运行，无可见输出。

**解决方案：** 从另一个终端轮询进度文件：

```bash
cat .vcp/plan/.state/stage-progress-discovery-*.json | jq '{completed, failed, total, executors: [.executors[] | {index, status, duration_s}]}'
```

文件在每个执行器完成时原子更新。`finished_at: null` 表示阶段仍在运行。`completed` 和 `failed` 显示已完成的执行器数量。

### API 预设超时

**修复选项：**
1. 在 Web 门户中增加超时时间
2. 使用更快的模型
3. 将大功能拆分为小任务

### CLI 预设 "Command Not Found"

**修复：**
1. 验证工具已安装：`which codex`
2. Docker 中确保工具在容器内安装
3. 在 Web 门户中点击 **Test Command** 验证

### API 预设认证错误

**修复：**
1. 验证 API 密钥（Web 门户中 Reveal 查看完整密钥）
2. 检查模型名称（大小写敏感）
3. 检查 Base URL
4. 点击 Test 查看每个模型的结果

### RCA 分析师意见不一致

**正常行为。** 编排器会要求您选择正确的诊断或确认两者都可能有效。

### 审查验证器阻止审查

**预期行为。** 验证器确保审查者检查了所有验收标准。审查者会重试。

### 配置在运行间变更

**原因：** 两次运行间修改了 `~/.vcp/dev-buddy.json`。

**选项：** 继续使用旧配置或重新开始。

---

## 调试模式

启用详细日志：

```
/vcp-config global set debug true
```

VCP 钩子写入 `.vcp/vcp.log`，Dev Buddy 写入 `.vcp/dev-buddy.log`。VCP 钩子日志记录检查了什么文件、匹配了什么模式、做了什么决定。

API 任务运行器日志（在 `.vcp/dev-buddy.log` 中）包括：会话环境（掩码 API 密钥）、协议和模型配置、完整系统提示、完整任务文本。

**完成后关闭调试模式：** `/vcp-config global set debug false`

---

## 读取诊断文件

### `pipeline-tasks.json`

流水线状态文件。关键字段：`team_name`（活动团队）、`pipeline_type`（流水线类型）、`config_hash`（恢复漂移检测）、`stages`（任务 ID 和当前版本）。

### 审查产物 (`*-v{V}.json`)

包含：`status`（approved/needs_changes/rejected）、`summary`、`issues`、`requirements_coverage`。

版本号（`v1`、`v2`...）显示审查历史。所有版本都保留。

### RCA 产物

包含：`root_cause.summary`、`root_cause.root_file`、`root_cause.confidence`、`root_cause.category`。

---

## 紧急恢复

1. 删除流水线状态：`rm -rf .vcp/task/`
2. 验证 VCP 配置：`/vcp-config show`
3. 验证 Dev Buddy 配置：`/dev-buddy-config list`
4. 从头重新运行

删除 `.vcp/task/` 始终安全 — 仅包含临时流水线产物。

---

## 另请参阅

- [[常见问题|FAQ.zh]] — 常见问答
- [[已知限制|Known-Limitations.zh]] — VCP 和 Dev Buddy 的限制
- [[运行第一个流水线|Running-Your-First-Pipeline.zh]] — 正常流水线流程
- [[配置工作原理|How-Configuration-Works.zh]] — 配置效果说明
