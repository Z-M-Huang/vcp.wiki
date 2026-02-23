# Security Gate 模式

Security gate hook（`security-gate.ts`）对代码检查 9 个 CWE 类别下的 21 个正则表达式模式。本页记录了所有模式的详细信息。

## CWE-798：硬编码密钥

### 模式 1：硬编码密码和 API 密钥

检测将字面字符串赋值给密钥相关变量名（password、api_key、secret、token 等）的操作。

**捕获：** 类似 `pw = "literal_value"` 的变量赋值，其中变量名暗示为凭据。

**放行：** 引用环境变量、空字符串或函数调用。

### 模式 2：AWS 访问密钥

检测 AWS 访问密钥 ID——以 AKIA、ASIA、ABIA、ACCA 或 ANPA 开头的 20 字符字符串。

### 模式 3：私钥

检测 PEM 编码的私钥头（RSA、EC、DSA、OPENSSH、PGP）。

### 模式 4：JWT 令牌

检测 JSON Web Token——以 `eyJ` 开头、由点分隔的三段 base64url 编码字符串。

### 模式 15：包含凭据的数据库连接字符串

检测嵌入了用户名和密码的数据库连接 URI（例如 `mongodb://user:pass@host`、`postgres://user:pass@host`）。覆盖 MongoDB、PostgreSQL、MySQL、Redis 和 AMQP 协议。

**捕获：** 格式为 `://user:password@host` 的连接字符串。

**放行：** 不包含嵌入凭据的连接字符串（例如 `mongodb://host:27017/mydb`）。

### 模式 16：硬编码的 Bearer 令牌

检测包含 40 个以上字符值的硬编码 Bearer 令牌字符串。

**捕获：** 包含较长令牌值的字面 `"Bearer eyJabc..."` 字符串。

**放行：** 短占位符如 `"Bearer ${token}"`。

### 模式 17：Google/GitHub API 密钥前缀

检测带有已知提供商前缀的 API 密钥：Google（`AIza` + 35 字符）、GitHub PATs（`ghp_`、`gho_`、`ghs_` + 36 字符）以及 GitHub 细粒度令牌（`github_pat_` + 22+ 字符）。

---

## CWE-89：SQL 注入

### 模式 5：SQL 字符串拼接

检测通过拼接变量构建的 SQL 查询。当 SQL 关键字（SELECT、INSERT、UPDATE、DELETE、DROP、ALTER、CREATE、EXEC、UNION、MERGE、GRANT、REVOKE、TRUNCATE）与字符串拼接运算符（`+`、模板字面量）同时出现时触发。

**捕获：** 使用 `+` 运算符将用户输入拼接到 SQL 字符串中。

**放行：** 参数化查询、查询构造器方法、ORM。

### 模式 6：SQL 模板字面量注入

检测使用 `${}` 插值的模板字面量 SQL 查询。同时覆盖 Prisma 不安全方法（`$queryRawUnsafe`、`$executeRawUnsafe`）和 Knex 原始查询方法（`whereRaw`、`havingRaw`、`orderByRaw`、`joinRaw`）中的拼接。

**放行：** Prisma 标记模板语法（`` $queryRaw`...` ``），这是参数化且安全的。

---

## CWE-95：代码注入

### 模式 7：eval() 使用用户输入（JavaScript/Python）

检测 `eval()` 被传入变量或表达式而非字符串字面量的调用。

**捕获：** 将变量、函数返回值或表达式传递给 eval。

**放行：** eval 使用字面字符串（静态内容）。

### 模式 8：Shell eval 使用动态输入（仅 Bash）

*仅对 Bash 工具调用进行检查。*

检测 shell `eval` 命令中包含变量展开（`$var`、`$(...)`、反引号替换）的情况。

---

## CWE-79：跨站脚本攻击

### 模式 9：innerHTML 使用变量

检测 `.innerHTML` 被赋值为变量而非字符串字面量的情况。

**捕获：** 将变量、函数返回值或表达式赋值给 innerHTML。

**放行：** 赋值空字符串或静态 HTML 字符串字面量。使用 `.textContent`（始终安全）。

---

## CWE-502：不安全的反序列化

### 模式 10：Python pickle

检测使用 Python pickle 模块加载/反序列化数据的操作。pickle 在处理不可信数据时本质上是不安全的——应使用 JSON 替代。

### 模式 11：YAML load 未指定安全 Loader

检测 YAML load 调用中未指定安全 Loader 参数的情况。安全的替代方案是 `yaml.safe_load()` 或显式传入 `Loader=yaml.SafeLoader`。

### 模式 12：YAML unsafe/full load

