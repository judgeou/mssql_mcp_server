# SQL Server Node.js Agent CLI 开发计划

> 这份文档应当可以被直接复制到一个新的空项目，作为开发 agent 的执行计划。
> 目标项目不是 MCP Server，而是一个 **面向 agent 调用的 Microsoft SQL Server 命令行工具**。

## 0. 项目定义

要开发的工具是一个 **SQL Server CLI for Agents**。

建议暂定：

- 项目类型：Node.js CLI
- 语言：TypeScript
- 目标数据库：Microsoft SQL Server / Azure SQL Database
- 主要用户：AI agent、自动化脚本、开发者本地调试
- 默认命令名：`sqlserver-agent`
- npm package 占位名：`sqlserver-agent-cli`
- 默认协议：stdout 输出结构化 JSON，stderr 输出日志
- 默认安全模式：只读查询

这个 CLI 的核心职责：

1. 连接 SQL Server。
2. 检查连接状态。
3. 列出数据库 schema。
4. 描述表结构。
5. 执行 SQL 查询。
6. 用 agent 友好的结构化格式返回结果。
7. 在默认情况下阻止高风险写操作。

首版最重要的目标不是功能多，而是：

- 输出协议稳定。
- 错误协议稳定。
- 安全默认值正确。
- agent 可以可靠解析。
- 可以在空项目中从零实现、测试、发布。

## 1. 背景与目标

目标是构建一个 **Node.js SQL Server CLI 程序给 agent 调用**，不是 MCP Server。

这个 CLI 应该像一个本地 RPC 工具：

- agent 通过 shell 调用命令。
- CLI 连接 Microsoft SQL Server 或 Azure SQL Database。
- CLI 执行 schema inspection、ping、query 等操作。
- CLI 在 `stdout` 输出机器可解析结果。
- CLI 在 `stderr` 输出日志、debug、warning。
- CLI 通过 exit code 表达成功、参数错误、连接错误、权限拒绝、超时等状态。

核心设计原则：

1. **默认面向 agent，不是面向人。**
2. **stdout 必须保持纯数据，不能混入日志。**
3. **默认返回稳定 JSON envelope。**
4. **大结果集支持 JSONL 流式输出。**
5. **默认限制行数、结果大小和执行时间。**
6. **默认安全：只读优先，写操作必须显式开启。**

## 2. 技术选择

推荐使用：

- Runtime: Node.js LTS
- Language: TypeScript
- CLI framework: `commander` 或 `yargs`
- SQL Server client: `mssql`，底层使用 `tedious`
- Output validation: `zod` 或项目内轻量 schema
- Test runner: `vitest` 或 `node:test`
- Lint/format: `eslint` + `prettier`
- Package manager: `npm`、`pnpm` 或 `yarn` 均可；如果没有既定偏好，使用 `npm` 即可

选择 Node.js/TypeScript 的原因：

- MCP/agent 工具生态中 Node.js CLI 分发体验好。
- SQL Server 有成熟异步客户端。
- 冷启动通常比 `uvx + Python` 更轻。
- TypeScript 有利于稳定 CLI 输出协议。
- 对 agent 来说，独立 CLI 比 MCP server 更容易组合、调试和审计。

### 2.1 空项目初始化要求

如果是在一个新的空目录中开发，先创建标准 Node.js CLI 项目。

必须包含：

```text
package.json
tsconfig.json
src/cli.ts
src/index.ts
tests/
README.md
```

`package.json` 至少应包含：

```json
{
  "name": "sqlserver-agent-cli",
  "version": "0.1.0",
  "type": "module",
  "bin": {
    "sqlserver-agent": "./dist/cli.js"
  },
  "scripts": {
    "build": "tsc",
    "test": "vitest run",
    "lint": "eslint .",
    "typecheck": "tsc --noEmit",
    "start": "node ./dist/cli.js"
  }
}
```

首版依赖建议：

```bash
npm install commander mssql zod
npm install --save-dev typescript tsx vitest eslint prettier @types/node
```

如果选择 `yargs` 替代 `commander`，只替换 CLI framework，不要改变输出协议。

