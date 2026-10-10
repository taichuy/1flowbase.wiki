# 请求架构旧版参考

本页保留2026-10-10同步前的页面内容，包含旧图示与目标表述，不作为当前实现契约。请使用[当前请求架构](Request-Architecture-and-Invocation-Lifecycle-CN)。

# 请求架构与 Interface Invocation 生命周期

本文回答一个核心问题：一次请求从 HTTP、MCP 或内部入口进入 1flowbase 后，经过哪些确定阶段，最终如何产生业务结果、流式事件、错误和可审计 Receipt。

> [!NOTE]
> 本文只描述长期架构、责任边界和不变量。代码覆盖、候选版本、迁移进度与验收结果属于阶段性事实，由 Issue、Assembly Receipt 和质量门禁承载。

## 成品目标与建设顺序

1flowbase 以业务 Interface 作为统一能力契约：人类通过 GUI 发起 HTTP 等调用，AI Agent 通过 MCP/WebMCP 发起调用。两者调用同一业务意图时，遵守同一核心权限、业务规则、执行计划与终态语义；不要求协议编码、响应包装或调用 ID 完全相同。

本文定义目标成品，不表示当前源码已经全部实现或验收通过。建设与验收分成两个有先后依赖的阶段：

| 阶段 | 成品职责 | 完成依据 |
| --- | --- | --- |
| 第一阶段：接口生命周期管理 | 所有业务入口统一管理；Interface/Binding/Principal/Plan/Attempt/Receipt 职责明确；阶段、扩展契约、执行顺序、核心权限、冻结身份与有界终态正确 | 接口层真实入口与状态路径证据；空计划及已绑定计划的执行契约；HTTP/MCP 核心业务等价 |
| 第二阶段：三级插件可时空组合性开放 | HostExtension、RuntimeExtension、CapabilityPlugin 在各自允许的边界内声明、加载、绑定、组合与执行；审计权限、依赖、版本、隔离和运行时身份 | 真实插件从声明到执行的装配证据，以及合法/非法组合、启停升级和在途调用隔离证据 |

第一阶段提供稳定的承载契约，第二阶段验证插件开放是否真正满足这些契约。接口生命周期完整，不能单独推出插件加载开放完整；某个业务接口尚无真实插件装配，也不能单独推出其生命周期不完整。

```text
第一阶段：定义并兑现统一接口生命周期
  Interface + Binding + Core policy + Extension points + Frozen Plan + Receipt
                                  │
                                  ▼
第二阶段：在已有契约上开放并审计三级插件的空间与时间组合
  Plugin declaration → Loader / activation → Graph / Registry → Invocation
```

### 第一阶段的成品判据

- 实际外部 Endpoint 与装配 Inventory 同源且完全覆盖；每个业务入口唯一解析 Binding/Plan，控制入口显式分类，无业务旁路。
- GUI/HTTP、MCP/WebMCP 对等价意图、身份、权限、初始业务状态和配置产生等价业务结果与副作用；多层调用保留各自调用身份和可关联关系，外层生命周期不能被下游调用替代。
- 生命周期开放点已有清晰的 typed contract、能力权限、事实可见性和执行顺序。允许空扩展计划；有适用且已绑定的执行计划时，调用方不能绕过、替换或静默忽略它。
- Core Authorization / Admission 先执行，扩展只能进一步收缩许可；拒绝后不得继续执行业务 Handler。是否开放某种插件到某个节点，由第二阶段结合插件类别审计，不因节点存在而自动开放。
- 每次调用固定 Registry/Graph/Plan，Dispatch 后固定 Attempt/Target；在途调用不得混入另一快照中的实现或策略。
- 正常成功、业务失败、认证/授权拒绝、取消、超时均有准确的阶段和终态记录；认证拒绝的身份缺失、收尾执行状态、协议投影和业务提交边界必须如实表达。
- unary 和 stream 遵守相同终态规则；收尾有独立总预算和明确等待 owner，observer 故障不能覆盖主结果。

这些判据不要求为验证接口管理而新建插件 manifest、加载器或特定业务插件；真实三级插件装配与组合证明留到第二阶段。既有执行机制可用受控注册的 plan 验证，但该证据只能证明接口契约，不能冒充生产插件加载证明。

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

成品中所有业务外部入口必须进入 Canonical Interface；HTTP、SSE、WebSocket、MCP/WebMCP，以及按契约接入的 Internal/Worker 调用，在协议边界之后采用同一套逻辑架构。内部调用的覆盖集合、持久重试与调度责任另行明确，不能由这张逻辑图推导为已经全量接入：

