# 1flowbase 逻辑架构与 crate 分层

[English](Architecture)

分层、crate 归属与源码定位于 **2026-11-15** 按 **beta@`2cd98f7d614536d9c323fe5dafcf9b08472ea827`** 核对。仓库架构文档与 AGENTS 保存契约，本 Wiki 提供阅读导航；历史验收仍绑定各自候选与范围。

按主题阅读：[逻辑分层](#logical-layers) · [crate 分组](#crate-groups) · [API 依赖](#api-crate-dependencies) · [稳定契约](#stable-contracts)。

## 设计原则

1. 优先复用成熟算法、数据结构、数学模型以及当前 PostgreSQL、Rust、Node.js 和共享 SDK 能力。
2. 不从客户端行为猜测或开发机资源推导业务容量上限。区分完整业务数据、按页读取、运行背压和部署治理。
3. 优化顺序为：功能完整性 > 可靠性 > 性能 > 可演进性。缩小单次读取不能删掉继续读取的能力。
4. 通用通信分发、子进程通知、取消和生命周期归底座或共享 SDK；插件保留业务适配职责。

<a id="logical-layers"></a>

## 逻辑分层与进程边界

业务请求主线是 **接入 → 调用治理 → 业务 → 执行与存储**，`api-server` 负责装配这些职责。下图实线表示主要调用与执行关系，虚线表示启动装配；它是职责视图，不是完整 Cargo 依赖图，也不要求每次调用逐层经过所有方框。协议控制和运维控制入口仍保持各自分类。

```mermaid
flowchart TB
    U["浏览器 / API 客户端 / AI Agent"]
    subgraph APIHOST["API 宿主进程"]
        R["启动与装配<br/>api-server"]
        A["① 协议接入<br/>HTTP / MCP / WebMCP / SSE / WebSocket"]
        I["② 统一调用<br/>Binding、冻结 Plan、调用身份<br/>超时、取消与收尾"]
        B["③ 业务用例<br/>业务权限、状态流转、事务意图"]
        E["④ 运行执行<br/>工作流 / Agent / 模型能力"]
        D["⑤ 数据访问<br/>Repository / Storage Port"]
        H["插件运行宿主<br/>Worker、通信与生命周期"]
        J["JavaScript 执行<br/>隔离的 QuickJS 调用"]
        A --> I --> B
        B --> E
        B --> D
        E --> D
        E --> H
        E --> J
    end
    S["PostgreSQL / 短期状态 / 对象存储"]
    W["受管插件 Worker<br/>runtime-extension-sdk"]
    U --> A
    R -. 构造并注入 .-> A
    R -. 绑定运行宿主 .-> H
    D --> S
    H <-->|受管协议| W
```

协议域和 HTTP 宿主库最终链接进同一个 API 宿主可执行文件；受管 Worker 可作为子进程运行，由 `runtime-extension-host` 管理。SDK 承载作者侧协议接入，不要求所有 Worker 使用相同实现语言。

<a id="crate-groups"></a>

## Crate 职责分组

此源码快照的 Rust workspace 包含 **31 个 package**。下表逐一覆盖，分组表示职责，不表示独立部署服务。

| 分组 | Crate | 负责什么 |
| --- | --- | --- |
| 启动与装配 | `api-server` | 创建状态、绑定具体实现、发布路由与 Registry、管理启动和关闭。 |
| 协议接入与 HTTP 宿主 | `api-host-kernel`, `api-public-gateway`, `api-applications`, `api-console-settings`, `api-mcp`, `api-plugins-models`, `api-console-interaction` | 解析请求、提取身份和参数、投影响应；复用宿主状态、中间件与共享契约。 |
| 调用治理与授权规则 | `interface-runtime`, `access-control` | 维护调用身份、冻结计划、取消与收尾，以及权限目录、角色和授权规则。 |
| 业务用例 | `control-plane` | 业务权限、应用策略、状态流转、事务意图、审计与业务事件。 |
| 运行执行 | `orchestration-runtime`, `runtime-core`, `runtime-extension-host`, `sync-js-runtime` | 编排工作流与 Agent，提供运行能力、管理 Worker，执行隔离的 JavaScript 调用。 |
| 插件声明、制品与作者接入 | `plugin-framework`, `extension-package-runtime`, `runtime-extension-sdk` | 编译插件贡献和扩展图，解析与加载制品，通过 SDK 消费宿主协议。 |
| 领域与稳定契约 | `domain`, `control-plane-contracts`, `extension-contracts`, `storage-durable` | 领域不变量、Repository 契约、跨 Host/Runtime 协议，以及与数据库实现无关的持久化契约。 |
| 存储实现 | `storage-durable-postgres`, `storage-ephemeral`, `storage-object` | PostgreSQL repository、SQL、事务实现，session/cache/lease 等短期状态，以及对象存储。 |
| 观测与运行画像 | `observability`, `runtime-profile` | 日志、trace、metrics，以及运行目标、环境快照和资源画像。 |
| 专用测试支撑 | `api-test-selection`, `control-plane-test-support`, `postgres-test-support`, `control-plane-postgres-tests` | 测试分区、fixture、隔离 PostgreSQL 环境与跨层验收；不进入生产职责。 |

<a id="api-crate-dependencies"></a>

## API 层归属与 Cargo 依赖

API 层是 **1 个装配入口 + 7 个库：6 个协议域与 1 个共享 HTTP Kernel**。下图箭头表示这 **8 个 package 之间的直接 Cargo 依赖**，省略下层库、第三方依赖与测试支撑边。

```mermaid
flowchart TB
    R["api-server"]
    subgraph DOMAINS["六个协议适配域"]
        P["api-public-gateway"]
        A["api-applications"]
        S["api-console-settings"]
        M["api-mcp"]
        G["api-plugins-models"]
        C["api-console-interaction"]
    end
    K["api-host-kernel"]
    R --> P
    R --> A
    R --> S
    R --> M
    R --> G
    R --> C
    R --> K
    P --> K
    A --> K
    S --> K
    M --> K
    G --> K
    C --> K
```

| Crate / `api/crates/api/` 下的目录 | 归属 |
| --- | --- |
| `api-public-gateway` / `public-gateway/` | 公开应用 API、兼容协议、SSE / WebSocket、Agent 日志。 |
| `api-applications` / `applications/` | 应用管理、编排、运行、调试、归档和日志交换。 |
| `api-console-settings` / `console-settings/` | 设置、备份恢复、i18n 与数据建模文档。 |
| `api-mcp` / `mcp/` | MCP 管理与协议、OAuth、WebMCP 和资源导入。 |
| `api-plugins-models` / `plugins-models/` | 插件、模型供应商、模型、数据源和受管服务。 |
| `api-console-interaction` / `console-interaction/` | 前台页面、身份会话、助手、网络、通知通讯、终端、文件和事件。 |
| `api-host-kernel` / `kernel/` | `ApiState`、HTTP 错误与响应、配置、认证中间件、宿主基础设施、共享契约与稳定句柄。 |

```text
R = api-server
K = api-host-kernel
D = {the six adapter domains}

R -> K; R -> Di; Di -> K
Di -/-> Dj   (i != j)
K  -/-> R or Di
```

六域之间没有 Cargo 边，HTTP Kernel 不反向依赖 Root 或域。域、HTTP Kernel 和 Root 还会直接依赖下层业务、运行时与存储库；上图不表示所有业务访问只能经 `api-host-kernel` 中转。可选依赖和测试依赖应与实际生产职责分开理解。

<a id="stable-contracts"></a>

## 稳定契约与共享运行状态

以下箭头是 **Cargo 依赖**，展示实现依赖契约。运行时业务通过注入的实现调用，调用方向与源码依赖方向是两回事。

```mermaid
flowchart LR
    B["control-plane"] --> C["control-plane-contracts"]
    P["storage-durable-postgres"] --> C
    C --> D["domain"]
    H["runtime-extension-host"] --> E["extension-contracts"]
    S["runtime-extension-sdk"] --> E
    I["interface-runtime"] --> D
```

- `api-host-kernel` 拥有 HTTP 宿主状态和共享边界；`interface-runtime` 拥有协议无关的调用内核。后者的内部生产 crate 依赖是 `domain`；前者可依赖已批准的业务、运行时与存储库。
- `control-plane` 拥有业务决策，`orchestration-runtime` 拥有执行编排，`runtime-core` 拥有 Registry、模型 CRUD、Slot 与 Backend Port 基础能力，`runtime-extension-host` 拥有 Worker 通信与生命周期。
- 生产启动创建同一份共享 `Arc<ApiState>`，通过 `RuntimeBackendSlot` 绑定一个 backend；编排只消费从该 backend 投影的窄 Port。各 HTTP 域不创建独立 Host 或 backend。
- 路由、Endpoint Catalog 贡献、typed Handler 和 OpenAPI 片段在所属域编译，Root 汇总真实输出并保留 category 顺序及碰撞优先级；crate 拆分不建立第二份路由清单。

源码导航：[workspace](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/api/Cargo.toml) · [crate owners](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/api/crates/AGENTS.md) · [API boundaries](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/api/crates/api/AGENTS.md) · [startup](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/api/apps/api-server/src/internal/startup_assembly.rs) · [ApiState](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/api/crates/api/kernel/src/contracts/app_state.rs).

## 请求、接口与认证

- [请求架构与调用生命周期](Request-Architecture-and-Invocation-Lifecycle-CN)
- [当前源码契约](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/interface-lifecycle.md)
- [Console Route Registry 注册指南](Console-Route-Registry-Route-Registration-CN)

协议入口消费已编译的 Registry、Binding 和权限投影；调用期间冻结身份，不临时拼装路由或以 UI 隐藏代替后端授权。

## 插件与扩展

- [请求、插件与事件生命周期：交付边界与旧机制退役](Event-Lifecycle-CN)

- [插件组合、生命周期与事件](Plugin-Composition-Architecture-CN)
- [插件生命周期契约](https://github.com/taichuy/1flowbase/blob/4f227b292886cb21497488066fd0a01880a901a3/docs/architecture/plugin-lifecycle-contracts.md)
- [插件管理的数据模型](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/plugin-managed-data-model.md)
- 开发入口：[扩展类目](Plugin-Extensions-CN)、[GitHub 登录](Plugin-GitHub-Login-CN)、[模型供应商](Plugin-Model-Provider-CN)

HostExtension 是可信启动扩展；RuntimeExtension 与 CapabilityPlugin 通过受管通道使用已开放契约。managed subscriber 可在 Invocation / WorkspaceAssignment 作用域订阅支持的事件，要求精确 contract/version 和逐贡献授权；User 作用域不开放，认证 factory 仍归可信宿主。

治理历史采用 keyset 分页，保留 `deliveries` / `deliveries_truncated`，以 `next_cursor` 续读。默认256条只是候选页大小，不是历史总量上限；过滤后空页也按游标继续。游标绑定安装和工作区，不授予权限。

当前快照工作区、保留快照、冻结引用及退休标记不再使用固定256/4096数量拒绝。关闭、引用排空、显式退休和持久积压检查继续有效。退休标记防止共享 generation 复活，保留到宿主关闭，不按数量淘汰；这不等于恒定内存保证。其他执行通道的并发、帧保护和关闭预算是独立控制，本轮未全面重构这些通道。

## Runtime、AI Gateway 与恢复

- [Runtime Backend 与六个 Port](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/runtime-extension-backend-evolution.md)
- [AI Gateway 执行证据](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/ai-gateway-observation.md)
- [热回放与数据库冷恢复](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/runtime-replay/README.md)

`api-server` 是唯一组合根，装配进程内 Host。业务通过稳定 Port 调用；Host 和 SDK 管理 worker 消息关联、背压、取消和退出。AI Gateway 保持映射协议层 → AI Native → 供应商的职责边界。

必要事实提交、对应 generation 终态提交和允许回收之间必须有明确顺序；后台定时刷新不能替代提交证明。冷恢复复用现有持久事实，不重执行已完成工具，不让插件各自实现宿主的日志和恢复基础设施。

## 数据与前端

- [PostgreSQL 树、ltree 与游标分页](Ordered-Tree-Tables-CN)
- [MCP 按需返回与详情续读](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/mcp/return-controls.md)
- [编排节点验证诊断](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/orchestration/validation-diagnostics.md)
- [Schema UI 分层](Schema-UI-Layering-CN)

后端拥有数据、权限与状态真值；前端消费同名 DTO，不承担输出兼容。PostgreSQL 负责事务与关系查询，列表分页和详情按需读取保留完整访问能力。Outbox 的领取与 fencing 保留既有事务 owner，不以新增中间件替代正确性证明。

## 证据与维护

[仓库架构索引](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/README.md)维护当前主题；[历史归档](https://github.com/taichuy/1flowbase/tree/dev/docs/architecture/archive)保存原阶段范围、命令与候选。研究稿不是实现声明。文档同步不代表部署完成，具体结果见 #2325 的冻结候选与集中 QA 记录。

历史 #2325 验收：[CI 38019783631](https://github.com/taichuy/1flowbase/actions/runs/38019783631)，73 个 Rust 测试、8 个 Node 测试通过。此次结果只覆盖 #2325 的有限矩阵，不代表全仓或生产部署验收。

## 文档维护

[仓库索引](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/README.md)区分当前契约、研究与历史证据。阶段权限以生命周期契约为主，诊断采集以 AI Gateway 执行证据为主；研究稿注明采纳状态，归档索引补齐 #2228。此次只同步文档，不声明重新执行产品验收。