CLI entry `src/cli.ts` 必须包含 Node shebang：

```ts
#!/usr/bin/env node
```

构建产物 `dist/cli.js` 发布前必须保留可执行入口。

## 3. 非目标

本阶段不要实现：

- MCP server。
- Web server。
- 多租户权限系统。
- 长生命周期连接池 daemon。
- 自然语言总结结果。
- 默认 Markdown/CSV 输出。
- 面向 MySQL/PostgreSQL/SQLite 的通用数据库抽象。

可以保留扩展点，但不要让首版复杂化。

## 4. CLI 命令设计

建议命令名使用 `sqlserver-agent`。

如果实现者希望使用更短名称，可以在 `package.json` 的 `bin` 中额外提供别名，例如 `ssa`，但文档和测试以 `sqlserver-agent` 为准。

### 4.1 基础命令

```bash
sqlserver-agent ping
sqlserver-agent schema list
sqlserver-agent schema describe --table dbo.users
sqlserver-agent query --sql "select top 10 * from dbo.users"
sqlserver-agent query --file query.sql
sqlserver-agent query --sql "select * from dbo.users where id = @id" --params params.json
```

### 4.2 通用选项

```bash
--format json          # 默认，返回单个 JSON envelope
--format jsonl         # 大结果集流式输出
--format json-objects  # debug/可读模式，每行数据带列名
--format csv           # 可选导出格式，不作为 agent 默认协议
--limit 100            # 默认最大返回行数
--timeout-ms 5000      # 默认查询超时
--max-bytes 1048576    # 默认最大 stdout 数据量
--readonly             # 只读模式，建议默认开启
--allow-write          # 显式允许写操作
--verbose              # 详细日志输出到 stderr
```

### 4.3 配置来源

优先级建议：

1. CLI flags
2. 环境变量
3. 配置文件

环境变量示例：

```bash
SQLSERVER_AGENT_SERVER=localhost
SQLSERVER_AGENT_DATABASE=mydb
SQLSERVER_AGENT_USER=myuser
SQLSERVER_AGENT_PASSWORD=mypassword
SQLSERVER_AGENT_PORT=1433
SQLSERVER_AGENT_ENCRYPT=true
SQLSERVER_AGENT_TRUST_SERVER_CERTIFICATE=false
```

不要在 stdout 或普通错误信息中泄露密码、连接串 token。

### 4.4 SQL Server 连接要求

首版至少支持 SQL Server 用户名密码认证：

```bash
SQLSERVER_AGENT_SERVER=localhost
SQLSERVER_AGENT_DATABASE=mydb
SQLSERVER_AGENT_USER=sa
SQLSERVER_AGENT_PASSWORD=your-password
SQLSERVER_AGENT_PORT=1433
```

连接配置应映射到 Node.js `mssql` 包的 config：

```ts
{
  server: process.env.SQLSERVER_AGENT_SERVER,
  database: process.env.SQLSERVER_AGENT_DATABASE,
  user: process.env.SQLSERVER_AGENT_USER,
  password: process.env.SQLSERVER_AGENT_PASSWORD,
  port: Number(process.env.SQLSERVER_AGENT_PORT ?? 1433),
  options: {
    encrypt: process.env.SQLSERVER_AGENT_ENCRYPT === "true",
    trustServerCertificate: process.env.SQLSERVER_AGENT_TRUST_SERVER_CERTIFICATE === "true"
  }
}
```

Azure SQL Database 通常需要：

```bash
SQLSERVER_AGENT_ENCRYPT=true
SQLSERVER_AGENT_TRUST_SERVER_CERTIFICATE=false
```

本地开发 SQL Server 容器通常可能需要：

```bash
SQLSERVER_AGENT_ENCRYPT=false
SQLSERVER_AGENT_TRUST_SERVER_CERTIFICATE=true
```

Windows Authentication、Azure AD、connection string 可以作为后续增强，不是首版必需。

## 5. 默认输出协议

所有默认 JSON 输出都使用 envelope。

成功：