```mermaid
flowchart TB
    Sources["Request Sources<br/>HTTP / SSE / WebSocket / MCP / Internal"]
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
    Execution --> Outcome{"Target outcome"}
    Outcome -->|success| After["PostProcessed<br/>After Hooks"]
    Outcome -->|failed / rejected| Failure["Failure Hooks"]
    Outcome -->|cancelled| Completion["Completion Hooks<br/>observe intended terminal"]
    After --> Completion
    Failure --> Completion
    Completion --> Terminal
    Resolve -. unresolved binding / activation .-> Ingress["Ingress Diagnostic<br/>safe classification + correlation; no fabricated Principal"]
    AuthN -. reject / cancel .-> Completion
    AuthZ -. reject / cancel .-> Completion
    Admission -. reject / cancel .-> Completion
    Before -. reject / cancel .-> Completion
    Terminal --> Projection["Protocol Projection<br/>HTTP / Stream / MCP / Internal Result"]
```

这张图是统一架构。协议差异只存在于 Adapter/Projection，业务差异只存在于 typed Handler 之后。Interface Plane 统一身份、权限、准入、插件阶段、执行计划和终态，不统一 Cookie、HTTP 对象、数据库事务或 Runtime Host。

## External Endpoint Coverage Contract

不同协议保留各自静态 Adapter，但所有外部 Endpoint 必须进入同一个可计算 Inventory，并满足以下分类规则：

```text
HTTP / SSE / WebSocket / MCP / Internal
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

```text
Coverage Invariants
├─ Business Invocation → 100% Canonical Interface Lifecycle
├─ Protocol / Operational Control → 100% explicit classification
├─ UNCLASSIFIED = 0
├─ Business Direct Route bypass = 0
└─ production fallback / dual-run / 双写 = 0
```

真实 Router 的构造声明必须同时产出实际 Endpoint Inventory；受控 merge/nest 也必须携带对应 Inventory，不能维护一份与挂载脱离的手写清单。再以 OpenAPI、动态 descriptor、MCP method 与冻结 Registry 交叉校验，不能只扫描其中一个投影。

```text
ActualEndpoints = Business ⊎ ProtocolControl ⊎ OperationalControl
Business Endpoint → exactly-one Binding → exactly-one Compiled Plan
```

这里的集合关系是覆盖与互斥分类约束，不表示每个 Interface 只能有一个 Binding。任何未知 Endpoint、未知 Binding、重复来源或业务/控制分类冲突都必须在发布前 fail closed。Protocol / Operational Control 只能进入显式有限 allowlist，不能借控制分类绕过业务生命周期。

协议 Route 是静态 Adapter；插件或 Registry 不在请求期间动态创建 Route。启动期把 Definition、Binding、Authentication activation、Decision、Hook 与 Handler 编译进冻结 Snapshot，请求期只解析并执行计划。

## 统一架构的四个责任平面

```text
┌────────────────────────────────────────────────────────────────────┐
│                         Protocol Adapters                          │
│ HTTP / SSE / WebSocket / MCP / bounded Internal                  │
│ 解析协议、提取短生命周期 Credential、投影协议结果                   │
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

规范执行链为：

```text
Static Protocol Route
→ Frozen Protocol Binding
→ Frozen Compiled Invocation Plan + Authentication activation
→ correlated invocation-attempt identity
→ Activated BuiltIn/Trusted HostExtension Authentication Factory
→ credential → sealed Public/User/Application Principal
→ Core Authorization → ordered extension vetoes
→ Core Admission → ordered extension vetoes
→ Before Hooks
→ exactly-one typed Handler
→ success: After Hooks
  failed/rejected: Failure Hooks
→ Completion Hooks（观察预定终态）
→ Terminal Receipt
→ Protocol Projection
```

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

### 认证拒绝与入口诊断

Binding 和对应 authentication activation 成功解析后，认证 owner 在认证前建立关联 invocation-attempt identity。认证成功时，后续业务 Invocation 沿用该身份；认证拒绝时，记录安全的阶段、时间、稳定错误分类、冻结 Binding/Interface/Plan/Graph/Registry/activation 身份，并执行适用的已冻结 Completion 观察。

认证未成功，Principal 必须明确为未建立；不能伪造 PublicPrincipal、UserPrincipal 或空 Actor 来补齐 Receipt。原始 credential、Cookie/Header、API Key 和敏感错误原文不进入 Kernel、Receipt 或普通插件。拒绝记录必须实际发布到宿主观察渠道，不能仅构造一个随即丢弃的对象；现有协议错误投影仍由 Adapter 负责。

无法解析 Binding/activation、协议语法错误及认证 bootstrap 使用明确的 ingress diagnostic 和关联信息；它们不冒充已经建立业务身份与执行计划的 Invocation。已认证的委托或 WebSocket 身份可以依既有契约复用，但不得绕过本应执行的委托裁决；不同消息/调用仍有独立 Invocation identity。

