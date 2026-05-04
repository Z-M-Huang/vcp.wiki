# 配置方案

## 个人开发者

VCP 项目配置：

```json
{
  "version": "1.0",
  "scopes": { "web-frontend": true, "web-backend": true, "database": false },
  "compliance": [],
  "frameworks": ["react"],
  "exclude": ["node_modules/**", "dist/**"],
  "severity": "medium",
  "ignore": []
}
```

Dev Buddy 保持默认配置；需要 API/CLI provider 时再运行 `/dev-buddy-config` 添加 preset。

## 团队基线

用全局默认值共享严重性和忽略项：

```json
{
  "standards_url": "https://raw.githubusercontent.com/Z-M-Huang/vcp/main/standards/manifest.json",
  "debug": false,
  "defaults": {
    "severity": "medium",
    "ignore": []
  }
}
```

提交 `.vcp/config.json` 来共享项目作用域和排除项。不要提交 `~/.vcp/ai-presets.json`。

## 合规项目

```json
{
  "version": "1.0",
  "scopes": { "web-backend": true, "database": true, "devops": true },
  "compliance": ["gdpr", "pci-dss"],
  "frameworks": ["node", "postgresql"],
  "exclude": ["node_modules/**", "dist/**", "coverage/**"],
  "severity": "low",
  "ignore": []
}
```

发布前运行 `/vcp-audit compliance gdpr` 和 `/vcp-audit compliance pci-dss`。

## Dev Buddy 多模型评审

在 discovery 和 code review 中加入 API reviewer，同时保持 build 为单 executor：

```json
{
  "stages": {
    "ralph-code-review": {
      "executors": [
        { "system_prompt": "ralph-code-reviewer", "preset": "openai-api", "model": "gpt-5.4", "parallel": true },
        { "system_prompt": "ralph-code-reviewer", "preset": "anthropic-api", "model": "claude-sonnet-4.5", "parallel": true },
        { "system_prompt": "ralph-code-reviewer", "preset": "anthropic-subscription", "model": "sonnet" }
      ]
    },
    "unit-review": {
      "executors": [
        { "system_prompt": "unit-reviewer", "preset": "openai-api", "model": "gpt-5.4" }
      ]
    }
  }
}
```

多 executor 阶段的最后一个 executor 是 synthesizer，不应设置 `parallel: true`。

## 调试 Hook

```text
/vcp-config global set debug true
```

日志写入 `.vcp/vcp.log`。请将 `.vcp/*.log` 添加到 `.gitignore`。