```json
{
  "ok": true,
  "version": "1",
  "type": "query_result",
  "data": {},
  "meta": {}
}
```

失败：

```json
{
  "ok": false,
  "version": "1",
  "error": {
    "code": "QUERY_TIMEOUT",
    "message": "Query exceeded timeout limit",
    "retriable": true,
    "hint": "Try narrowing the query or increasing --timeout-ms"
  },
  "meta": {
    "elapsed_ms": 5000
  }
}
```

字段约定：

- `ok`: boolean，成功或失败。
- `version`: 输出协议版本，首版固定 `"1"`。
- `type`: 结果类型，例如 `query_result`、`schema_list`、`table_description`、`ping_result`。
- `data`: 成功结果主体。
- `error`: 失败结果主体。
- `meta`: 元数据，例如耗时、行数、截断状态、limit。

## 6. 查询结果格式

### 6.1 默认推荐：columns + array rows

不要默认让 JSON 每一行都重复列名。对 agent 和数据库查询来说，默认使用更紧凑的结构：

```json
{
  "ok": true,
  "version": "1",
  "type": "query_result",
  "data": {
    "columns": [
      {"name": "id", "type": "int"},
      {"name": "name", "type": "nvarchar"},
      {"name": "created_at", "type": "datetime"}
    ],
    "rows": [
      [1, "Alice", "2026-06-25T02:50:00.000Z"],
      [2, "Bob", "2026-06-25T02:51:00.000Z"]
    ]
  },
  "meta": {
    "row_count": 2,
    "truncated": false,
    "limit": 100,
    "elapsed_ms": 34
  }
}
```

理由：

- 比每行 object 更省 token 和 stdout 体积。
- 保留列名和类型信息。
- 保留稳定机器协议。
- 避免 CSV 的类型、错误、元数据表达问题。

### 6.2 可选 debug 格式：json-objects

用于人类调试或小结果集：

```json
{
  "ok": true,
  "version": "1",
  "type": "query_result",
  "data": {
    "rows": [
      {"id": 1, "name": "Alice"},
      {"id": 2, "name": "Bob"}
    ]
  },
  "meta": {
    "row_count": 2,
    "truncated": false
  }
}
```

### 6.3 大结果集：JSONL

当使用 `--format jsonl` 时，每行输出一个 JSON object：

```jsonl
{"type":"schema","columns":[{"name":"id","type":"int"},{"name":"message","type":"nvarchar"}]}
{"type":"row","row":[1,"hello"]}
{"type":"row","row":[2,"world"]}
{"type":"summary","row_count":2,"truncated":false,"elapsed_ms":42}
```

JSONL 用于：

- 大结果集。
- agent 边读边处理。
- 避免一次性构造巨大 JSON。

JSONL 约定：

- 第一行必须是 `schema`。
- 中间是 `row`。
- 最后一行必须是 `summary`。
- 如果发生错误，输出：

```jsonl
{"type":"error","error":{"code":"QUERY_TIMEOUT","message":"Query exceeded timeout limit","retriable":true}}
```

## 7. 为什么 CSV 不作为默认格式

CSV 可以作为可选导出格式，但不适合 agent 默认协议。

原因：

1. **类型信息丢失**：所有值都像字符串，agent 需要猜。
2. **错误不好表达**：超时、权限拒绝、连接失败、可否重试没有标准位置。
3. **元数据不好表达**：`row_count`、`elapsed_ms`、`truncated`、`next_cursor` 很别扭。
4. **嵌套和特殊字符麻烦**：换行、逗号、引号、JSON 字段容易造成解析复杂度。
5. **数据和说明边界弱**：agent 更容易把内容误读为指令或文本。

保留 CSV 命令：

```bash
sqlserver-agent query --sql "select * from dbo.users" --format csv
```

但 CSV 输出只用于人类导出或传统数据工具集成，不用于默认 agent 协议。

## 8. stdout / stderr / exit code 约定

### 8.1 stdout

只输出：

- JSON envelope
- 或 JSONL 流
- 或显式请求的 CSV

禁止输出：

- 日志
- debug 信息
- banner
- spinner
- 自然语言解释

