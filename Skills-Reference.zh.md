# Skill 参考

VCP 有 10 个 skill。Claude Code 使用 `/` 调用；Codex CLI 使用 `$` 调用。

| Skill | 用途 |
|-------|------|
| `vcp-init` | 创建/更新 `~/.vcp/config.json` 和 `.vcp/config.json` |
| `vcp-config` | 查看和修改全局/项目配置 |
| `vcp-context` | 注入适用标准上下文 |
| `vcp-audit` | 按适用标准审计代码 |
| `vcp-pre-commit-review` | 审查变更文件并输出 PASS/BLOCK |
| `vcp-dependency-check` | 检查 lockfile、版本范围、包存在性、可疑依赖 |
| `vcp-review-tests` | 审查测试中的 mock 滥用、同义反复和缺失边界情况 |
| `vcp-coverage-gaps` | 将源文件映射到测试并识别未测试函数 |
| `vcp-test-plan` | 生成聚焦测试计划 |
| `vcp-root-cause-check` | 检查修复是否针对根因 |

## 宿主感知工作流

每个 skill 都是 launcher。权威工作流文本由 VCP MCP server 暴露：

- prompt，例如 `vcp_audit`
- resource，例如 `vcp://prompts/vcp-audit`
- fallback tool：`get_prompt({ command, host, arguments, project_path })`

当 prompt/resource 没有自动出现在上下文中时，Codex 用户应优先使用配对 MCP 工具。

## 常用命令

```text
/vcp-init
/vcp-config show
/vcp-context
/vcp-audit src/
/vcp-audit quick
/vcp-audit compliance gdpr
/vcp-pre-commit-review
/vcp-dependency-check
/vcp-review-tests tests/
/vcp-coverage-gaps src/
/vcp-test-plan src/auth.ts
/vcp-root-cause-check "payment timeout 的修复"
```

Codex 等价命令把 `/` 换成 `$`。

## Config 工具

VCP MCP server 提供确定性 helper：

| Tool | 用途 |
|------|------|
| `detect_installation` | 识别当前插件根目录 |
| `validate_plugin_root` | 验证 legacy `pluginRoot` |
| `resolve_config` | 解析 standards URL、适用标准、ignore、severity、exclude |
| `list_prompts` | 列出 VCP 工作流 prompt |
| `get_prompt` | 获取宿主感知工作流说明 |

## 输出期望

- `vcp-audit` 和 `vcp-pre-commit-review` 应包含 severity、standard/rule 引用、文件路径和修复建议。
- `vcp-pre-commit-review` 应以明确 PASS/BLOCK 结论结束。
- `vcp-dependency-check` 应区分 lockfile、版本范围、幻觉包和可疑包名风险。
- `vcp-review-tests` 应优先关注行为断言，而不是 mock 调用断言。