### 同一 HTTP 入口的执行变体选择

认证 attempt 与业务 Invocation 共用关联身份，但不能把协议投影方式直接当作业务执行模式。例如 Compact 可以执行 unary 后投影 SSE；同一请求中的有效工具回调仍优先走原来的 streaming resume，失效回调才按既有规则回落到 Compact。

认证 owner 在处理凭证前冻结入口候选 Binding、authentication activation 与 Registry snapshot。若协议既有规则必须读取已认证主体的上下文才能决定执行变体，宿主可在构造业务 Envelope、进入 Kernel Resolved 之前，消费成功的认证 attempt 选择最终变体。选择只能发生在同一冻结 snapshot 中，必须保持同一 HTTP method 和 route template、完整 authentication activation/adapter、authentication policy、Principal profile 与 input contract；未知 Binding、不同入口或不同认证配置均 fail closed。不得以当前可变 Registry 重新解析，不重复认证，不退回无关联的 Principal-only Envelope。

认证失败依入口候选的冻结计划记录拒绝；成功沿用同一 invocation lineage，并由最终 Binding 对应的完整计划执行 Core AuthZ、Admission、扩展和 Handler。选择结束后的业务 Envelope、Resolved Plan 和 Dispatched Target 不可再切换。这里不是插件开放节点，也不授权更换权限策略、吞掉已绑定扩展或修改 API 输入输出。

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

业务 Kernel 的 `PrincipalEstablished` 阶段确认可信主体及其认证配置；宿主前置认证 attempt 已完成的凭证验证不重复执行。同一 HTTP 入口的受限变体选择必须在业务 `Resolved` 前完成，不能改写已经解析或执行中的业务计划。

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

`Completed` 不等于 `Projected`，`Projected` 也不等于客户端已收到或 Outbox subscriber 已确认。业务可能已经成功提交，但 HTTP 序列化或网络发送失败；此时不能把业务状态伪装成未发生。

在适用收尾 Hook 执行前确定主结果；最终 Receipt 汇总终态与收尾证据。认证拒绝的保证起点和未解析入口的诊断边界见“认证拒绝与入口诊断”，不能因 Rejected 分类而捏造已解析的业务计划。

## 有界 Finalization

After、Failure、Completion 是调用结束后的观察与收尾，和业务执行的 cancellation/deadline 分开控制：

- 每次 Invocation 的适用收尾 Hook 共享独立的 **1,000 ms 总预算**，不是每个 Hook 各得 1,000 ms。
- 业务已经取消或超时，仍允许快速 Completion 在收尾预算内执行；不能因复用已取消的业务控制信号而完全不 poll 收尾。
- 每个适用观察 Hook 记录 identity、point，以及 `Executed / Failed / TimedOut / NotRun` 和安全原因。预算耗尽后的剩余 Hook 标为 NotRun，不能报告全部成功。
- After/Failure/Completion 的失败、panic 或超时不覆盖已经确定的业务结果与主终态；Before/Authorization/Admission 的否决仍属于执行前控制语义。
- 宿主调用/流式生命周期 owner 显式持有并等待收尾；不能丢弃任务句柄后仍宣称监督完成。stream 的事件、终态和 Completion 等待关系明确，未完成的观察不能伪造执行证据。
- 该时间界限依赖受信 native 异步实现配合调度；不承诺对阻塞线程无限占用的代码强制抢占，也不承诺进程强杀后 Hook 仍执行。需要可靠交付的业务副作用交给真实事务与 Outbox。

## Output、Error 与协议投影

Canonical Interface 必须先形成协议无关的结果，再由 Binding 投影到 HTTP、SSE、WebSocket 或 MCP：

```text
Canonical Invocation Result
├─ Unary Output
├─ Stream Events + exactly-one Terminal
├─ Target Error
│  └─ 业务目标在 Interface contract 中声明的 typed error
└─ Platform Failure
   ├─ unknown_binding / contract_mismatch
   ├─ authentication / authorization / admission rejected
   ├─ deadline_elapsed / cancelled
   └─ target_unavailable

Protocol Projection
├─ HTTP status / response body
├─ SSE event / terminal event
├─ WebSocket frame
└─ MCP result / error code
```

HTTP status、SSE event name 与 MCP error code 不是 canonical error identity。Target Error 和 Platform Failure 必须先稳定分类，再由对应 Binding 投影；敏感 output/error 字段按照 canonical policy 在日志与协议边界统一脱敏。Projection 失败不会反向改写已经形成的 Terminal Receipt 或已提交的业务事实。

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

