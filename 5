# 通用 AI 友好型 HTTP-CLI 封装规范

> 适用于为任意 HTTP API 快速封装一个面向 AI Agent / 脚本调用的命令行工具。基于 [cliframe](https://wiki.huawei.com/domains/187074/wiki/402556/codehub-y.huawei.com/pineapple/tool/cliframe) 框架，通过配置文件 + Swagger 即可零业务代码生成完整 CLI。

---

# 第一部分：规范

## 一、适用范围与目标

### 1.1 适用范围

本规范适用于：

- 已有 HTTP API（无论基于 Gin、Echo、FastAPI、Spring 等）需要暴露为 CLI 的场景。
- 希望让 LLM Agent、CI/CD 脚本或运维工具通过结构化、可探索、可解析的方式调用 API 的场景。
- 使用 Go 语言实现 CLI 的工程项目。

### 1.2 设计目标

| **目标**        | **说明**                                                                                                                                        |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **复用 API 文档** | 以 OpenAPI/Swagger（`swagger.json`）作为 API 元数据的唯一真相源。                                                                                            |
| **配置驱动**      | 通过最小化配置文件决定哪些 API 暴露为 CLI 命令。                                                                                                                 |
| **零业务代码**     | 基于 [cliframe](https://wiki.huawei.com/domains/187074/wiki/402556/codehub-y.huawei.com/pineapple/tool/cliframe) 框架，启动时自动加载配置与 Swagger，动态构建命令树。 |
| **AI 可探索**    | 支持`help` 分层探索和 `describe` 输出完整语义契约。                                                                                                           |
| **语义契约输出**    | 所有输出统一为 JSON-RPC 2.0，便于模型和脚本解析。                                                                                                               |
| **扁平化旗标**     | HTTP body 自动展开为 CLI 旗标，Agent 无需构造 JSON 即可逐字段传参。                                                                                               |

### 1.3 核心架构

```
cli_config.json  ─┐
                   ├─→  Config Loader  ─┐
swagger.json     ─┤                    ├─→  Command Builder  ─→  Cobra Commands
                   └─→  Swagger Parser ─┘
                                                                    │
                                                                    ▼
                    HTTP Client  ←──────────────  Command Executor
                                                                    │
                                                                    ▼
                                                           JSON-RPC Output
​
```

cliframe 框架自带基于 `imroc/req/v3` 的 HTTP 客户端、基于 `jwt-go` 的 Token 解析、基于 `zap` 的日志器、基于 OS keyring 的 token 存储，零配置即可启动。

### 1.4 CLI 需要具备的功能

CLI 作为 HTTP API 的**纯客户端映射层**，不承载业务逻辑，但需在"可被 AI 调用"与"可被人工使用"两个维度上提供完整能力。以下功能**全部由 cliframe 框架内置**，接入方无需自行实现：

| **能力维度**      | **功能点**                     | **说明**                                                        |
| ------------- | --------------------------- | ------------------------------------------------------------- |
| **命令发现**      | 分层 `--help`                 | 全局 → Group → Action 三级探索，Agent 无需预设命令列表                       |
|               | `describe <group> <action>` | 输出完整参数 Schema、示例、返回值结构，供 Agent 做 Tool Description             |
| **配置驱动生成**    | 加载 `cli_config.json`        | 声明式决定哪些 API 暴露为 CLI 命令                                        |
|               | 加载 `swagger.json`           | 自动补全参数类型、必填项、Summary，校验 path/method 一致性                       |
|               | 动态构建 Cobra 命令树              | 启动时根据配置 + Swagger 零代码生成命令                                     |
| **HTTP 请求构造** | 位置参数映射 Path                 | 按 Swagger `{param}` 顺序填充 URL 路径                               |
|               | Flags 映射 Query / Body       | `--key value` → Query；`--body '{...}'` / `--body-file` → Body |
|               | **扁平化旗标**                   | object body 自动展开为 `--<property>` 旗标，Agent 逐字段传参，框架自动组装 JSON   |
|               | 文件上传                        | formData 中 `type: file` 的字段生成可重复 `--file` 旗标，multipart 上传     |
|               | 二进制文件下载                     | 响应写入临时文件，输出 `file` + `content_type`                           |
| **统一输出契约**    | JSON-RPC 2.0 格式             | 成功/错误均结构化，禁止 Stringified JSON，便于 Agent 解析                     |
|               | 错误码体系                       | 区分解析错误、参数错误、后端非 2xx、文件保存失败等                                   |
| **鉴权与凭证**     | JWT Token 认证                | 通过 `auth login` 命令保存 token，请求时注入 `PRIVATE-TOKEN` 头            |
|               | Token 持久化                   | 优先系统密钥环（go-keyring），可 `--insecure-storage` 降级到文件              |
|               | 按需鉴权                        | 每个 resource 可声明 `auth_required`，仅鉴权命令才校验 token                |
|               | 用户名自动注入                     | 从 JWT 解析 username，按配置注入到 body / query / header                |
|               | 运行时 Token 覆盖                | `--token` 旗标优先于持久化 token，适合 CI/CD 临时注入                        |
|               | 日志脱敏                        | Token 禁止输出到日志                                                 |
| **自动升级**      | 静默后台检查                      | 基于 mtime 比对，异步检测，不阻塞主命令                                       |
|               | 原子替换                        | 下载后替换二进制，成功后 `os.Exit(0)`                                     |
| **可观测性**      | `--debug` 全局 flag           | 输出请求 URL、Method、Header（脱敏后）、Body                              |
|               | 超时控制                        | 默认 60s，multipart 上传 120s                                      |
| **日志输出规范**    | stdout / stderr / 文件分流      | 结果、诊断、落盘内容严格分流，见下文                                            |

#### 1.4.1 日志输出规范（stdout / stderr / 文件）

CLI 被 AI Agent 与脚本调用时，**stdout 是唯一的机器可解析通道**，任何杂散输出都会导致调用方解析失败。cliframe 严格执行三类输出分流：

| **输出通道**         | **内容**                                                                                                              | **规则**                                                                                         |
| ---------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **标准输出（stdout）** | ① 命令执行结果：JSON-RPC 2.0 结构（成功/错误均如此）<br>② `--help` / `describe` 的帮助与契约文本                                              | 这是**唯一**允许输出业务结果的地方。stdout 中**禁止**混入日志、告警、升级提示、进度条等任何非契约内容，保证调用方 `json.Unmarshal(stdout)` 必然成功 |
| **标准错误（stderr）** | ① `--debug` 调试日志（请求 URL、Method、脱敏后的 Header、Body）<br>② 自动升级提示、重试告警等人类可读诊断信息<br>③ 致命的启动错误（配置缺失、swagger 校验失败）          | 只面向人工排查，Agent 不解析 stderr                                                                       |
| **文件**           | ① 二进制下载内容：写入临时文件，stdout 只输出 `file` 路径 + `content_type`<br>② Token 持久化：系统密钥环（go-keyring），降级时 `--insecure-storage` 落盘 | 大体积/二进制内容**绝不**直接写 stdout；敏感凭证落盘必须脱敏且禁止出现在任何日志中                                                |

**核心原则：结果走 stdout，诊断走 stderr，大内容走文件。三者不可混用。**

### 1.5 代码仓归档

CLI 代码仓的组织遵循**就近原则**，根据与后端平台的耦合程度选择归档策略：

- **与平台代码仓合一**：CLI 与后端服务强耦合时（如共享生成逻辑、共用数据模型、同版本迭代），建议将 CLI 作为平台仓库的 `cmd/cli/` 子目录存在，保持前后端版本同步，减少跨仓协同成本。
- **独立统一代码仓**：CLI 作为多平台通用客户端、或需独立发版升级时，使用独立仓库。

---

## 二、命令结构

### 2.1 命令格式

```bash
<cli-name> [global flags] <group> <action> [path args] [flags]
​
```

- **`<cli-name>`**：工具名，例如 `myapi-cli`。
- **`<group>`**：业务领域，例如 `user`、`order`、`task`。
- **`<action>`**：对资源执行的操作，例如 `list`、`get`、`create`、`update`、`delete`。
- **`[path args]`**：URL 路径参数，按 Swagger 中 `{param}` 顺序作为位置参数。
- **`[flags]`**：Query 参数、Body 参数或全局选项。

### 2.2 全局命令

| **命令**                                 | **作用**               |
| -------------------------------------- | -------------------- |
| `<cli-name> --help`                    | 列出所有 group           |
| `<cli-name> <group> --help`            | 列出该 group 下所有 action |
| `<cli-name> describe <group> <action>` | 输出该命令的完整语义契约         |

### 2.3 参数映射规则

| **CLI 元素**              | **HTTP 映射**                               |
| ----------------------- | ----------------------------------------- |
| 位置参数`<id>`              | 替换 URL 路径中的`{id}`占位符，按 Swagger 参数顺序填充     |
| `--<name> value`        | URL query 参数；数组类型可多次传入                    |
| `--body '{...}'`        | JSON 请求体，`Content-Type: application/json` |
| `--body-file path.json` | 从文件读取请求体，优先级高于`--body`                    |
| `--<property>`（扁平化）     | object body 的属性自动展开为旗标，`--body` 存在时忽略     |
| `--server URL`          | 覆盖默认服务器地址                                 |
| `--token TOKEN`         | 设置 `PRIVATE-TOKEN` 请求头                    |
| `--output json\|text`   | 输出格式：json（JSON-RPC，默认）或 text（纯文本）         |

### 2.4 扁平化旗标（核心特性）

**为什么需要扁平化？** HTTP API 的请求体是 JSON object，但 CLI 的参数通过命令行旗标传递。这两者之间存在天然的结构差异：

| **HTTP 侧**                                          | **CLI 侧**                               |
| --------------------------------------------------- | --------------------------------------- |
| `POST /api/v1/env`                                  | `mycli env create`                      |
| Body: `{"name":"test","type":"kvm","enabled":true}` | `--name test --type kvm --enabled true` |

如果没有扁平化，Agent 需要手动构造 JSON 字符串作为 `--body` 参数，这不仅增加了出错概率，也让命令难以阅读和调试。扁平化将 JSON object 的每个属性自动展开为独立的 CLI 旗标，Agent 只需按字段名逐值传递，框架在运行时自动组装为 JSON body。

**使用方式：**

```bash
# 扁平旗标写法（推荐）—— 逐字段传参，框架自动组装 JSON body
mycli env create --name test --type kvm --enabled true

# 等价的整体 body 写法 —— 手动构造 JSON
mycli env create --body '{"name":"test","type":"kvm","enabled":true}'

# --body 存在时扁平旗标被忽略（--body 优先级更高）
mycli env create --name ignored --body '{"name":"test"}'  # 实际发送 name=test
​
```

**自动展开规则：** swagger 中 body 参数的 `properties` 会被逐一定义为 CLI flag，框架在命令构建时自动完成展开，无需手动声明。

**类型转换规则：**

| **Swagger 类型**                | **CLI 旗标传参方式** | **示例**                        |
| ----------------------------- | -------------- | ----------------------------- |
| `string`                      | 直接传值           | `--name test`                 |
| `integer`                     | 自动 ParseInt    | `--count 42`                  |
| `number`                      | 自动 ParseFloat  | `--ratio 3.14`                |
| `boolean`                     | 自动 ParseBool   | `--enabled true`              |
| `array(string)`               | 可重复旗标          | `--receivers a --receivers b` |
| `array(object)` / 嵌套 `object` | JSON 字符串       | `--extra '{"k":"v"}'`         |

> **AI Agent 使用建议**：通过 `describe` 获取参数的 `properties` 后，优先使用扁平旗标逐字段传参，避免手动构造 JSON body。

### 2.5 文件上传

formData 参数中 `type: file` 的字段生成可重复的 `--file` 旗标：

```bash
mycli build upload --job_id 123 --file src/A.java --file src/B.java
​
```

上传时自动附带 `path` 表单值携带归一化后的相对路径。文件字段名必须固定为 `file`（启动时校验）。

---

## 三、配置规范（cli_config.json）

### 3.1 配置文件结构

```json
{
  "version": "1.0",
  "defaults": {
    "server": "http://localhost:8080",
    "output": "json",
    "timeout": 30
  },
  "groups": {
    "<group_name>": {
      "description": "<group_description>",
      "resources": [
        {
          "http": {
            "path": "/api/v1/...",
            "method": "GET|POST|PUT|DELETE|PATCH"
          },
          "cli": {
            "action": "<action_name>",
            "description": "<命令描述>",
            "example": "<使用示例>"
          }
        }
      ]
    }
  }
}
​
```

### 3.2 必填与可选字段

| **配置位置**        | **字段**                     | **必填** | **说明**                            |
| --------------- | -------------------------- | ------ | --------------------------------- |
| defaults        | server                     | ❌      | 默认服务器地址                           |
| defaults        | output                     | ❌      | 默认输出格式（json/text）                 |
| defaults        | timeout                    | ❌      | 默认超时秒数                            |
| groups.\<group> | description                | ❌      | 组描述                               |
| resources[]     | http.path                  | ✅      | API 路径，须与 swagger 一致              |
| resources[]     | http.method                | ✅      | HTTP 方法                           |
| resources[]     | http.server                | ❌      | 该 resource 专属服务器地址                |
| resources[]     | http.auth_required         | ❌      | 是否要求认证 token                      |
| resources[]     | http.username_inject       | ❌      | 自动注入 username 到 body/param/header |
| resources[]     | http.default_body_fields   | ❌      | body 字段默认值（不覆盖用户传入）               |
| resources[]     | http.default_param_fields  | ❌      | query 参数默认值                       |
| resources[]     | http.default_header_fields | ❌      | header 默认值                        |
| resources[]     | cli.action                 | ✅      | CLI 动作名，同一 group 内唯一              |
| resources[]     | cli.description            | ❌      | 命令描述（缺省从 swagger summary 补全）      |
| resources[]     | cli.example                | ❌      | 使用示例                              |
| resources[]     | params                     | ❌      | 外部服务 API 的内联参数（跳过 swagger 校验）     |
| resources[]     | output                     | ❌      | 内联输出 schema（swagger 未声明时回退使用）     |

### 3.3 外部服务 API

对于不在 swagger.json 中定义的外部服务 API，可通过内联 `params` 声明参数，框架会跳过 swagger 校验：

```json
{
  "http": { "path": "/api/v2/external", "method": "GET", "server": "http://ext-server.com" },
  "cli":  { "action": "query" },
  "params": [
    { "name": "product", "type": "string", "in": "query", "required": true, "description": "产品名" }
  ]
}
​
```

### 3.4 配置校验

启动时必须执行校验：

- 所有配置中的 `path + method` 必须在 `swagger.json` 中存在（内联 `params` 的外部 API 除外）。
- 不存在则立即报错退出，提示缺失的 path 与 method。

---

## 四、鉴权规范

### 4.1 设计原则

CLI **不维护自己的用户体系**，鉴权完全透传后端已有的鉴权机制。CLI 的职责是：

1. 管理用户 token 的持久化存储（系统密钥环或文件）
2. 在请求时将 token 注入 `PRIVATE-TOKEN` HTTP 头
3. 对声明了 `auth_required` 的命令校验 token 有效性
4. 从 JWT token 中解析 username 并按配置自动注入到请求的指定位置

### 4.2 认证方式

CLI 使用 **JWT Token** 认证，token 由后端签发，CLI 仅负责存储和透传。

| **环节**          | **实现方式**                                                                                                          |
| --------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Token 获取**    | 用户通过后端登录获取 JWT token，再通过 `auth login` 命令保存到 CLI                                                                   |
| **Token 存储**    | 默认存入系统密钥环（Windows Credential Manager / macOS keychain / Linux Secret Service）；`--insecure-storage` 降级到文件（权限 0600） |
| **Token 加载**    | 启动时自动从密钥环加载；`--token` 旗标可临时覆盖（优先级最高）                                                                              |
| **Token 注入**    | 请求时注入 `PRIVATE-TOKEN: <token>` HTTP 头                                                                             |
| **Token 校验**    | 对 `auth_required: true` 的命令，校验 token 非空且 JWT 签名有效                                                                 |
| **Username 注入** | 从 JWT claims 解析 username，按 `username_inject` 配置注入到 body / query / header                                          |

### 4.3 auth 命令

```bash
# 登录：保存 token 到系统密钥环
<cli-name> auth login --token <your-jwt-token>

# 登录：保存 token 到文件（不依赖系统密钥环，适合 CI 环境）
<cli-name> auth login --token <your-jwt-token> --insecure-storage

# 查看认证状态
<cli-name> auth status
​
```

**login 命令行为：**

- 接收 `--token` 旗标，传入 JWT token。
- 先校验 token 格式有效性，无效则返回 `invalid token` 错误。
- 默认存入系统密钥环（service name = `<cli-name>-cli`，user = `default`）。
- `--insecure-storage` 旗标降级为文件存储（JSON 格式 `{"<cli-name>":"<token>"}`，权限 0600）。

**status 命令行为：**

- 从默认后端（先文件后密钥环）检查 token 是否存在。
- 已认证输出 `Authenticated`；未认证输出提示运行 `auth login`。

### 4.4 运行时 Token 解析优先级

```
1. --token 旗标        (最高优先级，适合 CI/CD 临时注入)
2. 持久化 token         (auth login 保存的 token)
   2a. 遗留文件 (向后兼容)
   2b. 系统密钥环
3. 空                  (无 token，鉴权命令将拒绝执行)
​
```

### 4.5 按需鉴权与用户名注入

并非所有命令都需要鉴权。通过 `cli_config.json` 中 resource 级别的 `auth_required` 字段控制：

```json
{
  "http": {
    "path": "/api/v2/config/branchs",
    "method": "POST",
    "server": "http://goldentower.inhuawei.com",
    "auth_required": true,
    "username_inject": {
      "field": "userId",
      "in": "body"
    }
  }
}
​
```

**注入示例：**

| **`username_inject.in`** | **`username_inject.field`** | **效果**                                           |
| ------------------------ | --------------------------- | ------------------------------------------------ |
| `body`                   | `userId`                    | body JSON 中自动添加 `"userId": "zhangsan"`           |
| `body`                   | `data.user`                 | body JSON 中自动创建嵌套 `"data": {"user": "zhangsan"}` |
| `param`                  | `author`                    | query 参数添加 `?author=zhangsan`（用户未传时）             |
| `header`                 | `X-User`                    | HTTP header 添加 `X-User: zhangsan`                |

### 4.6 安全要求

- 生产环境建议通过 `--token` 旗标或 `auth login` 交互式注入凭证，禁止将明文 token 提交到代码仓库。
- 凭证信息**禁止**出现在日志输出中。
- 文件存储降级模式写入权限 `0600`，仅限当前用户可读。

---

## 五、输出格式

### 5.1 JSON-RPC 2.0（默认）

**成功响应：**

```json
{
  "jsonrpc": "2.0",
  "result": { "id": "123", "name": "example" },
  "id": "req-001"
}
​
```

**错误响应（后端返回 JSON）：**

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32000,
    "message": "Bad Request",
    "data": { "error": "名称已存在", "code": 10001 }
  },
  "id": "req-002"
}
​
```

**错误响应（后端返回纯文本）：**

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32000,
    "message": "Bad Request",
    "data": "名称已存在"
  },
  "id": "req-002"
}
​
```

