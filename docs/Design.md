# MCP Security Plane · 技术设计文档

---

## 1. 项目定位

`mcp-security-plane` 是 **Agent ↔ 上游业务 MCP Server** 之间的**安全控制平面**。它本身不实现业务工具，只承担如下职责：

| 维度 | 职责 |
|------|------|
| 协议 | 对外暴露标准 MCP JSON-RPC（`initialize` / `ping` / `tools/list` / `tools/call`） |
| 认证 | Agent 身份（`X-API-Key`） + 终端用户身份（`X-Salad-User-Email` / `X-Salad-Channel-User-Id`） |
| 授权 | 基于 DB `rbac_policy_rules` 的 RBAC 判定 |
| 风控 | 每个 tool 的限流（Redis 滑动窗口，回退内存）+ 内容审查 + 风险等级评估 |
| 人机协同 | 高风险操作进入 Pending（Redis），通过飞书卡片二次确认 |
| 工具发现 | 从 DB `mcp_servers` 表自动拉取上游 `tools/list`，分系统缓存 |
| 工具执行 | 通过官方 MCP Python SDK 转发 `tools/call`（Streamable HTTP / SSE 自动选择） |
| 审计 | 全链路 `trace_id`，所有状态写 `audit_logs` |

它不替代上游 MCP Server 的业务逻辑，也不负责工具参数 schema 的最终校验（schema 校验交给上游）。

---

## 2. 总体架构

### 2.1 组件拓扑

```mermaid
flowchart LR
    subgraph Client
      A[Agent / IDE / Dify / Cursor 插件]
    end

    subgraph Plane[mcp-security-plane]
      direction TB
      R[MCP Router<br/>/mcp/rpc]
      P[Gateway Pipeline]
      AUTH[Auth & Identity]
      RBAC[RBAC Policy]
      ACT[Action Policy<br/>rate + content]
      CAT[Tool Catalog<br/>分系统缓存]
      PEND[Pending Store<br/>Redis]
      EXEC[Upstream Executor<br/>MCP SDK]
      AUD[Audit Service]
      NOTI[Notify / Feishu]
      CB[Feishu Callback<br/>/mcp/v1/callback/feishu]
    end

    subgraph Storage
      DB[(MySQL/Postgres<br/>mcp_servers / rbac_policy_rules /<br/>user_role_mappings / audit_logs)]
      REDIS[(Redis<br/>pending / rate / mapping cache)]
    end

    subgraph Upstream[上游业务 MCP Server]
      U1[Archery MCP]
      U2[Olla MCP]
      Un[... 其它 system]
    end

    subgraph Feishu
      FS[Feishu Open API]
    end

    A -->|JSON-RPC| R --> P
    P --> AUTH --> RBAC --> ACT
    ACT --> PEND
    ACT --> EXEC
    P --> AUD
    P --> NOTI --> FS
    CAT -.周期/按需刷新.-> U1 & U2 & Un
    EXEC -.tools/call.-> U1 & U2 & Un
    DB --- AUTH
    DB --- RBAC
    DB --- CAT
    DB --- AUD
    REDIS --- PEND
    REDIS --- ACT
    FS -->|按钮回调| CB --> P
```

### 2.2 关键代码索引

| 模块 | 关键文件 |
|------|----------|
| FastAPI 入口 / 生命周期 | `app/main.py` |
| MCP JSON-RPC 入口 | `app/api/mcp/router.py` |
| `CallToolResult` 适配 | `app/api/mcp/call_tool_result.py` |
| 飞书回调 | `app/api/v1/callback.py` |
| 编排主流程 | `app/gateway/pipeline.py` |
| 上游执行 + 头注入 | `app/gateway/tool_execution.py` |
| 工具目录拉取 / 缓存 | `app/services/tool_catalog.py` |
| 上游 MCP SDK 调用 | `app/services/upstream_mcp.py` |
| `mcp_servers` 表读取 | `app/services/mcp_server_service.py` |
| Action 自动发现 | `app/adapters/action_registry.py` |
| Action 策略基类与入口 | `app/adapters/tool_policy.py` |
| Action 实现示例 | `app/adapters/archery_actions/*.py`、`app/adapters/olla_actions/*.py` |
| RBAC 鉴权 | `app/services/policy_service.py`、`app/services/rbac_service.py` |
| 身份 / API Key | `app/core/auth.py`、`app/services/user_mapping_service.py` |
| Pending / 锁 | `app/services/pending_store.py` |
| 飞书通知 / 卡片 | `app/services/notify_service.py` |
| 审计 | `app/services/audit_service.py` |
| 数据库模型 | `app/core/database.py` |
| 配置 | `app/core/config.py`、`.env.example` |

---

## 3. 模块职责与边界

每个模块只做"自己那段"，便于排查与扩展。

### 3.1 协议层（Router）

- 文件：`app/api/mcp/router.py`
- 输入：JSON-RPC 报文 + HTTP 头
- 输出：JSON-RPC 响应（`result` / `error`）
- 职责：
  - 校验 `jsonrpc/method/params` 形态
  - 路由到 `initialize/ping/tools/list/tools/call`
  - `tools/call` 解析 `name`、`arguments`、`agent_context`；不再从头部或 JSON-RPC 顶层提取 `env`，**`env` 只从 `arguments.env` 取**，缺失则由 `app/adapters/tool_env.py:resolve_tool_env` 兜底为 `dev`
- 边界：**不直接做 RBAC / 限流 / 内容策略**，只做协议校验与编排入口。

### 3.2 身份与授权（Auth + RBAC）

- 文件：`app/core/auth.py`、`app/services/user_mapping_service.py`、`app/services/policy_service.py`、`app/services/rbac_service.py`
- 输入：`X-API-Key`、`X-Salad-User-Email` 或 `X-Salad-Channel-User-Id`、tool、env
- 输出：`UserIdentity`、RBAC `Decision`
- 职责：
  - Agent 认证 → `agent_source`
  - 终端用户解析（**邮箱优先，飞书 user_id 回退映射**）
  - 基于 `rbac_policy_rules` 的 allow/deny（精确名 / `system.*` / `*` 三段匹配）
