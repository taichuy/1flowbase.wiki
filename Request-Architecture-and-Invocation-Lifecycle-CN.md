# 请求架构与 Interface Invocation 生命周期

## 文档状态

- 语言：中文
- 架构状态：#1944 Canonical Interface 内核与 #1958 Compatibility Route Family 已在 `beta` 实现；#1963 全量外部接口迁移候选的远端验收未通过，当前不能宣称迁移完成
- 关联议题：[#1944 请求生命周期、Extension Space、Runtime 与依赖全景](https://github.com/taichuy/1flowbase/issues/1944)
- Compatibility Route 迁移：[#1958](https://github.com/taichuy/1flowbase/issues/1958)
- 全量 External Interface 迁移：[#1963](https://github.com/taichuy/1flowbase/issues/1963)
- 上级目录：[1flowbase 架构目录](Architecture-CN)
- 当前 `beta` 治理 HEAD：`2a39c972f05b7a0d8c49efe7a38af0184ec8ebb4`
- 冻结产品 Assembly：`beta@2792e691217f5a88078bff479bfde4058a9ced8b`
- 官方插件基线：`main@8bf11605b02a0df8dd01271875f1ec3d182c0d3a`
- 最新审计结果：`QA_FAIL`；EIL-010 保持 RED，#1963 继续处于实现阶段

本文回答一个核心问题：一次请求从 HTTP、MCP 或内部入口进入 1flowbase 后，经过哪些确定阶段，最终如何产生业务结果、流式事件、错误和可审计 Receipt。

### 2026-09-02 exact-SHA GitHub Actions 验收

本轮按照固定 SHA 在 GitHub Actions 分别执行完整 `quality gate(scope=ci)`：

- `beta@2a39c972f05b7a0d8c49efe7a38af0184ec8ebb4`：[run 33593891310](https://github.com/taichuy/1flowbase/actions/runs/33593891310)，workflow `failure`，aggregate `status=failed / exitCode=1`；
- `main@7ef145c33841e58f8dcab5376f17cbb4aaad723d`：[run 33593895083](https://github.com/taichuy/1flowbase/actions/runs/33593895083)，workflow `failure`，aggregate `status=failed / exitCode=1`；
- 两边 React Doctor 都因手工触发未提供 `react_doctor_base` 而失败，这是共同的 workflow 调用配置问题，不能用于归因 beta 产品回归，但按冻结结算规则仍使 workflow 不满足 `conclusion=success`；
- 33 个共同产物 scope 中，main 全部通过，beta 有 9 个失败；main 独有的 `repo-backend-test-plugin-runner` 与 `coverage-backend-plugin-runner` 是 `plugin-runner → RuntimeExtensionHost` 的预期拓扑差异，不计作 beta 普通漏跑。

决定性产品阻断是 beta 在 AI Gateway 全协议环境启动 `api-server` 时发现 12 个 Runtime Model HTTP 路由为 `UNCLASSIFIED` 并 fail closed。它说明此前 `1058 / 472 / 584 / 2 / 0` 的静态/受限 fixture 没有覆盖远端环境中的动态 Runtime Model descriptor。API server 因此没有进入 RuntimeExtensionHost provenance、wire audit、SSE/WebSocket 与 callback retry 的完整运行验证。

此外，beta 三组 Clippy、backend static、log-query contract 与 coverage 门禁相对 main 新增失败；API merged coverage 为 `53.94% < 60%`，storage coverage 为 `49.32% < 65%`，而 main storage coverage 为 `89.97%`。beta 前端临时 Vite 服务超时和 PostgreSQL `XX000` OID 错误更像 CI/fixture 偶发，需与确定性产品和治理阻断分开处理。

因此当前准确结论是：结构迁移和既有受限 fixture 已接近闭合，但全量外部接口迁移尚未完成，迁移后的 AI/Runtime 主路径功能完整性尚未取得 candidate-bound 证明。不得结算 EIL-010。

## 第一性原理

一次后端调用必须能够回答：

```text
调用什么能力？
从哪个协议入口调用？
谁在调用？
是否允许调用？
当前是否可以执行？
由哪个实现和运行实例执行？
最终产生了什么结果？
使用了哪个插件、计划和版本？
```

因此需要区分：

```text
Interface：做什么
Binding：从哪里、通过什么协议调用
Principal：谁在调用
Compiled Plan：本次调用采用哪些策略和实现
Attempt：由哪个具体目标执行
Receipt：实际经历了什么阶段和终态
```

## 统一逻辑架构

所有已接入 Canonical Interface 的请求，无论来自 HTTP、SSE、MCP、Internal 还是 Worker，在协议边界之后都进入同一套逻辑架构：

```mermaid
flowchart TB
    Sources["Current Request Sources<br/>HTTP / SSE / WebSocket / MCP / bounded Internal"]
    Adapters["Protocol Adapters<br/>解析协议、提取短生命周期 Credential、投影结果"]

    subgraph Canonical["Canonical Interface Plane"]
        Resolve["Binding Resolve<br/>binding_id + protocol"]
        Plan["Frozen Compiled Invocation Plan<br/>Definition + Binding + AuthN + AuthZ + Admission + Hooks + Handler"]
        AuthN["PrincipalEstablished<br/>Credential → sealed Principal"]
        AuthZ["Authorized<br/>Core decision → ordered extension vetoes"]
        Admission["Admitted<br/>Core decision → ordered extension vetoes"]
        Before["Prepared<br/>typed Before Hooks"]
        Dispatch["Dispatched<br/>freeze Attempt / Target / Generation"]
        Terminal["Terminal Receipt<br/>Completed / Rejected / Failed / Cancelled"]
    end

    Graph["Boot Snapshot / Effective Extension Graph"] --> Plan
    Sources --> Adapters --> Resolve --> Plan --> AuthN --> AuthZ --> Admission --> Before --> Dispatch
    Dispatch --> Handler["exactly-one Typed Handler"]
    Handler --> App["Application Use Case"] --> Domain["Domain Invariant"]
    Domain --> Execution["Repository / Transaction / Orchestration / RuntimeExecutionPort"]
    Execution --> Post["PostProcessed<br/>After / Failure / Completion"] --> Terminal
    Resolve -. reject / cancel .-> Terminal
    AuthN -. reject / cancel .-> Terminal
    AuthZ -. reject / cancel .-> Terminal
    Admission -. reject / cancel .-> Terminal
    Before -. reject / cancel .-> Terminal
    Terminal --> Projection["Protocol Projection<br/>HTTP / Stream / MCP / Internal Result"]

    Hold["HOLD<br/>Background Worker / Schedule<br/>尚未注册为 Interface"]
    Hold -. future binding .-> Resolve
```

这张图是统一架构。协议差异只存在于 Adapter/Projection，业务差异只存在于 typed Handler 之后。Interface Plane 统一身份、权限、准入、插件阶段、执行计划和终态，不统一 Cookie、HTTP 对象、数据库事务或 Runtime Host。

## 当前迁移状态（不是总架构）

当前后端存在多个入口族。#1944 建立统一生产闭环，#1958 迁移 Compatibility Route Family，#1963 已把剩余外部业务入口装配进同一 Dynamic Interface Registry。不同协议仍保留各自静态 Adapter，但外部业务执行不再保留 Direct Route bypass：

```text
HTTP / SSE / WebSocket / MCP / Internal / Worker
                         │
                         ▼
                 Static Protocol Adapter
                         │
                         │
                         ▼
              Frozen Binding / Compiled Plan
                         │
                         ▼
             AuthN → AuthZ → Admission → Hooks
                         │
                         ▼
                 exactly-one Typed Handler
                         │
                         ▼
              Application / Domain / Runtime
                         │
                         ▼
              Terminal → Protocol Projection
```

统一的不是 Cookie、HTTP Header、MCP JSON 或 Runtime Host，而是协议无关的 Interface 语义和 Invocation Lifecycle。

当前产品候选已经满足该目标结构，但最终交付仍以远端 candidate-bound 门禁结算为准。内部 Background Worker / Schedule 仍保持 HOLD，等待独立的 Internal/System Principal 与 durable retry/ack 决策，不在“全部外部业务接口”范围内。

```text
Final Target
├─ Business Invocation → 100% Canonical Interface Lifecycle
├─ Protocol / Operational Control → 100% explicit classification
├─ UNCLASSIFIED = 0
├─ Business Direct Route bypass = 0
└─ production fallback / dual-run / 双写 = 0
```

### 当前入口到统一生命周期的实际映射

```mermaid
flowchart LR
    subgraph Ingress["Static Protocol Ingress"]
        Public["Public HTTP<br/>login instances / sign-in"]
        Console["Console HTTP<br/>host infrastructure"]
        App["Application HTTP<br/>Native / OpenAI / Anthropic / api-ex"]
        Stream["Streaming<br/>SSE / WebSocket"]
        MCP["MCP JSON-RPC<br/>User API key"]
        Internal["Bounded Internal Binding<br/>host infrastructure"]
    end

    Snapshot["ExtensionBootSnapshot<br/>Effective Graph + Dynamic Interface Registry"]
    Resolve["Frozen Binding Resolve"]
    AuthN["Activated AuthN Factory<br/>sealed Principal"]
    Kernel["InterfaceInvocationKernel<br/>AuthZ → Admission → Hooks"]
    Handler["exactly-one Typed Handler"]
    Target["Application / Domain / RuntimeExecutionPort"]
    Receipt["exactly-one Terminal Receipt"]
    Project["HTTP / SSE / WebSocket / MCP Projection"]

    Public --> Resolve
    Console --> Resolve
    App --> Resolve
    Stream --> Resolve
    MCP --> Resolve
    Internal --> Resolve
    Snapshot --> Resolve
    Resolve --> AuthN --> Kernel --> Handler --> Target --> Receipt --> Project
```

协议 Route 仍是静态的；插件或 Registry 不在请求期间动态创建 Axum Route。启动期先把 Definition、Binding、Authentication activation、Decision、Hook 与 Handler 编译进 `ExtensionBootSnapshot`，请求期只解析并执行冻结计划。

## 统一架构的四个责任平面

```text
┌────────────────────────────────────────────────────────────────────┐
│                         Protocol Adapters                          │
│ HTTP / SSE / WebSocket / MCP / Internal / Worker                  │
│ 解析协议、建立 Principal、投影协议结果                             │
└──────────────────────────────┬─────────────────────────────────────┘
                               │
                               ▼
┌────────────────────────────────────────────────────────────────────┐
│                    Canonical Interface Plane                       │
│                                                                    │
│ Interface Definition                                               │
│       + Protocol Binding                                           │
│       + Principal Profile                                          │
│       + AuthZ / Admission / Extension / Handler                    │
│       = Compiled Invocation Plan                                   │
│                                                                    │
│                Invocation Lifecycle Engine                         │
│                Invocation Receipt                                  │
└──────────────────────────────┬─────────────────────────────────────┘
                               │
                               ▼
┌────────────────────────────────────────────────────────────────────┐
│                         Business Plane                             │
│ Typed Handler → Application Use Case → Domain Invariant            │
└──────────────────────────────┬─────────────────────────────────────┘
                               │
                               ▼
┌────────────────────────────────────────────────────────────────────┐
│                         Execution Plane                            │
│ Repository / Transaction / Orchestration / RuntimeExecutionPort    │
└────────────────────────────────────────────────────────────────────┘
```

当前生产执行链为：

```text
Static Protocol Route
→ Frozen Protocol Binding
→ Activated BuiltIn/Trusted HostExtension Authentication Factory
→ credential → sealed Public/User/Application Principal
→ Compiled Invocation Plan
→ Core Authorization → ordered extension vetoes
→ Core Admission → ordered extension vetoes
→ Before Hooks
→ exactly-one typed Handler
→ After / Failure / Completion
→ Terminal Receipt
→ Protocol Projection
```

### 已验证的生产路径

| 入口族 | Principal / 协议 | 已验证内容 |
| --- | --- | --- |
| Public login instances | `PublicPrincipal` / HTTP | Definition、Binding、AuthN、Handler、DTO/error projection |
| Public sign-in | `PublicPrincipal` / HTTP unary | `AuthKernel`、Session、Terminal Receipt、`Set-Cookie` projection；缺失 Boot Snapshot 时 fail closed |
| Console host infrastructure providers | `UserPrincipal` / HTTP + MCP + Internal | 单一 AuthN owner、Core AuthZ、HostExtension factory、每请求一次 session lookup |
| Application Native | `ApplicationPrincipal` / async、blocking、server-stream | Runtime dispatch、stream event、terminal、attempt/generation 冻结 |
| OpenAI / Anthropic compatibility | `ApplicationPrincipal` / blocking + SSE | frozen compatibility binding、原协议 mapper、Runtime dispatch、error/event/terminal projection |
| Native / Responses WebSocket | `ApplicationPrincipal` / server-stream | socket 只保留 sealed Principal；resume/cancel 与 terminal 进入同一计划 |
| `/api/ex/*` | `UserPrincipal` / HTTP unary | 单一 AuthN/CSRF owner、row scope、sync/async Handler 与 Runtime dispatch |
| MCP User API key | `UserPrincipal` / MCP JSON-RPC | User API key AuthN、canonical result/error/continuation projection |

这些路径证明同一套 contract/lifecycle 可以跨协议工作，不表示所有历史 Route 已经迁移。Internal/background workflow schedule 仍为 `HOLD`，当前 Assembly 没有对应 Interface registration。

## 核心对象

### Interface Definition

定义业务调用语义：

- Interface identity、version 和 owner；
- typed input、output、stream event 和 target error；
- Principal Profile、Authorization Operation 和 scope；
- unary、server stream 或 async ack；
- timeout、cancel、idempotency 与审计策略；
- 允许进入的插件 Extension Point。

Interface 不拥有 HTTP Header、MCP transport、数据库事务或 Runtime Worker。

### Protocol Binding

Binding 定义同一个 Interface 如何暴露到具体协议：

```text
providers.view
├─ HTTP Binding
│  └─ GET /api/console/.../providers
└─ MCP Binding
   └─ tools/call providers_view
```

一次调用必须通过明确的 `binding_id` 解析唯一 Compiled Plan。不能只按 `interface_id` 随意选择第一条 Binding。

### Principal

Principal 是 Authentication Adapter 建立的可信调用身份：

```text
PublicPrincipal
└─ 无凭证，只能调用公开 Interface

UserPrincipal
├─ ActorContext
└─ Cookie Session / User API Key / Server Delegation

ApplicationPrincipal
├─ application_id
├─ api_key_id
├─ workspace_id
└─ authorized ActorContext
```

Cookie、Bearer Token、Session Secret 和 API Key 原文必须在 Authentication Adapter 终止传播。Handler、Receipt 和普通插件只能接收裁剪后的 Principal 或 `PrincipalSummary`。

### Compiled Invocation Plan

Compiled Plan 是发布后的不可变执行说明书，至少冻结：

- Interface Definition 与 Protocol Binding；
- Principal/AuthN、AuthZ 和 Admission Adapter；
- ordered Extension Plan；
- typed Handler；
- Graph、Registry、Binding 和 Plan fingerprint。

它必须由真实注册项确定性编译，不能只是调用方手写一个 fingerprint 字符串。

## 完整 Invocation Lifecycle

```text
┌─────────────────────────────────────────────────────────────────────┐
│                     Interface Invocation Lifecycle                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ① Received                                                         │
│     │  接收并解析来源协议                                           │
│     ▼                                                               │
│  ② Resolved                                                         │
│     │  binding_id → Interface → Compiled Plan                       │
│     ▼                                                               │
│  ③ PrincipalEstablished                                             │
│     │  Credential → Public/User/Application Principal               │
│     ▼                                                               │
│  ④ Authorized                                                       │
│     │  判断调用者是否有资格执行 Operation                           │
│     ▼                                                               │
│  ⑤ Admitted                                                         │
│     │  判断额度、状态、容量与目标可用性                              │
│     ▼                                                               │
│  ⑥ Prepared                                                         │
│     │  Before Hook、参数检查、有限输入修改                           │
│     ▼                                                               │
│  ⑦ Dispatched                                                       │
│     │  冻结 Attempt、Handler、Plugin、Runtime、Worker                │
│     ▼                                                               │
│  ⑧ Executing                                                        │
│     │  Application → Domain → Repository / Runtime                  │
│     ▼                                                               │
│  ⑨ PostProcessed                                                    │
│     │  After Hook 观察 typed output                                 │
│     ▼                                                               │
│  ⑩ Completed | Rejected | Failed | Cancelled                        │
│     │  每次 Invocation 恰好一个 Terminal                            │
│     ▼                                                               │
│  ⑪ Projected                                                        │
│        转换为 HTTP / SSE / WebSocket / MCP 结果                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## 各阶段职责

| 阶段 | Owner | 主要职责 | 禁止事项 |
| --- | --- | --- | --- |
| Received | Protocol Adapter | 协议解析、大小限制、correlation | 不执行业务与权限 |
| Resolved | Interface Registry | 通过 Binding 冻结 Definition 和 Plan | 不按容器顺序猜测 Binding |
| PrincipalEstablished | Authentication Adapter | 建立可信 typed Principal | 不向下传播原始凭证 |
| Authorized | Authorization Port | 判断是否有资格执行 Operation | 不修改业务状态 |
| Admitted | Admission Port | 判断额度、状态、容量和可用性 | 不冒充业务事务 |
| Prepared | Before Plan | typed validation、decision、有限 mutation | 未授权插件不得修改输入 |
| Dispatched | Execution Adapter | 冻结本次 execution attempt 和 target generation | Dispatch 后不得偷偷换版本 |
| Executing | Application/Domain | 执行业务规则、事务、Repository 或 Runtime 调用 | Kernel 不拥有业务事务 |
| PostProcessed | After Plan | 观察 typed output | 不改写已提交结果 |
| Terminal | Kernel | 产生唯一 Completed/Rejected/Failed/Cancelled | 不产生多个终态 |
| Projected | Protocol Adapter | 投影 HTTP/MCP/Stream 响应 | 不反向改变业务真值 |

## 四种终态

```text
Terminal
├─ Completed  业务目标成功完成
├─ Rejected   执行前因 Binding、Contract、AuthN、AuthZ、Admission 被拒绝
├─ Failed     已 Dispatch 或 Execute，但目标执行失败
└─ Cancelled  主动取消或 Deadline 到期
```

`Completed` 不等于 `Projected`。业务可能已经成功提交，但 HTTP 序列化或网络发送失败；此时不能把业务状态伪装成未发生。

## Resolve-time 与 Dispatch-time 冻结

一次 Invocation 有两次不同的时间冻结。

```text
Resolve-time Pin
├─ Interface Version
├─ Binding ID
├─ Graph / Registry Fingerprint
└─ Extension Plan Fingerprint

Dispatch-time Pin
├─ Attempt ID
├─ Handler / Target
├─ Plugin / Artifact Version
├─ Runtime Generation
└─ Worker Generation
```

插件或 Runtime 升级后：

- 尚未 Dispatch 的新 Attempt 可以选择已经 Ready 的新 generation；
- 已经 Dispatch 的 Attempt 继续使用原 generation，直到完成、失败或取消；
- retry 创建新的 Attempt，不能复用旧 Attempt ID。

## 插件在生命周期中的位置

```text
Received
   │
Resolved             ← interface.definition
   │
PrincipalEstablished ← interface.authentication_adapter（可信 Host）
   │
Authorized           ← interface.authorization
   │
Admitted             ← interface.admission
   │
Prepared             ← interface.before
   │
Dispatched
   │
Executing            ← interface.handler
   │
PostProcessed        ← interface.after
   │
Failed               ← interface.failure
   │
Terminal             ← interface.completion
   │
Projected
```

每项插件贡献必须声明：

- plugin identity 与 version；
- Interface point/phase 与 contract version；
- scope、permission 和 ordering；
- mutation、failure 和 delivery semantics；
- artifact/runtime generation；
- 允许接收的 typed facts。

这组 point/phase 是插件的空间坐标；Graph、version、generation、invocation 和 attempt identity 是插件的时间坐标。

## Interface Completion 与 Domain Event

两者不能合并：

```text
Interface Completion
└─ 本次调用到达什么终态

Domain Event / Outbox
└─ 哪个领域事实已经在事务中提交，并需要可靠投递
```

请求失败不代表已提交的领域事实不存在；请求成功也不自动代表所有异步事件已经投递。

## 架构不变量

1. 一个 Binding 唯一解析一个 Compiled Invocation Plan。
2. Binding protocol 必须与请求来源协议一致，否则 fail closed。
3. 原始凭证不进入 Handler、Application、Receipt 或普通插件。
4. Interface Kernel 不持有 Store、Repository、Runtime Host 或业务事务。
5. Extension Registration 必须真正进入 Effective Graph、Compiled Plan 和执行链。
6. Dispatch 后不能覆盖 attempt 的 target 或 generation。
7. stream event 与 terminal 分离，并且恰好一个 terminal。
8. Interface Completion 不冒充 Domain Event 或 Outbox delivery truth。
9. 迁移前后必须保持外部 API、权限、数据、Runtime 和插件行为等价。

## 当前实施说明

#1944 与 #1958 已不再只是目标类型设计，下列链路已进入生产 Composition Root：

- Kernel 按明确 `binding_id` 和 protocol 解析冻结 Plan；
- Public、User、Application Principal 由激活的 Authentication factory 产生，原始 credential 不进入 Handler、Receipt 或普通插件；
- Authorization、Admission、Hook 和 exactly-one Handler 从 Registry 发布为可执行计划；
- Runtime/SSE 执行冻结 attempt 和 generation，stream event 与 exactly-one terminal 分离；
- Receipt 保留 Binding、Plan、Attempt 和 generation 等真实执行身份；
- Trusted HostExtension Authentication 已完成 manifest → Effective Graph → native factory catalog → Registry → static Route 闭环；
- 缺失、多余、重复或 identity/contract 不匹配在 Router/Catalog publish 前 fail closed。
- OpenAI Chat/Responses/Compact、Anthropic Messages、SSE、Native/Responses WebSocket 已进入 frozen compatibility bindings；
- Public sign-in 已进入 typed unary mutation，Cookie 只在 Terminal Receipt 之后由 HTTP Route 投影；
- `/api/ex/*` 已进入 User Principal typed Handler，旧的重复 session/CSRF owner 已删除；
- raw bearer stream wrapper、Route-local compatibility executor、WebSocket credential-to-header 旁路不再进入生产编译。

仍需区分两件事：

1. **架构闭环已实现**：Canonical Interface 已有真实生产路径和集中 QA 证据。
2. **Compatibility Route Family 已迁移**：#1958 覆盖的 blocking、SSE、WebSocket、Public sign-in 和 `/api/ex/*` 已完成等价切换。
3. **全量 Route 迁移仍未声称完成**：不在 Coverage Inventory 的旧 Route 保留原有 middleware/Service 链；Internal/background workflow schedule 继续 `HOLD`。

## 当前代码模块与依赖方向

```mermaid
flowchart TB
    Router["api-server Router / Protocol Routes"]
    Boot["api-server ExtensionBootSnapshot<br/>Composition Root"]
    Runtime["interface-runtime<br/>Definition / Binding / Registry / Kernel / Receipt"]
    Access["access-control + Authentication Ports"]
    Adapter["Typed Handler Adapters"]
    Control["control-plane / Application Services"]
    Domain["domain"]
    Repo["control-plane-contracts<br/>Repository Ports"]
    Storage["storage-durable-postgres"]
    Orch["orchestration-runtime"]
    RuntimePort["runtime-core<br/>RuntimeExecutionPort"]
    Host["runtime-extension-host<br/>InProcess Backend"]
    Plugin["plugin-framework<br/>Effective Extension Graph"]

    Plugin --> Boot
    Boot --> Router
    Boot --> Runtime
    Router --> Runtime
    Runtime --> Access
    Runtime --> Adapter
    Adapter --> Control
    Control --> Domain
    Control --> Repo
    Storage --> Repo
    Control --> Orch
    Orch --> RuntimePort
    Host --> RuntimePort
```

依赖不变量：

- `interface-runtime` 不依赖 Axum、Control Plane 实现、Storage、Plugin Framework 或 Runtime Host；
- Route/Protocol Adapter 不直接持有 PostgreSQL Store、Host Registry 或 Runtime Host 内部类型；
- `control-plane` 持有业务状态与事务入口，不解析 Cookie、SSE 或 MCP transport；
- Orchestration 只持有 `RuntimeExecutionPort`，完整 Runtime Backend 只在 `api-server` Composition Root exactly-one 绑定；
- `RuntimeExtensionHost` 是当前唯一 InProcess Runtime 真值，未来 Remote Backend 只能替换 Composition Root binding；
- `compile_extension_boot_snapshot` 是 api-server Composition Root/integration helper，不是 Plugin SDK 或跨 crate 通用 Port。

## 最新完成证据

- #1944：Canonical Interface Definition、Binding、Principal、AuthN/AuthZ/Admission、Hook、Handler 与 Receipt 生产闭环；
- #1958：Compatibility Route Family 功能等价迁移；
- 最终被测产品 Assembly：`beta@d5620f942eef6e9c5c770eaa3a471cd3f40f4ee6`；
- API Server：1215/1215，Frontstage 7/7，Health 4/4；
- 有效登录：200 + CSRF token + `Set-Cookie`；无效登录：401 且无 Cookie；缺少 Boot Snapshot：500 且无 Cookie；
- 最终 settled QA：20 direct PASS + 1 `PASS_WITH_EXACT_RERUN`，0 product failures，0 unrun，2551/0；
- CIM-AC-001～CIM-AC-012 均为 candidate GREEN；
- `SAME_ROOT_RECURRED=NO`。

正式证据以 #1944、#1958、`docs/architecture/1944-interface-lifecycle-assembly-receipt.md`、`docs/architecture/1958-compatibility-interface-migration-assembly-receipt.md` 与上述冻结 Assembly 为准。