> `data` 为原生 JSON 对象，非转义字符串，AI 可直接访问 `data.error`。

### 5.2 Text 格式

```bash
mycli env list --output text
​
```

成功时输出缩进 JSON，错误时输出 `error: <message>`。

### 5.3 二进制响应

非 JSON/Text 的响应（如 zip 文件）自动保存到临时目录，返回文件路径：

```json
{
  "jsonrpc": "2.0",
  "result": { "file": "/tmp/mycli-log-req-abc123.zip", "content_type": "application/zip" },
  "id": "req-abc123"
}
​
```

### 5.4 错误码

| **码值**   | **含义**           |
| -------- | ---------------- |
| `-32700` | Parse Error      |
| `-32600` | Invalid Request  |
| `-32601` | Method Not Found |
| `-32602` | Invalid Params   |
| `-32603` | Internal Error   |
| `-32000` | 后端非 2xx 响应       |
| `-32001` | 二进制文件保存失败        |

---

## 六、自动升级机制

### 6.1 设计原则

CLI 内置**静默自动升级**能力，用户无需手动检查和安装新版本。升级流程在后台异步执行，不阻塞命令正常运行。

### 6.2 版本判定策略

采用**文件修改时间（mtime）** 比对，而非语义版本号：

| **维度**   | **说明**                                                              |
| -------- | ------------------------------------------------------------------- |
| 本地 mtime | 取当前可执行文件的 `os.Stat().ModTime()`，单位毫秒                                |
| 远端 mtime | 请求升级服务器 `?<op=info>` 获取最新二进制的 mtime                                 |
| 判定规则     | `localMtime >= remoteMtime` → 无需升级；`localMtime < remoteMtime` → 需升级 |