- 边界：不解析工具 schema，不做上游网络调用。

### 3.3 工具策略（Action Policy）

- 文件：`app/adapters/action_registry.py`、`app/adapters/tool_policy.py`、`app/adapters/*_actions/*.py`、`app/adapters/policies/*.py`
- 职责：
  - 启动时**自动发现**所有 `*_actions/*.py` 中的 `@register_action` Action
  - `evaluate_rate(tool, env, payload)`：限流（Redis ZSET 滑动窗口，失败回退线程内存窗口）
  - `evaluate_content(tool, env, payload)`：内容审查、风险等级、是否需要人工确认
- 边界：**不做上游网络调用**；与目录解耦（仅按 `tool_name` 路由）。
- 未注册 Action 的工具：**内容评估默认放行**（由 RBAC 兜底），**限流走 `ToolRatePolicy.rate_limit_per_minute = 60` 基类默认**（`tool_policy._default_rate_limiter` 维护 per-tool 单例窗口）。新增上游 tool 可不写 `*_actions/*.py`，只需配置 RBAC 即可上线。

### 3.4 工具目录与上游执行（Catalog + Upstream）

- 文件：`app/services/tool_catalog.py`、`app/services/mcp_server_service.py`、`app/services/upstream_mcp.py`、`app/gateway/tool_execution.py`
- 职责：
  - 从 `mcp_servers` 表读取激活的上游 MCP，**并发拉取** `tools/list`，按 `system` 分桶缓存
  - 单系统失败保留上次快照；激活列表为空显式清空
  - 转发 `tools/call`：`enrich_arguments` 仅注入 `trace_id`，下游 HTTP 头追加 `X-Global-User-Email`
  - 自动选择传输：`auto / streamable_http / sse`（详见 §6.4）
- 边界：不参与角色判定、不直接决定是否审批。

### 3.5 人机协同（Pending + Feishu）

- 文件：`app/services/pending_store.py`、`app/services/notify_service.py`、`app/api/v1/callback.py`
- 职责：
  - Pending 存 Redis（key 前缀 `mcp:pending:`，TTL 默认 60min）
  - 飞书发"高风险确认卡片" + "执行结果通知卡片"
  - 回调侧：分布式锁防重复点击 → 校验操作者归属 → confirm 时**重新评估 RBAC 与限流** → 后台执行 → 通知最终结果
- 边界：不维护 Action 规则，也不重写工具 schema。

### 3.6 审计（Audit）

- 文件：`app/services/audit_service.py`、`app/core/database.py:AuditRecord`
- 职责：
  - 所有关键状态点写 `audit_logs`（`received/denied/pending/confirmed/rejected/success/failed`）
  - 写库失败回退 stdout 结构化日志
  - 自动脱敏 `password/secret/token/key/api_key`

---

## 4. 完整请求生命周期

### 4.1 启动阶段

`app/main.py` 在 `startup_event` 顺序执行：

1. `autodiscover_actions()`：扫描 `app/adapters/*_actions/*.py`（忽略下划线开头）→ import → 触发 `@register_action` → 入内存 `_ACTION_REGISTRY`。**注册失败立刻抛出**，避免带病启动。
2. `init_database()`：SQLAlchemy `create_all` 自动建表。
3. `init_redis()`：可选，失败仅打印 warning（限流会回退内存）。
4. `refresh_tool_catalog()`：首次拉取上游目录。
5. 后台协程 `_tool_catalog_refresh_loop()`：每 `TOOLS_CATALOG_REFRESH_SECONDS` 秒（最低 30s）刷新一次。

> 注：`autodiscover_actions` 与 `refresh_tool_catalog` 是**互相解耦**的——前者管"网关侧策略代码"，后者管"上游可见的工具目录"。两者**通过 `tool_name` 字符串关联**。

### 4.2 `tools/list` 时序

```mermaid
sequenceDiagram
    autonumber
    participant Agent
    participant Router as MCP Router
    participant Cat as Tool Catalog
    Agent->>Router: POST /mcp/rpc (tools/list, X-API-Key)
    Router->>Router: verify_api_key
    Router->>Cat: list_gateway_tool_schemas(system?)
    Cat-->>Router: [{name, description, inputSchema, annotations}]
    Router-->>Agent: 200 {result.tools=[...]}
```

要点：
- **不依赖 Action 注册表**，纯粹返回**目录缓存**（上游 `tools/list` 的快照）。
- 字段标准化：`name = "<system>.<upstream_name>"`，`annotations.risk_level_hint` 由上游 `destructiveHint/readOnlyHint` 派生（HIGH / LOW / MEDIUM）。
- 支持 `params.system` 过滤。

### 4.3 `tools/call` 时序

```mermaid
sequenceDiagram
    autonumber
    participant Agent
    participant R as MCP Router
    participant P as Pipeline
    participant Auth
    participant Cat as Tool Catalog
    participant RBAC
    participant Pol as Rate+Content Policy
    participant Pend as Pending Store
    participant Up as Upstream MCP
    participant Aud as Audit
    participant Noti as Feishu Notify

    Agent->>R: tools/call (name, arguments[.env?])
    R->>R: 校验 name / arguments（env 只读 arguments.env）
    R->>P: execute_tool_request
    P->>Auth: resolve_identity (API Key + 用户头)
    P->>Aud: status=received
    P->>Cat: get_tool_entry(name)
    alt 不存在
        P->>Cat: refresh_tool_catalog (按需)
    end
    alt 仍不存在
        P->>Aud: status=denied (Unknown tool)
        P-->>R: DENIED
    end
    P->>RBAC: evaluate_rbac
    alt deny
        P->>Aud: status=denied
        P-->>R: DENIED
    end
    P->>Pol: evaluate_rate
    alt 超限
        P->>Aud: status=denied
        P-->>R: DENIED
    end
    P->>Pol: evaluate_content
    alt require_confirmation
        P->>Pend: create_pending (TTL)
        P->>Noti: send_confirmation_card
        P->>Aud: status=pending
        P-->>R: PENDING (pending_id)
    else allow
        P->>Up: enrich_arguments(trace_id) + tools/call (X-Global-User-Email)
        Up-->>P: CallToolResult
        P->>Aud: status=success
        P->>Noti: send_execute_result_notification (success)
        P-->>R: SUCCESS (透传 CallToolResult)
    end
    R-->>Agent: JSON-RPC result
```