这里定义的是身份不变量：retry 必须产生新的 Attempt ID 和递增 ordinal，不得覆盖已 Dispatch 的 Attempt。本页不据此宣称 Kernel 已拥有 durable retry 调度或多 Attempt 历史聚合；Background Workflow / Schedule 的 durable retry/ack 由其调度与持久执行 owner 另行定义、实现和验收，不属于接口生命周期管理自动提供的保证。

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
   ├─ success ───────→ PostProcessed ← interface.after
   ├─ failed/rejected→ FailureObserved ← interface.failure
   └─ cancelled
             │
             ▼
CompletionObserved   ← interface.completion（观察所有预定终态）
             │
             ▼
Terminal Receipt → Projected
```

上述九个 Extension Point 是接口层已有的扩展坐标；节点存在不等于三类插件都可在该节点任意执行。接口管理负责契约、合法绑定与执行，插件开放负责将真实声明和实现装配进去。

```text
没有插件配置 / 合法空扩展计划 → 正常执行核心生命周期
已绑定且适用的执行计划       → 必须按冻结顺序执行或明确记录未执行原因
声明存在但实现缺失 / 不合法   → 在其装配边界 fail closed，不能静默当作空计划
```

第二阶段中，每项开放的插件贡献必须按其类别和能力声明：

- plugin identity 与 version；
- Interface point/phase 与 contract version；
- scope、permission 和 ordering；
- mutation、failure 和 delivery semantics；
- artifact/runtime generation；
- 允许接收的 typed facts。

这组 point/phase，以及目标 Interface、scope、能力权限和隔离边界，是插件的空间坐标；Graph、version、generation、invocation 和 attempt identity 是插件的时间坐标。

第二阶段分别审计 HostExtension（可信宿主能力）、RuntimeExtension（已注册 runtime slot）和 CapabilityPlugin（用户显式选择的能力）的合法位置与组合。三类插件不等价，也不自动获得同一组权限、凭证事实、Hook 或执行方式。审计从真实 declaration → loader/activation → graph/registry → invocation 取证，并覆盖依赖顺序、冲突、停用、版本切换与在途快照隔离。native HostExtension 的 restart-scoped 管理不因快照测试而变成 Rust 热卸载承诺。

第一阶段的成品验收不以“所有业务接口都配置了真实插件”为前提；第二阶段发现装配缺口时，在插件开放范围内处理，不能反向把空计划视为接口生命周期缺陷。

## Interface Completion 与 Domain Event

两者不能合并：

```text
Interface Completion
└─ 本次调用到达什么终态

Domain Event / Outbox
└─ 哪个领域事实已经在事务中提交，并需要可靠投递
```

请求失败不代表已提交的领域事实不存在；请求成功也不自动代表所有异步事件已经投递。

```text
Invocation terminal × Business commit/rollback × Delivery/ack
Cancelled ≠ RolledBack
Committed ⇏ Delivered
Completion ≠ Subscriber acknowledgement
```

这是三个独立状态维度，不是把一个终态字段扩充成全局业务真值。事务 owner 保证业务变更和所需 Outbox fact 的原子性；Kernel 不查询数据库猜测是否提交。Outbox 的 lease/retry/去重/每订阅者 ack 及 PluginData 的局部幂等另有各自 owner；它们不自动产生全接口幂等或端到端 exactly-once。当前接口管理应证明这些责任没有混淆，完整插件投递与组合机制在对应阶段审计。

## 架构不变量

1. 一个 Binding 唯一解析一个 Compiled Invocation Plan。
2. Binding protocol 必须与请求来源协议一致，否则 fail closed。
3. 原始凭证不进入 Handler、Application、Receipt 或普通插件。
4. Interface Kernel 不持有 Store、Repository、Runtime Host 或业务事务。
5. 适用且已绑定的 Extension Registration 必须进入对应冻结 Plan 和执行链，或有明确未执行原因；空扩展计划合法，声明/实现不一致不得静默降级为空计划。
6. Dispatch 后不能覆盖 attempt 的 target 或 generation。
7. stream event 与 terminal 分离，并且恰好一个 terminal。
8. Interface Completion 不冒充 Domain Event 或 Outbox delivery truth。
9. 迁移前后必须保持外部 API、权限、数据、Runtime 和既有插件行为等价；新增开放契约在其所属阶段单独定义。
10. 收尾预算独立于业务取消/超时；observer 故障不覆盖主结果，不伪造执行证据。
11. 接口管理成品与三级插件开放成品分别验收；目标规范、源码实现和候选验收结果不能互相替代。

## 模块责任与依赖方向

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
- `RuntimeExtensionHost` 是 InProcess Runtime 的唯一真值，Remote Backend 只能替换 Composition Root binding；
- `compile_extension_boot_snapshot` 是 api-server Composition Root/integration helper，不是 Plugin SDK 或跨 crate 通用 Port。

上级目录：[1flowbase 架构目录](Architecture-CN)。