### 6.3 升级流程

```
CLI 启动
  ├── 主流程：同步执行用户命令
  └── 后台协程：异步检查升级
        ├── 1. 检查 DisableUpgrade 标志，为 true 则跳过
        ├── 2. 获取本地二进制 mtime
        ├── 3. 请求远端 mtime (GET <upgradeURL>?op=info)
        ├── 4. 比对 mtime，无需升级则结束
        ├── 5. 下载新版本二进制 (GET <upgradeURL>)
        ├── 6. 使用 go-update 原子替换当前可执行文件
        ├── 7. 升级成功 → os.Exit(0)（进程退出，下次启动即新版本）
        └── 8. 升级失败 → 最多重试 3 次，退避间隔递增（1s, 2s, 3s）
​
```

### 6.4 服务器地址优先级

1. `--server` 旗标（最高）
2. `http.server`（resource 级别专属服务器）
3. `defaults.server`（cli_config.json 全局默认）
4. `Options.DefaultHost()` 函数返回值（最低）

---

## 七、mcp 标签

swagger 描述中可使用 `mcp:"..."` 标签控制 CLI 行为：

| **标签值**                  | **效果**                                    |
| ------------------------ | ----------------------------------------- |
| `mcp:"-"` 或 `mcp:"omit"` | 该参数不对 CLI 暴露（不生成旗标、describe 中隐藏）          |
| `mcp:"required"`         | 标记为必填（仅描述性，实际必填由 swagger `required` 字段决定） |
| 无标签                      | 正常暴露                                      |