关键约束：
- **`env` 只来自 `arguments.env`**（`app/adapters/tool_env.py:resolve_tool_env`）。HTTP 头 `X-Env` 与 JSON-RPC 顶层 `params.env` **均被忽略**；缺失或为空字符串时网关默认为 `dev`（`DEFAULT_TOOL_ENV`）。
- **`enrich_arguments` 只注入 `trace_id`**，避免破坏上游参数语义。
- 终端用户身份**通过 HTTP 头 `X-Global-User-Email` 透传**给下游，不再写入 `arguments.actual_username`（如有上游历史 schema 仍然需要 `actual_username`，请由该上游 MCP Server 自行从头部提取或与本网关单独协商，避免在网关侧做 system 分支耦合）。

### 4.4 飞书确认回调时序

```mermaid
sequenceDiagram
    autonumber
    participant FS as Feishu
    participant CB as Callback API
    participant Pend as Pending Store
    participant RBAC
    participant Pol as Rate Policy
    participant Up as Upstream MCP
    participant Aud as Audit
    participant Noti as Feishu Notify

    FS->>CB: POST /mcp/v1/callback/feishu
    alt body 含 challenge
        CB-->>FS: {"challenge": "..."}（URL 校验直返）
    end
    CB->>Pend: acquire_pending_lock (防重复)
    CB->>Pend: get_pending
    alt 已结束
        CB-->>FS: already_resolved
    end
    CB->>CB: 校验 operator → 同一 google_email
    alt action=reject
        CB->>Pend: REJECTED
        CB->>Aud: status=rejected
        CB-->>FS: rejected
    else action=confirm
        CB->>RBAC: 重新评估
        alt deny
            CB->>Pend: REJECTED
            CB->>Aud: status=denied
            CB-->>FS: denied
        end
        CB->>Pend: CONFIRMED
        CB->>Aud: status=confirmed
        CB-->>FS: processing (后台异步)
        Note over CB: BackgroundTask
        CB->>Pol: evaluate_rate (再校验)
        CB->>Up: tools/call
        CB->>Aud: status=success/failed
        CB->>Noti: send_callback_final_notification
    end
```

要点：
- **二次评估**：confirm 后重新跑 RBAC + 限流，避免审批通过后状态漂移导致越权。
- **操作者归属**：必须把回调里的 `operator_feishu_user` 映射回 `google_email` 并与 pending 的发起人一致。
- **TTL 失效**：超时 → `404`，不再可执行。

---

## 5. 数据模型参考

所有表由 SQLAlchemy `create_all` 自动建表（见 `app/core/database.py`）。

### 5.1 `mcp_servers` — 上游 MCP 注册表（驱动工具发现）

| 字段 | 类型 | 说明 |
|------|------|------|
| `system_name` | varchar(64), unique | system 标识，全小写短语义（如 `archery`、`olla`），**会作为工具名前缀** |
| `mcp_url` | varchar(512) | 上游 MCP 的入口 URL |
| `extra_headers_json` | text | 转发时附加的 HTTP 头（JSON 字符串），如 `{"Authorization":"Bearer ..."}` |
| `mcp_transport` | varchar(32) | `auto` / `streamable_http` / `sse` |
| `is_active` | bool | `false` 即下线（下次刷新生效） |
| `description` | varchar(256) | 备注 |

> 仅 `is_active=true` 参与目录刷新；激活列表为空时网关**显式清空**目录缓存，避免返回陈旧工具。
> `extra_headers_json` 解析失败（非合法 JSON 或非 dict）时，`mcp_server_service._parse_headers` 仅打印 warning 并按 `{}` 处理，**不会阻断该 system 拉取**——但下游若强依赖该头会因此失败，请通过日志关键字 `mcp_servers.extra_headers_json invalid JSON` 排查。

### 5.2 `rbac_policy_rules` — 角色级 RBAC

| 字段 | 类型 | 说明 |
|------|------|------|
| `role` | varchar(64) | 角色（如 `admin` / `dba` / `guest`） |
| `tool` | varchar(128) | `*` / `archery.*` / `archery.sql_query` 三种匹配方式 |
| `env` | varchar(32) | `*` 或具体环境（`dev` / `staging` / `prod` / `core` …） |
| `is_active` | bool | 仅 active 参与判定 |

匹配语义（见 `services/rbac_service.py:_rbac_tool_matches`）：
- `tool="*"`：放行任意工具
- `tool="archery.*"`：放行 `archery` 系统下任意工具
- 否则全名精确匹配
- `env` 必须是 `*` 或与请求 `env` 完全一致

### 5.3 `user_role_mappings` — 终端用户映射

| 字段 | 说明 |
|------|------|
| `google_email` (unique) | 全局用户主键（小写） |
| `feishu_user` (unique, 可空) | 飞书 user_id |
| `name` | 显示名 |
| `role` | 用于 RBAC |
| `is_active` | bool |

> 邮箱优先；若只有 `feishu_user`，则需在该表里能映射回 `google_email`，否则 `403`。

### 5.4 `audit_logs` — 全链路审计

