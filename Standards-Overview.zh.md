# 标准概览

VCP 包含 41 项标准，分属 12 个作用域（scope）。所有标准均在运行时从 [manifest](https://github.com/Z-M-Huang/vcp/blob/main/standards/manifest.json) 远程加载，无需保存本地副本。

## 标准加载流程

1. 技能（或共享的 TypeScript 模块）从 GitHub 获取 `manifest.json`（v2 版本）
2. v2 manifest 的 `scopes` 对象将作用域名称映射到 `standards/scopes/` 下的分作用域 manifest 文件
3. 逐一获取各作用域 manifest，并将其中的标准扁平化为统一列表
4. 根据项目 `.vcp/config.json` 中配置的作用域和合规设置过滤标准
5. 通过完整的 HTTPS URL（获取前会做校验）逐一获取每项适用标准
6. 从每项标准中提取 `## Rules` 部分

## 按作用域分类的标准

### Core（12 项标准，适用范围：始终生效）

这些标准适用于**所有** VCP 配置的项目，无论作用域如何设置。

| ID | 严重程度 (Severity) | 标题 (Title) | 描述 (Description) |
|----|----------|-------|-------------|
| `core-security` | critical | Security | 输入验证、输出编码、参数化查询、密钥管理、密码学、认证、授权、反序列化、数据保护、时序攻击、密钥生命周期、原型污染 |
| `core-secure-defaults` | critical | Secure Defaults | 禁止硬编码回退密钥、禁止默认凭证、安全的加密默认值、默认拒绝权限、安全失败、生产环境禁用调试、启动校验 |
| `core-api-design-security` | high | API Design Security | 安全路径即简易路径、禁止调用方选择算法、语义类型、不忽略安全失败、配置悬崖、危险操作需显式启用 |
| `core-dependency-management` | critical | Dependency Management | 锁文件管理、版本锁定、包校验、slopsquatting 检测、供应链工具 |
| `core-architecture` | high | Architecture | 单一职责、关注点分离、依赖方向、层边界 |
| `core-root-cause-analysis` | high | Root Cause Analysis | 在正确层级修复、追溯到根源、打破死亡螺旋 |
| `core-code-quality` | high | Code Quality | 一致性、消除重复、清除死代码、命名规范、AI 上下文保留的策略性注释 |
| `core-error-handling` | high | Error Handling | 边界情况、边界值验证、结构化错误、不吞没错误 |
| `core-testing` | high | Testing | 测试真实行为、有意义的断言、边界情况、禁止纯 Mock 测试 |
| `core-attack-surface` | high | Attack Surface Analysis | 入口点映射、访问级别分类、按暴露程度分配安全措施、攻击面缩减 |
| `core-data-flow-security` | critical | Data Flow Security | 源-汇分析、污点追踪、无防御路径检测、ReDoS 防护 |
| `core-concurrency-security` | high | Concurrency Security | TOCTOU 防护、幂等性密钥、数据库事务隔离、乐观并发控制、咨询锁 |

### Web Frontend（4 项标准，适用范围：web-frontend）

| ID | 严重程度 (Severity) | 标题 (Title) | 描述 (Description) |
|----|----------|-------|-------------|
| `web-frontend-security` | critical | Frontend Security | XSS 防护、CSP、CORS、认证令牌处理、iframe 沙箱、点击劫持、SRI、DOM XSS sink、postMessage 验证、第三方脚本沙箱 |
| `web-frontend-structure` | high | Frontend Structure | 组件组织、状态管理、目录结构规范 |
| `web-frontend-accessibility` | high | Web Accessibility | WCAG 2.2、语义化 HTML、键盘导航、ARIA、颜色对比度、焦点管理 |
| `web-frontend-performance` | medium | Frontend Performance | 包体积管控、懒加载、代码分割、渲染优化 |

### Web Backend（6 项标准，适用范围：web-backend）

| ID | 严重程度 (Severity) | 标题 (Title) | 描述 (Description) |
|----|----------|-------|-------------|
| `web-backend-security` | critical | Backend Security | 注入防护、认证、授权、密钥管理、速率限制、SSRF、路径遍历、文件上传、XXE、请求走私、数据库 TLS、JWT 安全、OAuth/OIDC |
| `web-backend-structure` | high | Backend Structure | HTTP 与业务逻辑分离、服务层、中间件规范 |
| `web-backend-data-access` | high | Backend Data Access | 查询安全、迁移模式、连接管理、ORM 使用 |
| `web-backend-api-design` | high | API Design and Security | REST 分页、RFC 9457 错误格式、GraphQL 深度限制、gRPC 认证、幂等性、持久化查询、不安全的 API 消费、业务流程保护 |
| `web-backend-realtime` | high | Realtime Communication | WebSocket 认证、来源验证、消息模式验证、SSE 断点续传 |
| `web-backend-caching` | high | Caching Security | 缓存投毒、缓存欺骗、缓存中的敏感数据、Redis ACL |

### Database（2 项标准，适用范围：database）

| ID | 严重程度 (Severity) | 标题 (Title) | 描述 (Description) |
|----|----------|-------|-------------|
| `database-encryption` | critical | Database Encryption | TDE、列级加密、密钥管理、PII 保护 |
| `database-schema-security` | high | Database Schema Security | 行级安全、数据分级、审计触发器、脱敏 |

### Mobile（2 项标准，适用范围：mobile）

| ID | 严重程度 (Severity) | 标题 (Title) | 描述 (Description) |
|----|----------|-------|-------------|
| `mobile-security` | critical | Mobile Security | Keychain/KeyStore、证书锁定、深度链接、生物识别、IPC、后台数据保护、App 远程认证、二进制保护、备份排除、隐私控制 |
| `mobile-platform-configuration` | high | Mobile Platform Configuration | ATS、Network Security Config、权限管理、WebView、跨平台框架 |

### Desktop（1 项标准，适用范围：desktop）

| ID | 严重程度 (Severity) | 标题 (Title) | 描述 (Description) |
|----|----------|-------|-------------|
| `desktop-security` | critical | Desktop Application Security | Electron 上下文隔离、Tauri 能力模型、IPC 验证、CSP、自动更新验证、代码签名、DevTools、preload 完整性、原生模块、IPC 原型污染 |

### CLI（1 项标准，适用范围：cli）

| ID | 严重程度 (Severity) | 标题 (Title) | 描述 (Description) |
|----|----------|-------|-------------|
| `cli-security-and-quality` | high | CLI Security and Quality | Shell 注入、参数注入、安全临时文件、退出码、信号处理、XDG 规范 |

### DevOps（4 项标准，适用范围：devops）

| ID | 严重程度 (Severity) | 标题 (Title) | 描述 (Description) |
|----|----------|-------|-------------|
| `devops-container-security` | critical | Container Security | 非 root 容器、多阶段构建、固定摘要、削减 capability、镜像扫描、cosign 来源证明、最小基础镜像、seccomp/AppArmor、Docker socket、rootless 模式 |
| `devops-cicd-security` | critical | CI/CD Pipeline Security | SHA 固定 action、最小权限、脚本注入防护、OIDC 认证、SLSA 来源证明、pull_request_target 限制 |
| `devops-iac-security` | high | Infrastructure as Code Security | 禁止硬编码凭证、最小权限 IAM、加密存储、锁定状态文件、策略即代码 CI、漂移检测、模块版本锁定 |
| `devops-kubernetes-security` | high | Kubernetes Security | Pod 安全策略、RBAC、网络策略、外部密钥管理器、Istio mTLS、安全 Ingress、Falco 运行时监控、集群加固 |

### Agentic AI（5 项标准，适用范围：agentic-ai）

AI 智能体开发标准 —— MCP 服务器、多智能体系统和 LLM 工具使用。覆盖 [OWASP Agentic AI Security Initiative Top 10（2025 年 12 月）](https://genai.owasp.org/2025/12/09/owasp-genai-security-project-releases-top-10-risks-and-mitigations-for-agentic-ai-security/) 的全部 10 个类别。

| ID | 严重程度 (Severity) | 标题 (Title) | 描述 (Description) |
|----|----------|-------|-------------|
| `agentic-ai-agent-security` | critical | Agent Security | 提示注入防御（ASI01）、沙箱代码执行（ASI05）、RAG/记忆投毒防护（ASI06）、人工监督要求（ASI09） |
| `agentic-ai-tool-security` | critical | Tool Security | 工具白名单、MCP 服务器审核、工具参数验证、调用审计日志（ASI02） |
| `agentic-ai-permissions` | critical | Agent Permissions | 最小权限、凭证范围控制、会话级令牌、恶意智能体检测、文件系统/网络隔离（ASI03、ASI10） |
| `agentic-ai-supply-chain` | critical | Agentic Supply Chain | MCP 服务器完整性、工具描述符篡改检测、模型来源验证、智能体身份验证（ASI04） |
| `agentic-ai-communication` | high | Agent Communication | 认证的智能体间消息、消息完整性、熔断器、级联故障防护（ASI07、ASI08） |

### Compliance（4 项标准，适用范围：compliance:{framework}）

这些标准仅在 `.vcp/config.json` 中配置了对应合规框架时才会加载。

| ID | 严重程度 (Severity) | 适用条件 (Applies When) | 描述 (Description) |
|----|----------|-------------|-------------|
| `compliance-gdpr` | critical | `compliance` 中包含 `"gdpr"` | 数据删除、保留策略、用户同意、PII 处理、CCPA/CPRA |
| `compliance-pci-dss` | critical | `compliance` 中包含 `"pci-dss"` | 令牌化、卡号脱敏、CDE 隔离、PCI DSS v4.0 |
| `compliance-hipaa` | critical | `compliance` 中包含 `"hipaa"` | PHI 加密、审计日志、保留策略、最小必要原则 |
| `compliance-accessibility` | critical | `compliance` 中包含 `"accessibility"` | ADA、Section 508/504、EAA、PSBAR、AODA、ACA、EN 301 549、WCAG 合规映射、无障碍声明、VPAT/ACR、投诉处理 |

## 严重程度等级

| 严重程度 (Severity) | 含义 (Meaning) | 示例 (Examples) |
|----------|---------|---------|
| **critical** | 安全漏洞或合规违规 | SQL 注入、硬编码密钥、缺少加密 |
| **high** | 造成长期损害的架构违规 | 违反单一职责、层边界泄露、缺少错误处理 |
| **medium** | 随时间累积的质量问题 | 代码重复、命名不一致、包体积膨胀 |
| **low** | 轻微的风格或约定问题 | （当前无此级别——所有标准均为 medium 或以上） |

## 交叉引用

标准之间及与外部资源的相互引用：
- **OWASP Top 10:2025** — Web 应用安全风险
- **OWASP ASVS v5.0** — 应用安全验证标准
- **OWASP Mobile Top 10** — 移动应用安全风险
- **OWASP API Security Top 10** — API 安全风险
- **OWASP Agentic AI Security Top 10 (ASI)** — AI 智能体安全风险（ASI01–ASI10）
- **CWE (Common Weakness Enumeration)** — 漏洞分类体系
- **WCAG 2.2** — Web 无障碍指南
- **OpenSSF** — 开源安全指导

## 查看标准

所有标准位于 [`standards/`](https://github.com/Z-M-Huang/vcp/tree/main/standards) 目录，采用扁平的 `{scope}-{topic}.md` 命名方式。作用域 manifest 文件位于 [`standards/scopes/`](https://github.com/Z-M-Huang/vcp/tree/main/standards/scopes)。

有关标准的结构与编写指南，请参阅 [[Standards Format Specification.zh]]。