标签会被自动清理，不会出现在 CLI 帮助和 describe 输出中。

---

## 八、AI Agent 探索路径

Agent 应遵循以下路径：

```
<cli-name> --help                        → 查看所有 group
<cli-name> <group> --help               → 查看该 group 下所有 action
<cli-name> describe <group> <action>    → 获取完整参数与输出 schema
<cli-name> <group> <action> [args] [flags] → 执行命令并解析 JSON-RPC 输出
​
```

### 完整交互示例

```bash
# 第一层：全局帮助 —— 发现所有 group
$ mycli -h
Available Commands:
  auth         Authentication management
  env          环境管理
  build        构建管理

# 第二层：Group 帮助 —— 发现可用 action
$ mycli env -h
Available Commands:
  list       获取环境列表
  get        获取环境详情
  create     创建环境
  update     更新环境
  delete     删除环境

# 第三层：describe —— 获取完整语义契约（纯本地，不发起网络请求）
$ mycli describe env create
{
  "command": "env create",
  "description": "创建新环境",
  "example": "mycli env create --name test",
  "http": { "method": "POST", "path": "/api/v1/env" },
  "parameters": [
    {
      "name": "body",
      "type": "object",
      "in": "body",
      "required": true,
      "description": "环境参数",
      "properties": {
        "name": { "type": "string", "required": true, "description": "环境名称" },
        "type": { "type": "string", "description": "环境类型" }
      },
      "flat_flags_note": "each property can be passed as a flat CLI flag (e.g. --<property> <value>); flat flags are ignored when --body/--body-file is set"
    }
  ],
  "output": {
    "success": {
      "type": "object",
      "properties": {
        "env_id": { "type": "string", "description": "环境ID" }
      }
    }
  }
}

# 第四层：执行 —— body 为 object 时优先使用扁平旗标
$ mycli env create --name test-env-01 --type kvm
{"jsonrpc":"2.0","result":{"env_id":"env_abc123","status":"creating"},"id":"req-001"}

# 错误恢复 —— error.data 为原生 JSON 对象，Agent 直接访问 data.error 提取错误信息
$ mycli env create --name test-env-01 --type kvm
{"jsonrpc":"2.0","error":{"code":-32000,"message":"Bad Request","data":{"error":"环境名称 test-env-01 已存在","code":10001}},"id":"req-002"}
# Agent 从 data.error 获取"环境名称已存在"，修改名称后重试
$ mycli env create --name test-env-02 --type kvm
{"jsonrpc":"2.0","result":{"env_id":"env_abc124"},"id":"req-003"}
​
```