| 字段 | 说明 |
|------|------|
| `trace_id` | 整链路追踪 ID（与响应头 `X-Trace-Id` 一致） |
| `google_email` / `feishu_user` / `user_name` | 操作主体 |
| `tool` / `env` / `role` | 调用面 |
| `status` | `received / pending / confirmed / rejected / denied / success / failed` |
| `risk_level` | `LOW / MEDIUM / HIGH / CRITICAL` |
| `request_body` / `response_body` / `deny_reasons` / `error` | 调用内容（自动脱敏） |
| `agent_source` | `X-API-Key` 映射到的标签（如 `cursor-plugin`） |
| `created_at` | 入库时间（DB `func.now()` 自动写入，建索引） |

### 5.5 Redis 键约定

| Key | 用途 | TTL |
|-----|------|-----|
| `mcp:pending:<id>` | Pending 上下文 | `PENDING_TIMEOUT_MINUTES` |
| `mcp:pending:<id>:lock` | 回调防重锁 | 30s |
| `mcp:rl:<tool_name>` | 限流滑动窗口 ZSET | 70s |
| `mcp:user_mapping:google:<email>` / `mcp:user_mapping:feishu:<id>` | 用户映射缓存 | `USER_MAPPING_CACHE_TTL_SECONDS` |

---

## 6. 工具目录自动发现

实现：`app/services/tool_catalog.py`。

### 6.1 数据来源

`mcp_servers` 表 → `get_active_mcp_servers()` → `McpServerConfig(system_name, mcp_url, headers, transport)`。

### 6.2 工具命名标准化

`_gateway_tool_name(system, upstream_name)`：
- 若上游已带前缀（`archery.sql_query`）→ 保持不重复
- 否则补成 `system.<upstream_name>`

### 6.3 缓存与容错

- 按 system 分桶 `_system_snapshots[system]`
- 单 system 失败：保留上次成功快照
- 系统下线（`is_active=false`）：下次刷新自动移除其桶
- 激活列表为空：清空整个目录缓存
- `tools/call` 时若工具不在缓存：触发**一次按需刷新**再判定

### 6.4 传输协议自动选择

`app/services/upstream_mcp.py:_resolve_transport`：

| `mcp_transport` | 行为 |
|-----------------|------|
| `streamable_http` | 强制 Streamable HTTP |
| `sse` | 强制 SSE |
| `auto`（默认） | URL 路径以 `/sse` 结尾 → SSE，否则 → Streamable HTTP |

> 不确定上游传输方式时一律先用 `auto`；URL 形如 `https://x.internal/sse` 会被自动识别。

---

## 7. Action 注册机制

### 7.1 自动发现

`autodiscover_actions()`（`app/adapters/action_registry.py`）：

1. 扫描 `app/adapters/*_actions/` 目录
2. 逐个 import 模块，触发 `@register_action(system="...")` 装饰器
3. 装饰器实例化 Action 并写入 `_ACTION_REGISTRY[system][tool_name]`
4. 任意环节失败立即抛出 `ActionRegistrationError`

### 7.2 注册约束

- 必须继承 `ToolPolicy`（= `ToolRatePolicy + ToolContentPolicy`）
- 必须声明 `tool_name = "<system>.<action>"`，且前缀与装饰器 `system` 一致
- 不允许同名重复注册

### 7.3 限流与内容判定

| 入口 | 有 Action | 无 Action（默认策略） |
|------|-----------|----------------------|
| `evaluate_rate(tool, env, payload)` | 调用 Action 的 `evaluate_rate_limit`：按 `rate_limit_per_minute` 走 Redis ZSET 滑动窗口，失败回退线程内存窗口 | `tool_policy._default_rate_limiter(tool)` 返回 per-tool `ToolRatePolicy` 单例，按基类默认 `rate_limit_per_minute=60` 限流；Redis key 仍为 `mcp:rl:<tool>` |
| `evaluate_content(tool, env, payload)` | 调用 Action 的 `evaluate_content`，返回 `Decision`（`allow / deny_reasons / require_confirmation / confirmation_reasons / risk_level`） | 直接返回 `Decision(allow=True)`（**不做内容审查**） |

> 安全边界：**RBAC 仍默认 deny**，未在 `rbac_policy_rules` 出现的角色/工具不会调通；未注册 Action 仅代表「不做专有内容审查 + 走默认 60 rpm」。
> 子类显式 `rate_limit_per_minute = 0` 表示「不限流」（保留显式关闭能力，不会被基类默认覆盖）。

### 7.4 当前实现一览

| Tool 名 | 文件 | 限流 (rpm) | 关键策略 |
|---------|------|-----------|----------|
| `archery.sql_query` | `archery_actions/query.py` | 60 | 必须单条 SELECT；`limit_num` ∈ {0, ≥10}；SQL 长度上限 |
| `archery.sql_workflow_submit` | `archery_actions/sql_workflow_submit.py` | 10 | 仅允许 DML/DDL；禁止高危（DROP/TRUNCATE/DELETE/GRANT/REVOKE）；`env=core` 强制 `sql_rollback`；语句数 > 5 触发 Pending |
| `olla.create_task` | `olla_actions/create_task.py` | 30 | `title`/`description` 长度限制 |
| `olla.get_task` | `olla_actions/get_task.py` | 120 | 透传只读 |
| `olla.deploy` | `olla_actions/deploy.py` | 5 | 必须在 `{dev, staging, prod}` |
| `olla.list_sprints` | `olla_actions/list_sprints.py` | 30 | `title`/`description` 长度限制 |
| `olla.rollback` | `olla_actions/rollback.py` | 5 | 必须在 `{dev, staging, prod}` |

---

## 8. MCP 协议规范（对外）

### 8.1 入口与请求头

- 路径：`POST /mcp/rpc`
- `Content-Type: application/json`
- 头：