检测显式使用 YAML 的 unsafe 或 full loader 函数，这些函数可执行任意代码。

### 模式 13：node-serialize

检测使用 `node-serialize` 库的反序列化函数，这可能导致远程代码执行。

---

## CWE-643：XPath 注入

### 模式 18：XPath 字符串拼接

检测 `.xpath()` 调用中包含字符串拼接（f-strings、`+` 运算符、模板字面量）的情况。XPath 注入允许攻击者操控查询以访问未授权的数据。

**捕获：** `.xpath(f"/users/user[@name='{name}']")` 及类似的插值模式。

**放行：** 静态 XPath 字符串、参数化 XPath 查询。

---

## CWE-1321：原型污染

### 模式 19：__proto__ 和 constructor.prototype 赋值

检测对 `__proto__`（方括号或点号访问）和 `constructor.prototype` 或 `constructor["prototype"]` 的直接赋值。原型污染可能导致拒绝服务、属性注入或远程代码执行。

**捕获：** `obj["__proto__"] = ...`、`obj.__proto__ = ...`、`obj.constructor.prototype.isAdmin = true`、`constructor["prototype"]` 方括号访问。

**放行：** 防御性检查如 `if (key === "__proto__") throw`。

---

## CWE-1336：服务端模板注入（SSTI）

### 模式 20：Jinja2 Template() / from_string() 使用变量

检测 Jinja2 `Template()` 构造函数以变量参数调用的情况，或在 Jinja2 环境变量（如 `env`、`jinja_env`）上调用 `.from_string()` 的情况。当用户控制的输入到达模板引擎时，攻击者可以注入模板指令以实现远程代码执行。

**捕获：** `Template(user_input)`、`env.from_string(user_data)`、`jinja_env.from_string(data)` —— 模板构造函数或 Jinja2 环境对象上的变量参数。

**放行：** `Template("<h1>Hello</h1>")`（字符串字面量）、`myLib.from_string(data)`（非模板库 —— 仅 Jinja2 环境前缀会触发）。

### 模式 21：Handlebars.compile() 使用变量

检测 `Handlebars.compile()` 以变量参数（而非字符串字面量）调用的情况。使用用户输入进行动态 Handlebars 编译会导致模板注入。

**捕获：** `Handlebars.compile(userTemplate)` —— 变量参数。

**放行：** `Handlebars.compile("<div>{{name}}</div>")` —— 字符串字面量参数。

---

## CWE-116：编码的 Shell 执行

*仅对 Bash 工具调用进行检查。*

### 模式 14：解码后执行

检测编码数据（base64、xxd）被解码后管道传输到 shell 执行的情况。此模式捕获：
- Base64 解码内容通过管道传输到 sh/bash/shell
- xxd 反向转换内容通过管道传输执行
- `sh -c` 结合 base64 解码子 shell

---

## 模式的应用方式

### 按工具类型

| 工具 (Tool) | 检查的模式 (Patterns Checked) |
|------|-----------------|
| Write | 除 CWE-95 shell eval 和 CWE-116 外的所有模式 |
| Edit | 除 CWE-95 shell eval 和 CWE-116 外的所有模式（检查 `new_string` 字段） |
| Bash | 所有模式，包括 Bash 特有模式（CWE-95 shell eval、CWE-116） |

### 内容提取

- **Write：** 检查 `content` 字段
- **Edit：** 检查 `new_string` 字段
- **Bash：** 检查 `command` 字段

### 退出码

- **0** — 无模式匹配（放行）
- **2** — 一个或多个模式匹配（拦截）。所有匹配的 CWE 均会报告。

## 忽略行为

可通过在 `.vcp/config.json` 的 `ignore` 数组中添加 CWE 条目来抑制模式：

```json
{
  "ignore": ["CWE-798"]
}
```

这会禁用该 CWE 下的所有模式。无法选择性禁用某个 CWE 内的单独模式。

当 CWE 模式被抑制时，security gate 会向 stderr 输出警告（`VCP Security Gate — WARNING: Suppressed ...`），以便用户知道发现已被匹配但被忽略。工具调用将被放行（退出码 0）。

## 测试覆盖

Security gate 在 `security-gate.test.ts` 中有 50 个测试，覆盖：
- 所有 21 个模式的基线检测
- Bash 特有模式的作用域限制
- SSTI 检测（Jinja2、Handlebars）及误报规避
- CWE 忽略行为（抑制和警告）
- 配置边界情况（无配置、JSON 格式错误、父目录隔离）
- 误报规避（防御性 `__proto__` 检查、安全的数据库 URL、短 Bearer 占位符、字符串字面量模板）