这个示例展示了 CLI 的目标形态：Agent 从零认知开始，通过 `help` → `describe` 逐步建立对接口的理解，执行后通过 JSON-RPC 原生 JSON 输出直接解析结果和错误，全程无需人工干预。

---

# 第二部分：接入指南

## 九、为新代码仓生成 CLI 指南

本章节面向需要为**其他 HTTP API 代码仓**生成 AI 友好 CLI 的开发者。基于 cliframe 框架，只需编写薄适配层 + 配置文件，即可零业务代码生成完整 CLI。

### Step 0：确保后端 API 有 Swagger 注释

CLI 的前提条件是存在一份有效的 `swagger.json`（OpenAPI 2.0）。以 Gin + swag 为例：

```bash
# 安装 swag
go install github.com/swaggo/swag/cmd/swag@latest

# 在后端服务目录执行
swag init

# 验证输出包含目标接口
cat docs/swagger.json | grep -A2 "your-api-path"
​
```

### Step 1：添加 cliframe 依赖

```bash
go get codehub-y.huawei.com/pineapple/tool/cliframe
​
```

### Step 2：准备配置文件和 swagger

```bash
mkdir -p internal/cli/docs
cp docs/swagger.json internal/cli/docs/swagger.json
​
```

编写 `internal/cli/cli_config.json`，只填最小必填字段：