| Header | 必填 | 说明 |
|--------|------|------|
| `X-API-Key` | ✅（`tools/list`、`tools/call`） | Agent 身份；`settings.API_KEYS` 中登记的 key |
| `X-Salad-User-Email` | `tools/call` 必填（与下条二选一） | 终端用户邮箱 |
| `X-Salad-Channel-User-Id` | `tools/call` 备选 | 飞书 user_id（需在 `user_role_mappings` 可映射回邮箱） |
| `X-Trace-Id` | 可选 | 不传时网关自动生成；响应头会回写 |

> **环境（`env`）只通过 `arguments.env` 传递**（详见 §8.3）。HTTP 头 `X-Env` 与 JSON-RPC 顶层 `params.env` **均被网关忽略**；未传时默认 `dev`（`app/adapters/tool_env.py:DEFAULT_TOOL_ENV`）。

### 8.2 `tools/list`

请求：

```json
{ "jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": {} }
```

按 system 过滤：

```json
{ "jsonrpc": "2.0", "id": 1, "method": "tools/list",
  "params": { "system": "archery" } }
```

响应（节选，**与上游 `inputSchema` 原样透传**）：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "archery.sql_query",
        "description": "执行数据库查询并返回结果。调用前请确保请求用户具备 sql.query_submit 权限...",
        "inputSchema": {
          "type": "object",
          "properties": {
            "instance_name": { "type": "string", "minLength": 1, "title": "Instance name" },
            "db_name":       { "type": "string", "minLength": 1, "title": "Db name" },
            "sql_content":   { "type": "string", "minLength": 1, "title": "Sql content" },
            "limit_num":     { "type": "integer", "minimum": 10, "default": 1000 },
            "tb_name":       { "type": "string" },
            "schema_name":   { "type": "string" }
          },
          "required": ["instance_name", "db_name", "sql_content"]
        },
        "annotations": {
          "system": "archery",
          "risk_level_hint": "LOW"
        }
      }
    ]
  }
}
```

字段含义：
- `name`：网关侧标准化后的 `system.action` 名（与上游裸名可能略有不同，见 §6.2）
- `inputSchema`：**直接来自上游**，参数校验仍由上游负责
- `annotations.system`：所属 system（用于过滤、审计）
- `annotations.risk_level_hint`：来自上游 `destructiveHint / readOnlyHint` 的派生提示，仅做 UI/客户端提示，**不替代** Action 内部的实际风险判定

### 8.3 `tools/call`

请求（`env` 写在 `arguments` 内，是网关接受的**唯一来源**）：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "archery.sql_query",
    "arguments": {
      "instance_name": "stable-dev",
      "db_name": "dba_test",
      "sql_content": "select * from tb1 order by id desc;",
      "env": "dev"
    },
    "agent_context": { "session_id": "sess-123" }
  }
}
```

> - `env` 必须放在 `arguments` 内；HTTP 头 `X-Env` 与 JSON-RPC 顶层 `params.env` **都不会被识别**（已有回归测试 `test_mcp_tools_call_top_level_params_env_is_ignored`）。
> - 缺失或空白时由 `app/adapters/tool_env.py:resolve_tool_env` 兜底为 `dev`。
> - 该 `env` 会同时用于：RBAC 匹配（`rbac_policy_rules.env`）、Action `evaluate_content/evaluate_rate` 的入参、审计 `audit_logs.env` 字段。

成功响应（`CallToolResult` 形状，**上游已是 CallToolResult 时原样透传**）：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [{ "type": "text", "text": "{\"rows\":[...]}"}],
    "isError": false
  }
}
```

策略拒绝响应（`isError: true`，`content` 内是结构化原因 JSON 文本，`structuredContent` 内是结构化对象）：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [{ "type": "text",
                  "text": "{\"trace_id\":\"...\",\"status\":\"denied\",\"deny_reasons\":[\"...\"],\"risk_level\":\"HIGH\"}" }],
    "structuredContent": {
      "trace_id": "...",
      "status": "denied",
      "deny_reasons": ["..."],
      "risk_level": "HIGH"
    },
    "isError": true
  }
}
```

Pending 响应：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [{ "type": "text",
                  "text": "{\"status\":\"pending\",\"pending_id\":\"pnd_xxx\",\"message\":\"Pending human confirmation (60min). pending_id=pnd_xxx\"}" }],
    "structuredContent": {
      "trace_id": "...",
      "status": "pending",
      "pending_id": "pnd_xxx",
      "risk_level": "HIGH",
      "message": "Pending human confirmation (60min). pending_id=pnd_xxx"
    },
    "isError": false
  }
}
```

### 8.4 上游 MCP Server 的请求形态（日志 curl 预览）

> 实际传输由 **MCP Python SDK** 通过 `streamablehttp_client` 或 `sse_client` 完成（见 `app/services/upstream_mcp.py`），并不是直接发裸 HTTP POST。
> 下面的 curl 是网关在调用前用 `_build_call_tool_curl_preview` 打到日志里的**等价语义预览**，仅用于排障和复现：

要点：

- `name` 使用 `GatewayToolInfo.upstream_name`（如果上游裸名是 `archery.sql_query` 则保持，否则去掉网关补的 `system.` 前缀）
- `arguments` 中只由网关注入 `trace_id`（`enrich_arguments`）；其余字段原样透传
- HTTP 头：`mcp_servers.extra_headers_json` + `X-Global-User-Email`（仅当 `identity.google_email` 非空时附加）
- 日志中敏感头自动 mask：`Authorization / X-API-Key / API-Key / X-Auth-Token / Proxy-Authorization`（前 4 + `***` + 后 4）

```bash
curl -sS -X POST 'https://archery.internal/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bear***_ME0' \
  -H 'X-Global-User-Email: wangdawei@example.com' \
  -d '{
    "jsonrpc":"2.0","id":1,"method":"tools/call",
    "params":{
      "name":"sql_query",
      "arguments":{
        "instance_name":"stable-dev",
        "db_name":"dba_test",
        "sql_content":"select * from tb1 order by id desc;",
        "trace_id":"<gateway-trace-id>"
      }
    }
  }'