### 8.2 stderr

只输出：

- 日志
- debug
- warning
- 诊断信息

stderr 也要避免泄露密码、token、完整连接串。

### 8.3 exit code

建议：

| Code | 含义 |
| --- | --- |
| 0 | 成功 |
| 1 | 查询或业务错误 |
| 2 | 参数错误 |
| 3 | 连接错误 |
| 4 | 权限或安全策略拒绝 |
| 5 | 超时 |
| 6 | 输出过大或结果被强制中止 |
| 70 | 未分类内部错误 |

即使 exit code 非 0，stdout 也应该尽量输出标准 JSON error envelope，方便 agent 解析。

## 9. 安全策略

首版必须实现：

1. 默认只读。
2. `SELECT` 查询允许执行。
3. 写操作必须使用 `--allow-write` 显式开启。
4. 阻止明显危险语句：
   - `DROP`
   - `TRUNCATE`
   - `ALTER`
   - `CREATE LOGIN`
   - `EXEC xp_cmdshell`
   - `GRANT`
   - `DENY`
   - `REVOKE`
5. 默认 `limit`。
6. 默认 `timeout-ms`。
7. 默认 `max-bytes`。
8. 错误脱敏。
9. 日志脱敏。
10. 不把完整 SQL 放进普通错误返回；需要时只放 query hash 或截断摘要。

注意：SQL 安全不能只靠字符串正则长期支撑。首版可以用保守规则，后续应考虑 SQL parser 或数据库侧最小权限账号。

## 10. 错误码设计

建议错误码：

```text
INVALID_ARGUMENT
MISSING_CONFIG
CONNECTION_FAILED
AUTH_FAILED
DATABASE_NOT_FOUND
QUERY_FAILED
QUERY_TIMEOUT
QUERY_REJECTED
RESULT_TOO_LARGE
OUTPUT_FORMAT_UNSUPPORTED
INTERNAL_ERROR
```

错误 JSON 示例：

```json
{
  "ok": false,
  "version": "1",
  "error": {
    "code": "QUERY_REJECTED",
    "message": "Query rejected by readonly policy",
    "retriable": false,
    "hint": "Pass --allow-write only when write access is intended"
  },
  "meta": {
    "elapsed_ms": 2
  }
}
```

## 11. 分页与截断

默认不要返回无限结果。

建议：

- 默认 `--limit 100`
- 支持 `--limit N`
- 支持 `--max-bytes`
- 如果超过限制，设置：

```json
{
  "meta": {
    "truncated": true,
    "limit": 100,
    "row_count": 100,
    "truncation_reason": "ROW_LIMIT"
  }
}
```

如果实现 cursor 分页：

```json
{
  "meta": {
    "next_cursor": "opaque-cursor-value"
  }
}
```

cursor 必须是不透明字符串，不要让 agent 依赖内部结构。

## 12. 推荐项目结构

```text
src/
  cli.ts
  config.ts
  db/
    connection.ts
    query.ts
    schema.ts
  output/
    envelope.ts
    json.ts
    jsonl.ts
    csv.ts
  security/
    policy.ts
    redact.ts
  errors.ts
  types.ts
tests/
  cli.test.ts
  output.test.ts
  security.test.ts
  config.test.ts
  query.test.ts
```

职责：

- `cli.ts`: 参数解析、命令路由、exit code。
- `config.ts`: 环境变量、flags、配置文件合并。
- `db/connection.ts`: SQL Server 连接。
- `db/query.ts`: 查询执行、timeout、limit。
- `db/schema.ts`: schema list/describe。
- `output/*`: 输出格式，不混入业务逻辑。
- `security/policy.ts`: 只读策略和危险 SQL 拒绝。
- `security/redact.ts`: 错误和日志脱敏。
- `errors.ts`: 统一错误类型和 exit code 映射。
- `types.ts`: 输出协议类型。

## 13. 实施步骤

### Step 1: 初始化 CLI 项目

- 创建 TypeScript Node.js 项目。
- 配置 bin entry。
- 配置 build/test/lint。
- 实现 `sqlserver-agent --help`。