```json
{
  "version": "1.0",
  "defaults": {
    "server": "http://localhost:8080"
  },
  "groups": {
    "user": {
      "description": "用户管理",
      "resources": [
        {
          "http": { "path": "/api/v1/users", "method": "GET" },
          "cli": { "action": "list" }
        },
        {
          "http": { "path": "/api/v1/users", "method": "POST" },
          "cli": { "action": "create", "example": "myapi-cli user create --name alice" }
        }
      ]
    }
  }
}
​
```

### Step 3：编写适配层入口

创建 `cmd/cli/main.go`：

```go
package main

import (
    _ "embed"
    "myapi/internal/cli"
)

func main() {
    cli.Run()
}
​
```

创建 `internal/cli/cli.go`，编写薄适配层。**最简接入（零配置）**：

```go
package cli

import (
    _ "embed"
    "codehub-y.huawei.com/pineapple/tool/cliframe"
)

//go:embed cli_config.json
var configData []byte

//go:embed docs/swagger.json
var swaggerData []byte

func Run() {
    cliframe.Run(&cliframe.Options{
        ConfigData:   configData,
        SwaggerData:  swaggerData,
        BuildTime:    "2026-10-13",
        CommitID:     "abc123",
        RootCmdName:  "myapi-cli",
        RootCmdShort: "My API CLI for AI Agent",
        DefaultHost:  func() string { return "https://my-server.com" },
    })
}
​
```