```

> 上游若设计为从 `arguments.actual_username` 读取用户，请改造为读取 HTTP 头 `X-Global-User-Email`；保持网关侧不为单 system 做参数注入分支，是网关跨 system 演进的关键约束。

### 8.5 飞书回调（仅用于人机协同）

路径：`POST /mcp/v1/callback/feishu`。处理三类入参（见 `app/api/v1/callback.py`）：

1) **飞书 URL 校验**（订阅地址首次配置时）：
   - 收到 `{"challenge": "..."}` 直接原样回 `{"challenge": "..."}`，无需鉴权。

2) **扁平结构**（自定义/历史，便于本地联调）：

```json
{ "action": "confirm", "pending_id": "pnd_xxx", "operator_feishu_user": "ou_xxx" }
```

3) **飞书原生交互卡片回调**：
   - `event.action.value.action / pending_id`
   - 操作者从 `event.operator.user_id` 或 `event.operator.operator_id.user_id` 解析

返回符合飞书卡片 ack 协议（`toast` + `card` + `status`），无需调用方再做适配。

---

## 9. SOP — 接入新底层 MCP Server（system）

> 目标：让一个新业务 MCP Server 在网关侧"可见、可授权、可执行"。
> 关键产物：①`mcp_servers` 一行配置；②每个工具一个 Action 文件；③RBAC 规则；④验证记录。

### 9.1 前置条件（上游侧）

- 上游已实现 **MCP 标准协议**：`initialize` / `tools/list` / `tools/call`
- 工具 `inputSchema` 稳定，符合标准 MCP 协议（参数命名与类型由上游自行定义，网关不做重写）
- 已确定传输方式：`streamable_http` 或 `sse`（不确定可先 `auto`）
- 已经能从网关注入的 `X-Global-User-Email` HTTP 头取到终端用户身份（如有用户级权限校验）

### 9.2 步骤

**Step 1. DB 配置**

```sql
INSERT INTO mcp_servers (system_name, mcp_url, extra_headers_json, mcp_transport, is_active, description)
VALUES (
  'archery',
  'https://archery.internal/mcp',
  '{"Authorization":"Bearer REPLACE_ME"}',
  'auto',
  TRUE,
  'Archery MCP'
);
```

约束：
- `system_name` 全小写、稳定不变（**作为工具名前缀**），上线后**禁止改名**
- `extra_headers_json` 为 JSON dict；网关日志会自动 mask 敏感头

**Step 2. 等待目录刷新（或重启服务首拉）**

- 默认 `TOOLS_CATALOG_REFRESH_SECONDS=300`
- 想立刻生效可触发任意 `tools/call`（找不到工具会触发一次按需刷新），或重启服务

**Step 3. 验证可见性**

```bash
curl -sS -X POST http://gateway/mcp/rpc \
  -H 'Content-Type: application/json' \
  -H "X-API-Key: $KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{"system":"archery"}}'
