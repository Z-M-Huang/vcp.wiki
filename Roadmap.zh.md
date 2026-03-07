# 路线图

## 当前状态

VCP 目前处于活跃开发阶段（v0.3.0）。VCP 插件已可使用，包含 41 项标准、10 个 skill 和实时 security gate 执行。Dev Buddy 插件增加了用于功能开发、bug 修复和多模型讨论的多 AI pipeline 编排。

## 已完成

- [x] [Security](https://github.com/Z-M-Huang/vcp/issues/1) — 基于 OWASP Top 10 和 CWE 的安全优先检查清单
- [x] [Architecture](https://github.com/Z-M-Huang/vcp/issues/2) — 整洁架构、单一职责、关注点分离
- [x] [Root Cause Analysis](https://github.com/Z-M-Huang/vcp/issues/3) — 在正确层级修复 Bug 的决策框架
- [x] [Frontend Structure](https://github.com/Z-M-Huang/vcp/issues/4) — 组件组织、状态管理、目录结构规范
- [x] [Code Quality](https://github.com/Z-M-Huang/vcp/issues/5) — 一致性、消除重复、清除死代码
- [x] [Frontend Security](https://github.com/Z-M-Huang/vcp/issues/6) — XSS 防护、认证令牌处理、CSP、CORS
- [x] [Error Handling](https://github.com/Z-M-Huang/vcp/issues/7) — 边界情况、边界值验证、结构化错误
- [x] [Frontend Performance](https://github.com/Z-M-Huang/vcp/issues/8) — 包体积管控、懒加载、渲染优化
- [x] [Testing](https://github.com/Z-M-Huang/vcp/issues/9) — 测试真实行为，而非 AI 假设
- [x] [Backend Structure](https://github.com/Z-M-Huang/vcp/issues/10) — HTTP 与业务逻辑分离、服务层
- [x] [Dependency Management](https://github.com/Z-M-Huang/vcp/issues/11) — 防止 slopsquatting 和供应链攻击
- [x] [Backend Security](https://github.com/Z-M-Huang/vcp/issues/13) — 注入防护、认证、密钥管理
- [x] [Backend Data Access](https://github.com/Z-M-Huang/vcp/issues/15) — 查询安全、迁移模式、连接管理
- [x] [Guard skills](https://github.com/Z-M-Huang/vcp/issues/22) — 执行钩子和技能（4 个技能、2 个钩子）
- [x] [Audit skills](https://github.com/Z-M-Huang/vcp/issues/23) — 代码库评估（2 个技能、1 个 agent）
- [x] [Testing skills](https://github.com/Z-M-Huang/vcp/issues/24) — 测试质量保障（3 个技能、1 个钩子）
- [x] [GDPR & CCPA/CPRA](https://github.com/Z-M-Huang/vcp/issues/27) — 数据删除、保留策略、用户同意、PII 处理
- [x] [PCI DSS v4.0](https://github.com/Z-M-Huang/vcp/issues/28) — 令牌化、卡号脱敏、CDE 隔离
- [x] [HIPAA](https://github.com/Z-M-Huang/vcp/issues/29) — PHI 加密、审计日志、保留策略、最小必要原则
- [x] [Database Encryption](https://github.com/Z-M-Huang/vcp/issues/30) — TDE、列级加密、密钥管理
- [x] [Database Schema Security](https://github.com/Z-M-Huang/vcp/issues/31) — 行级安全、数据分级、审计触发器、脱敏
- [x] [Standards Manifest](https://github.com/Z-M-Huang/vcp/issues/32) — 用于 AI 技能发现和路由的 manifest.json
- [x] [Skill Routing Design](https://github.com/Z-M-Huang/vcp/issues/33) — 上下文检测、.vcp/config.json 配置、标准加载
- [x] [Proactive security context](https://github.com/Z-M-Huang/vcp/issues/34) — SessionStart 钩子和 `/vcp-context` 技能，用于标准注入
- [x] [CWE-22 Path Traversal](https://github.com/Z-M-Huang/vcp/issues/35) — 路径规范化、遍历序列拦截、白名单
- [x] [CWE-434 File Upload](https://github.com/Z-M-Huang/vcp/issues/36) — Magic byte 验证、大小限制、存储在 webroot 之外
- [x] [Mobile Security](https://github.com/Z-M-Huang/vcp/issues/37) — Keychain/KeyStore、证书锁定、深度链接、生物识别、平台配置
- [x] [DevOps Security](https://github.com/Z-M-Huang/vcp/issues/38) — 容器、CI/CD 流水线、IaC、Kubernetes
- [x] [Web Accessibility](https://github.com/Z-M-Huang/vcp/issues/39) — WCAG 2.2、语义化 HTML、键盘导航、ARIA、颜色对比度
- [x] [API Design & Security](https://github.com/Z-M-Huang/vcp/issues/40) — REST 分页、RFC 9457 错误格式、GraphQL 深度限制、gRPC 认证
- [x] [Realtime Communication](https://github.com/Z-M-Huang/vcp/issues/41) — WebSocket 认证、来源验证、SSE 断点续传
- [x] [Caching Security](https://github.com/Z-M-Huang/vcp/issues/43) — 缓存投毒、缓存欺骗、缓存中的敏感数据
- [x] [Desktop Security](https://github.com/Z-M-Huang/vcp/issues/44) — Electron 上下文隔离、Tauri 能力模型、IPC 验证
- [x] [CLI Security & Quality](https://github.com/Z-M-Huang/vcp/issues/45) — Shell 注入、参数注入、退出码、信号处理、XDG
- [x] [Dev Buddy 插件](https://github.com/Z-M-Huang/vcp/issues/77) — 多 AI pipeline 编排，可配置阶段、8 个 agent、2 个 hook、多 provider 支持
- [x] [Accessibility Compliance](https://github.com/Z-M-Huang/vcp/issues/80) — ADA、Section 508/504、EAA、PSBAR、AODA、ACA、EN 301 549、WCAG 合规映射
- [x] 多模型 chatroom —— 独立的 `/dev-buddy-chatroom` skill，用于多模型讨论，支持可配置参与者和共识轮数

## 下一步计划

- [ ] [Custom Rule Repositories](https://github.com/Z-M-Huang/vcp/issues/46) — 允许组织添加自定义的 VCP 兼容标准
- [ ] [Conformance Model](https://github.com/Z-M-Huang/vcp/issues/25) — MUST/SHOULD/MAY 以及客观的通过/失败标准
- [x] [Agentic AI Security](https://github.com/Z-M-Huang/vcp/issues/26) — 5 项标准覆盖 OWASP ASI Top 10（ASI01–ASI10）：智能体安全、工具安全、权限管理、供应链、通信
- [ ] [Issue Triage Pipeline](https://github.com/Z-M-Huang/vcp/issues/18) — 自动为社区 Issue 打标签和去重
- [ ] [Codex CLI Support](https://github.com/Z-M-Huang/vcp/issues/19) — 适配 OpenAI Codex CLI 的标准
- [ ] [Gemini CLI Support](https://github.com/Z-M-Huang/vcp/issues/20) — 适配 Google Gemini CLI 的标准
- [ ] [Migration Plan Tooling](https://github.com/Z-M-Huang/vcp/issues/21) — 分析现有代码库与 VCP 的差距（独立仓库）

## 版本里程碑

| 版本 (Version) | 目标 (Target) | 关键交付物 (Key Deliverables) |
|---------|--------|-----------------|
| 0.1.0 | 已完成 | 初始发布 — 11 个作用域的 35 项标准、10 个技能、1 个 agent、4 个钩子、安全网关（21 个模式 / 9 个 CWE） |
| 0.2.4 | 已完成 | 一次性任务运行器（`/dev-buddy-once`）、CLI 模板验证、运行时占位符强制、编排器 `--cwd` 标志、VCP 感知安全分析 |
| 0.2.5 | 已完成 | 编排器顺序执行强制、生成/完成验证门控、JSON 结构验证、requirements-gatherer 纵深防御、agentic-ai 作用域（5 项标准，OWASP ASI Top 10）、强化核心标准（TLS 验证、框架特定 sink、调试模式） |
| 0.2.6 | 已完成 | 阶段内并行评审、会话恢复、无障碍合规标准、上下文中的标准参考 URL、API provider 超时执行、Docker 镜像 |
| 0.2.10 | 已完成 | 版本化阶段文件命名、多文件输出目录（`user-story/`、`plan/`）、轻量级 API 任务运行器、表单内 preset 测试、阶段验证、整合评审指南 |
| 0.2.13 | 已完成 | OpenAI preset 可配置 `max_output_tokens` |
| 0.2.14 | 已完成 | 分步实现评审、流式一次性输出 |
| 0.2.15 | 已完成 | 批量分步评审，支持 `review_interval` |
| 0.3.0 | 当前 | 多模型 chatroom（`/dev-buddy-chatroom`）、chatroom 配置 + Web 门户标签页、加载器语义验证 |
| 1.0.0 | 待定 | 市场发布、固定标准版本、合规性模型 |
