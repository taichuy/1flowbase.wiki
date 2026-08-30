# 请求架构与 Interface Invocation 生命周期

## 文档状态

- 语言：中文
- 架构状态：Canonical Interface 生产闭环已在 `beta` 实现；全量旧 Route 按等价证据逐步迁移
- 关联议题：[#1944 请求生命周期、Extension Space、Runtime 与依赖全景](https://github.com/taichuy/1flowbase/issues/1944)
- 上级目录：[1flowbase 架构目录](Architecture-CN)
- 产品 Assembly：`beta@50bf34b87108af8bbd65bf54bc1aee3c8bd7cb6a`
- Fresh QA Assembly：`beta@c6728eebd509da8cd6866b00663ca5fc97d68bcc`
- 审计结果：`REVIEW_PASS`，Blocking/High/Medium 均为 0

本文回答一个核心问题：一次请求从 HTTP、MCP 或内部入口进入 1flowbase 后，经过哪些确定阶段，最终如何产生业务结果、流式事件、错误和可审计 Receipt。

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
    Sources["Request Sources<br/>HTTP / SSE / WebSocket / MCP / Internal / Worker"]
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
```

这张图是统一架构。协议差异只存在于 Adapter/Projection，业务差异只存在于 typed Handler 之后。Interface Plane 统一身份、权限、准入、插件阶段、执行计划和终态，不统一 Cookie、HTTP 对象、数据库事务或 Runtime Host。

## 当前迁移状态（不是总架构）

当前后端存在多个入口族。已迁移路径共享 Canonical Interface 语义和 Invocation Lifecycle；尚未迁移的 Route 继续使用原有兼容链，并非所有请求已经合并成同一个物理函数：

```text
HTTP / SSE / WebSocket / MCP / Internal / Worker
                         │
                         ▼
                 Static Protocol Adapter
                         │
              ┌────────────┴────────────┐
              ▼                         ▼
   已迁移 Canonical Path          未迁移 Compatibility Path
   Frozen Binding / Plan          原 middleware / Route / Service
              │                         │
              ▼                         │
 AuthN → AuthZ → Admission → Hooks      │
              │                         │
              ▼                         ▼
      Typed Handler ───────────────→ Application / Domain / Runtime
                                                │
                                                ▼
                              Terminal/Result → Protocol Projection
```

统一的不是 Cookie、HTTP Header、MCP JSON 或 Runtime Host，而是协议无关的 Interface 语义和 Invocation Lifecycle。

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

### 已验证的四类生产路径

| 入口族 | Principal / 协议 | 已验证内容 |
| --- | --- | --- |
| Public login instances | `PublicPrincipal` / HTTP | Definition、Binding、AuthN、Handler、DTO/error projection |
| Console host infrastructure providers | `UserPrincipal` / HTTP + MCP + Internal | 单一 AuthN owner、Core AuthZ、HostExtension factory、每请求一次 session lookup |
| Application Native | `ApplicationPrincipal` / async、blocking、server-stream | Runtime dispatch、stream event、terminal、attempt/generation 冻结 |
| MCP User API key | `UserPrincipal` / MCP JSON-RPC | User API key AuthN、canonical result/error/continuation projection |

这四类路径证明同一套 contract/lifecycle 可以跨协议工作，不表示所有历史 Route 已经迁移。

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

#1944 已不再只是目标类型设计，下列链路已进入生产 Composition Root：

- Kernel 按明确 `binding_id` 和 protocol 解析冻结 Plan；
- Public、User、Application Principal 由激活的 Authentication factory 产生，原始 credential 不进入 Handler、Receipt 或普通插件；
- Authorization、Admission、Hook 和 exactly-one Handler 从 Registry 发布为可执行计划；
- Runtime/SSE 执行冻结 attempt 和 generation，stream event 与 exactly-one terminal 分离；
- Receipt 保留 Binding、Plan、Attempt 和 generation 等真实执行身份；
- Trusted HostExtension Authentication 已完成 manifest → Effective Graph → native factory catalog → Registry → static Route 闭环；
- 缺失、多余、重复或 identity/contract 不匹配在 Router/Catalog publish 前 fail closed。

仍需区分两件事：

1. **架构闭环已实现**：Canonical Interface 已有真实生产路径和集中 QA 证据。
2. **全量 Route 迁移未声称完成**：未迁移 Route 保留原有 middleware/Service 链，后续必须继续证明功能等价后再切换。

完成证据以 #1944、`docs/architecture/1944-interface-lifecycle-assembly-receipt.md` 与冻结 QA Assembly 为准。