**自定义 JWT 解析**（如项目使用不同 secret 或不同 JWT 库）：

```go
func Run() {
    cliframe.Run(&cliframe.Options{
        ConfigData:     configData,
        SwaggerData:    swaggerData,
        TokenParser:    &myTokenParser{},      // 实现 cliframe.TokenParser 接口
        RootCmdName:    "myapi-cli",
        DefaultHost:    func() string { return "https://my-server.com" },
        UpgradeURL:     "http://my-artifactory/myapi-cli",
        DisableUpgrade: false,
        KeyringService: "myapi-cli-keyring",
    })
}
​
```

> HTTPClient 和 Logger 由框架内部管理，不对外暴露。TokenParser 是唯一可注入的依赖。

### Step 4：编译验证

```bash
go build -o myapi-cli ./cmd/cli

# 验证三级帮助
./myapi-cli --help
./myapi-cli user --help
./myapi-cli user create --help

# 验证 describe 语义契约
./myapi-cli describe user create

# 验证扁平旗标
./myapi-cli user create --name alice --role admin

# 验证命令执行
./myapi-cli user list
​
```

### Step 5：流水线构建

CLI 的构建发布通过流水线完成，需具备以下能力：

| **功能点**        | **说明**                                                     |
| -------------- | ---------------------------------------------------------- |
| **跨平台交叉编译**    | `GOOS=linux` / `GOOS=windows` 分别产出二进制，`CGO_ENABLED=0` 静态编译 |
| **按分支决定发布类型**  | master → gray/product，develop → hlt，其他分支跳过                 |
| **产物上传制品库**    | 构建完成后上传双产物到制品服务，供 CLI 自动升级下载                               |
| **Swagger 生成** | 流水线中先 `swag init` 再 `cp docs/swagger.json` 到 CLI embed 目录  |
| **ldflags 注入** | 编译时注入 BuildTime、CommitID、发布类型等变量                           |
| **测试二进制禁用升级**  | 供 UT 使用的二进制通过 ldflags 注入 `DisableUpgrade=true`             |

流水线示例：

```yaml
- name: build_cli
  targets:
    - command: |
          go mod tidy
          export CGO_ENABLED=0 GOARCH=amd64
          # 1. 生成 swagger 并复制到 CLI embed 目录
          GOFLAGS='-tags=swag' swag init
          mkdir -p internal/cli/docs && cp docs/swagger.json internal/cli/docs/swagger.json

          # 2. 跨平台编译
          go build -ldflags "-X 'main.BuildTime=$(date)'" -o myapi-cli     cmd/cli/main.go
          GOOS=windows go build -ldflags "-X 'main.BuildTime=$(date)'" -o myapi-cli.exe cmd/cli/main.go

          # 3. 上传制品库
          curl --retry 3 -F file=@myapi-cli     http://<artifact-host>/myapi-arti/
          curl --retry 3 -F file=@myapi-cli.exe http://<artifact-host>/myapi-arti/
​
```

### Step 6：UT 注意事项

CLI 的 UT 采用**编译真实二进制 + 黑盒执行**的场景级测试模式：