验收：

```bash
sqlserver-agent --help
sqlserver-agent ping
```

`ping` 应输出标准 JSON envelope。

### Step 2: 实现输出协议

- 实现成功 envelope。
- 实现错误 envelope。
- 实现 JSON compact 查询结果。
- 实现 JSONL 输出。
- 保证 stdout/stderr 分离。

验收：

- stdout 可被 `JSON.parse` 解析。
- 错误时 stdout 仍是标准 JSON error。
- 日志只在 stderr。

### Step 3: 实现配置加载

- 支持环境变量。
- 支持 flags 覆盖环境变量。
- 校验必填项。
- 对敏感字段脱敏。

验收：

- 缺少配置返回 `MISSING_CONFIG`。
- 密码不出现在 stdout/stderr。

### Step 4: 实现 SQL Server 连接和 ping

- 使用 `mssql` 连接 SQL Server。
- 实现连接超时。
- 实现 `ping`。

验收：

- 成功连接返回 `ok: true`。
- 连接失败返回 `CONNECTION_FAILED` 或 `AUTH_FAILED`。

### Step 5: 实现 schema 命令

- `schema list`
- `schema describe --table <table>`
- 表名做安全校验和转义。

验收：

- 输出 columns + metadata。
- 非法表名返回 `INVALID_ARGUMENT` 或 `QUERY_REJECTED`。

### Step 6: 实现 query 命令

- 支持 `--sql`。
- 支持 `--file`。
- 支持 `--params`。
- 默认只读。
- 默认 limit、timeout、max-bytes。

验收：

- `SELECT` 成功返回 compact JSON。
- 大结果可 JSONL 流式输出。
- 写操作默认拒绝。
- `--allow-write` 时才允许写操作。

### Step 7: 实现 CSV 可选输出

- 仅在 `--format csv` 时启用。
- CSV 输出不使用 envelope。
- 错误仍优先输出 JSON error，或明确文档化 CSV 模式下错误格式。

建议：即使 format=csv，错误也输出 JSON error，exit code 非 0。

### Step 8: 测试与文档

必须覆盖：

- JSON envelope 成功/失败。
- JSONL schema/row/summary/error。
- stdout/stderr 分离。
- exit code 映射。
- 只读策略。
- 危险 SQL 拒绝。
- timeout。
- max bytes。
- 配置缺失。
- 敏感信息脱敏。
- CSV 可选输出。

## 14. Agent 开发注意事项

开发 agent 应优先保证协议稳定，而不是先做很多功能。

优先级：

1. 输出协议稳定。
2. 错误协议稳定。
3. 安全默认值正确。
4. 查询功能可用。
5. JSONL 支持。
6. CSV 可选支持。
7. 人类友好展示。

不要做：

- stdout 混日志。
- 默认 CSV。
- 默认无限行。
- 默认允许写操作。
- 把数据库原始错误完整透传给 agent。
- 让 agent 解析自然语言结果。

## 15. 推荐首版验收命令

```bash
sqlserver-agent ping
sqlserver-agent schema list
sqlserver-agent schema describe --table dbo.users
sqlserver-agent query --sql "select top 5 * from dbo.users"
sqlserver-agent query --sql "select * from dbo.users" --limit 10 --format json
sqlserver-agent query --sql "select * from dbo.users" --limit 1000 --format jsonl
sqlserver-agent query --sql "drop table dbo.users"
sqlserver-agent query --sql "update dbo.users set name = 'x'" --allow-write
```

预期：

- 前几个查询返回 `ok: true`。
- `drop table users` 默认返回 `QUERY_REJECTED`，exit code 为 4。
- 写操作只有在 `--allow-write` 下才可能执行。

## 16. 最终建议

默认协议采用：

```text
JSON envelope + columns/schema + rows as arrays
```

大结果集采用：

```text
JSONL: schema -> row* -> summary
```

CSV 只作为：

```text
可选导出格式
```

一句话总结：

> 这个 CLI 应该被设计成 agent 可依赖的本地结构化协议，而不是传统给人看的命令行输出。