```

预期：返回 `archery.<tool>` 列表，`inputSchema` 与上游一致。

**Step 4. 为每个工具补 Action 策略（可选）**（详见 §10）

- 没有 Action 的工具：**内容评估默认放行**、限流走基类默认 60/min；如需自定义内容审查或非默认 rpm，再补 `*_actions/*.py`

**Step 5. RBAC 授权**

```sql
-- 例：DBA 角色对所有 archery 工具放行（任意 env）
INSERT INTO rbac_policy_rules (role, tool, env, is_active, description)
VALUES ('dba', 'archery.*', '*', TRUE, 'DBA 全量 archery 权限');

-- 例：guest 仅在 dev 调用查询
INSERT INTO rbac_policy_rules (role, tool, env, is_active, description)
VALUES ('guest', 'archery.sql_query', 'dev', TRUE, '只读查询');
```

**Step 6. 端到端验证**（详见 §11 验收清单）

### 9.3 常见运维操作

```sql
-- 下线
UPDATE mcp_servers SET is_active=FALSE WHERE system_name='archery';
-- 换 URL
UPDATE mcp_servers SET mcp_url='...' WHERE system_name='archery';
-- 改头
UPDATE mcp_servers SET extra_headers_json='{...}' WHERE system_name='archery';
-- 强制走 SSE
UPDATE mcp_servers SET mcp_transport='sse' WHERE system_name='archery';
```

### 9.4 失败兜底

| 场景 | 现象 | 处理 |
|------|------|------|
| 上游短暂不可用 | 该 system 仍展示上次成功目录 | 等待自动恢复，或检查上游 |
| 误删/全部下线 | `tools/list` 返回空 | 重新插入或激活 `mcp_servers` |
| 工具改名 | 旧名不再可见，新名出现 | 同步更新 RBAC 与 Action 文件名 |

### 9.5 接入前 Checklist（上游对接方）

- [ ] MCP 协议三件套（initialize/list/call）已通过本地客户端联调
- [ ] 工具名稳定、可重复声明，避免与已有 system 名冲突
- [ ] `inputSchema` 已稳定（标准 MCP 协议，由上游自定义参数）
- [ ] 读取用户身份的方式已统一为 HTTP 头 `X-Global-User-Email`（不依赖 `arguments.actual_username` 等参数级注入）

---

## 10. SOP — 新增 Action 策略

> 目标：为某个 `system.action` 增加限流 + 内容审查 + 风险等级 + 是否触发 Pending。
> 前提：该 `system` 已经在 `mcp_servers` 配置好，且对应工具能在 `tools/list` 看到。

### 10.1 步骤

**Step 1. 确认 `tool_name`**

- 必须与 `tools/list` 返回的 `name` 完全一致（含 `system.` 前缀），**复制粘贴最稳妥**

**Step 2. 在对应目录新建文件**

- `app/adapters/<system>_actions/<action>.py`
- 文件名建议与能力名一致（如 `restart.py` → `RestartAction`）
- 新 system 第一次接入时直接新建 `<system>_actions/` 目录即可，无需改任何索引

**Step 3. 实现 Action**

```python
from __future__ import annotations
from typing import Any

from app.adapters.action_registry import register_action
from app.adapters.base import Decision
from app.adapters.tool_policy import ToolPolicy
from app.models.response import RiskLevel


@register_action(system="olla")
class RestartAction(ToolPolicy):
    tool_name = "olla.restart"
    rate_limit_per_minute = 10

    def evaluate_content(
        self,
        *,
        tool: str,
        env: str,
        payload: dict[str, Any],
    ) -> Decision:
        reasons: list[str] = []
        confirmation_reasons: list[str] = []

        if env == "prod" and not payload.get("ticket_id"):
            reasons.append("prod restart requires ticket_id")

        if env == "prod" and not reasons:
            confirmation_reasons.append("生产环境重启需人工确认")

        return Decision(
            allow=not reasons,
            deny_reasons=reasons,
            require_confirmation=bool(confirmation_reasons),
            confirmation_reasons=confirmation_reasons,
            risk_level=RiskLevel.HIGH if (reasons or confirmation_reasons) else RiskLevel.LOW,
        )
```

**Step 4. 重启服务**

- `autodiscover_actions()` 自动 import 并注册，无需手工挂载

**Step 5. 验证**

- `tools/list` 是否仍可见（依赖上游存在该工具）
- `tools/call` allow / deny / pending 三条路径都跑一遍
- `audit_logs.status / risk_level / deny_reasons` 是否符合预期

### 10.2 编码规范

| 规范 | 说明 |
|------|------|
| 命名 | `tool_name` 与 `tools/list` 返回名 100% 一致；类名 `<Action>Action` |
| 限流 | `rate_limit_per_minute` 必须显式赋值，不要长期使用 0（不限流） |
| 内容策略 | `evaluate_content` 必须返回**明确的** `deny_reasons`，禁止"黑盒拒绝" |
| 风险等级 | `RiskLevel` 与操作语义一致；写操作至少 `MEDIUM/HIGH` |
| 审批触发 | 只在确实需要人工确认时设 `require_confirmation=True`，避免泛滥 |
| 字段访问 | 优先 `payload.get(...)`，并对类型做健壮处理（参考 `archery_actions/query.py`）|
| 复用工具函数 | 公共 SQL/校验逻辑放 `app/adapters/policies/`（参考 `archery_sql_policy.py`）|

### 10.3 联调 / 上线 Checklist

研发：
- [ ] `tool_name` 与目录名一致，无拼写差异
- [ ] `rate_limit_per_minute` 已配置
- [ ] `Decision` 在边界条件下都有 deny 原因输出
- [ ] 高风险 / 写操作显式 `require_confirmation=True`

联调：
- [ ] allow 路径上游 `CallToolResult` 透传正确
- [ ] deny 路径返回结构化 `deny_reasons`
- [ ] pending 路径飞书卡片可点击、回调 `confirm/reject` 都通
- [ ] `audit_logs` 全状态有记录、`trace_id` 全链贯通
- [ ] 上游接收到 `X-Global-User-Email` 与 `arguments.trace_id`

上线：
- [ ] RBAC 规则已落库（最小授权）
- [ ] `mcp_servers` 在目标环境激活
- [ ] 先 `dev` / `staging`，后 `prod`
- [ ] 高风险 action 上线初期保持 `require_confirmation=True`，运行稳定后再按需放宽

---

## 11. 配置项与运行时

### 11.1 配置定义（以代码为准）

所有配置项在 `app/core/config.py` 的 `Settings` 中声明，由 `pydantic-settings` 自动从 `.env` 或环境变量加载（`case_sensitive=True`）：

```python
class Settings(BaseSettings):
    APP_VERSION: str = "0.1.0"
    DEBUG: bool = False

    # API Key 认证（Agent → Gateway）
    API_KEYS: Dict[str, str] = {...}
    USER_MAPPING_CACHE_TTL_SECONDS: int = 300

    # 飞书配置（自建应用）
    FEISHU_APP_ID: str = "..."
    FEISHU_APP_SECRET: str = "..."
    FEISHU_BASE_URL: str = "https://open.feishu.cn"

    # Redis（Pending 状态存储 / 限流 / 用户映射缓存）
    REDIS_URL: str = "redis://..."
    REDIS_KEY_PREFIX: str = "mcp"

    # 审计数据库（同时承载 mcp_servers / rbac_policy_rules / user_role_mappings / audit_logs）
    AUDIT_DB_URL: str = "mysql+aiomysql://..."

    # Pending 超时 —— 飞书确认必须在此时间窗内完成
    PENDING_TIMEOUT_MINUTES: int = 60

    # 工具目录后台刷新间隔（秒）
    TOOLS_CATALOG_REFRESH_SECONDS: int = 300

    class Config:
        env_file = ".env"
        case_sensitive = True
```

字段说明：

| 字段 | 默认 | 用途 |
|------|------|------|
| `DEBUG` | `False` | `True` 时开放 `/docs`、`/redoc`，并将日志级别提升至 `DEBUG` |
| `API_KEYS` | dict | `X-API-Key → agent_source` 映射；`tools/list` 与 `tools/call` 都校验 |
| `USER_MAPPING_CACHE_TTL_SECONDS` | `300` | `user_role_mappings` 在 Redis 的缓存时间，`<=0` 关闭缓存 |
| `FEISHU_APP_ID / FEISHU_APP_SECRET / FEISHU_BASE_URL` | — | 飞书自建应用，缺失则跳过卡片下发并打 warning |
| `REDIS_URL` | `redis://...` | Pending、限流 ZSET、用户映射缓存共用 |
| `REDIS_KEY_PREFIX` | `mcp` | 所有 Redis key 前缀（`mcp:pending:` / `mcp:rl:` / `mcp:user_mapping:`） |
| `AUDIT_DB_URL` | `mysql+aiomysql://...` | 一库承载 `mcp_servers / rbac_policy_rules / user_role_mappings / audit_logs` |
| `PENDING_TIMEOUT_MINUTES` | `60` | Pending TTL；超时后回调 404 |
| `TOOLS_CATALOG_REFRESH_SECONDS` | `300` | 后台目录刷新间隔（实际下限 30s，见 `app/main.py:_tool_catalog_refresh_loop`） |

> 覆盖配置直接 `export FOO=bar` 或写入 `.env`。`API_KEYS` 这类 dict 字段需以 JSON 字符串形式提供。

### 11.2 健康检查与 Trace

- `GET /health` → `{"status":"ok","version":"..."}`
- 所有响应回写 `X-Trace-Id`、`X-Response-Time`
- `trace_id` 在 `audit_logs.trace_id`、上游 `arguments.trace_id`、飞书卡片 `TraceID` 都可用，串联问题排查

### 11.3 限流降级

- 优先 Redis ZSET（`mcp:rl:<tool>`）
- Redis 不可用 → 进程内存 `deque` 兜底（仅本进程级近似限流）

---

## 12. 验收检查清单

### 12.1 系统级（接入新 MCP Server）

- [ ] `mcp_servers` 已 INSERT 且 `is_active=true`
- [ ] `tools/list` 能返回该 system 全部期望工具
- [ ] `inputSchema` 与上游一致，`annotations.system` 正确
- [ ] 成功 `tools/call` 时 `result` 是上游 `CallToolResult` 原样透传
- [ ] 上游收到 `X-Global-User-Email` 与 `arguments.trace_id`

### 12.2 Action 级

- [ ] allow / deny / pending 三类路径全部覆盖
- [ ] `audit_logs` 状态完整、`deny_reasons` 可读、`risk_level` 正确
- [ ] 限流真实生效（突破阈值时 `denied`，含 `rate limit exceeded` 原因）
- [ ] Pending 飞书卡片可正常 confirm / reject，回调中能再走一次 RBAC + 限流

### 12.3 安全/合规

- [ ] `audit_logs.request_body` 中敏感字段已 `***REDACTED***`
- [ ] 上游 headers 在日志中已 mask（`Authorization` 仅显示前后 4 位）
- [ ] 无 Action 的工具：内容评估放行；限流走基类默认 60 rpm（可通过 `_default_rate_limiter` per-tool 单例验证）
- [ ] RBAC 最小授权，未在 `rbac_policy_rules` 出现的角色/工具默认 deny（**RBAC 是无 Action 场景的硬闸门**）

---

## 13. 常见问题（FAQ）

**Q1：`tools/list` 返回了某工具，未在 `*_actions/` 写 Action 文件，能调通吗？**
A：可以。未注册 Action 的 tool 走默认策略：内容评估放行 + 默认 60 rpm 限流；只要 `rbac_policy_rules` 给了对应 role/tool 的授权即可调用。若需自定义内容审查或不同 rpm，再按 §10 在 `app/adapters/<system>_actions/` 下增加 Action 文件并重启。

**Q2：上游传输是 SSE 但被识别成 HTTP？**
A：把 `mcp_servers.mcp_transport` 显式改成 `sse`（或确保 URL 以 `/sse` 结尾）。

**Q3：`tools/call` 返回 `Unknown tool` 但目录里明明有？**
A：第一次尝试会触发一次按需 `refresh_tool_catalog`，仍找不到说明上游 `tools/list` 没该工具，或上游不可达；查日志 `mcp.tool_catalog refresh failed`。

**Q4：飞书卡片点了 confirm 没有任何后续？**
A：检查 (a) Pending 是否还在 TTL 内（`PENDING_TIMEOUT_MINUTES`），(b) 操作者飞书 user_id 能否映射回 `google_email`，(c) 后台执行日志 `FEISHU_CALLBACK_EXECUTED_*`。

**Q5：如何统一审计同一次调用？**
A：以响应头 `X-Trace-Id` 为锚点，在 `audit_logs.trace_id` 查全状态轨迹；上游侧也可通过 `arguments.trace_id` 关联。

**Q6：上游想知道是哪个真实用户在调用？**
A：使用请求头 `X-Global-User-Email`（由网关注入）。**不要**期望网关把用户写进 `arguments`，跨 system 演进时网关不做参数级分支。

**Q7：限流的窗口是分钟级还是秒级？**
A：60 秒滑动窗口，按 `rate_limit_per_minute` 控制。Redis 路径采用 `ZSET`，原子 watch/multi 保证并发一致性。

**Q8：客户端如何指定环境（`env`）？**
A：只能写在 `params.arguments.env`。HTTP 头 `X-Env` 与 JSON-RPC 顶层 `params.env` 网关**都不识别**；未传时默认 `dev`（`app/adapters/tool_env.py:resolve_tool_env`）。该 `env` 同时驱动 RBAC 匹配、Action 策略与审计字段。

**Q9：`archery.sql_workflow_submit` 在 `env=core` 时为什么强制要求 `sql_rollback`？**
A：当前 Archery 上游约定 `core` 即生产线工作流环境（见 `archery_actions/sql_workflow_submit.py:CONTENT_SQL_REQUIRE_ROLLBACK_FOR_PROD`）。Action 在 `env == "core"` 且未提供 `sql_rollback` 时直接 `denied`，避免无回滚脚本的生产变更落库。其它环境（如 `dev/staging/prod`）不强制；如未来生产 env 名变化，请同步修改该常量与对应 RBAC 规则。