| **注意事项**         | **说明**                                                                  |
| ---------------- | ----------------------------------------------------------------------- |
| **先构建二进制再测试**    | 测试通过 `exec.Command` 执行真实编译产物，跑 UT 前必须先 `go build`                       |
| **测试二进制禁用自动升级**  | 构建测试用二进制时注入 `DisableUpgrade=true`，避免升级协程替换二进制                           |
| **stdout 纯净性断言** | 关键断言是对 stdout 直接 `json.Unmarshal` 必须成功——验证 stdout 不混入日志                 |
| **分层探索覆盖**       | 必须覆盖三级帮助链路：全局 `-h` → `<group> -h` → `<group> <action> -h` 以及 `describe` |

### 新增 CLI 命令

后续为已有 CLI 新增命令只需 5 步：

1. **实现 API Handler** 并注册路由
2. **运行 `swag init`** 生成 swagger.json
3. **同步 swagger.json** 到 CLI 的 `docs/` 目录
4. **在 `cli_config.json` 中添加 resource 配置**（仅需 `http.path`、`http.method`、`cli.action`）
5. **编译验证**：`go build && ./mycli <group> <action> --help`

---

## 十、cliframe 框架接口参考

### Options

```go
type Options struct {
    TokenParser    TokenParser      // JWT 解析器，缺省 NewDefaultTokenParser("pipeline-x-claim")
    BuildTime      string           // 编译时间
    CommitID       string           // 编译 commit
    RootCmdName    string           // 根命令名，默认 "pipeline-x"
    RootCmdShort   string           // 根命令 Short 描述
    RootCmdLong    string           // 根命令 Long 描述（缺省自动生成）
    ConfigData     []byte           // cli_config.json 内容
    SwaggerData    []byte           // swagger.json 内容
    DefaultHost    func() string    // 默认服务器地址函数
    UpgradeURL     string           // 自动升级基础 URL
    UpgradeFileName string          // 升级文件名（缺省用 RootCmdName）
    DisableUpgrade bool             // 禁用自动升级
    KeyringService string           // OS keyring 服务名（缺省 <RootCmdName>-cli）
    TokenFilePath  string           // 旧版 token 文件路径（缺省 ~/.<RootCmdName>）
}
​
```

> HTTPClient 和 Logger 由框架内部管理（基于 req/v3 + zap），不对外暴露注入。

### TokenParser 接口（唯一可注入点）

```go
type TokenParser interface {
    Parse(token string) (*Claims, error)
    Generate(username string) (string, error)
}

type Claims struct {
    Username string
}
​
```

### 默认实现

| **函数**                                 | **说明**                           |
| -------------------------------------- | -------------------------------- |
| `NewDefaultHTTPClient()`               | 基于 imroc/req/v3，60s 超时，跳过 TLS 验证 |
| `NewDefaultTokenParser(secret string)` | 基于 dgrijalva/jwt-go，HS256 签名     |
| `NewDefaultLogger()`                   | 基于 go.uber.org/zap，输出到 stderr    |

### 配置加载函数

| **函数**                                                 | **说明**           |
| ------------------------------------------------------ | ---------------- |
| `LoadConfig(data []byte) (*Config, error)`             | 从 JSON 字节加载配置    |
| `LoadConfigFromFile(path string) (*Config, error)`     | 从文件加载配置          |
| `ParseSwagger(data []byte) (*SwaggerSpec, error)`      | 解析 swagger.json  |
| `ValidateConfig(cfg *Config, spec *SwaggerSpec) error` | 校验配置             |
| `AutoCompleteConfig(cfg *Config, spec *SwaggerSpec)`   | 从 swagger 自动补全描述 |

---

# 总结

1. **先 Swagger 后 CLI**：CLI 是 API 的自动映射层，必须保证 Swagger 文档准确、完整。
2. **配置最小化**：只暴露需要的 API，必填字段仅 `path`、`method`、`action`。
3. **扁平化旗标**：object body 自动展开为 CLI 旗标，Agent 逐字段传参，无需构造 JSON。
4. **统一输出**：JSON-RPC 2.0，避免 Stringified JSON。
5. **安全鉴权**：默认密钥环，可 `--insecure-storage` 调试，日志中 mask token。
6. **AI 可探索**：`help` + `describe` 让 Agent 能够自主发现并调用接口。
7. **静默自动升级**：后台异步检查 mtime 并原子替换二进制，CI/开发环境可通过 ldflags 禁用。
8. **零业务代码**：基于 cliframe 框架，薄适配层 + 配置文件即可生成完整 CLI。
