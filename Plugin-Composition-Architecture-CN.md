# 插件组合架构：当前实现、生命周期与事件

[← 返回架构目录](Architecture-CN) · [插件扩展总览](Plugin-Extensions-CN) · [接口调用生命周期](Request-Architecture-and-Invocation-Lifecycle-CN)

> [!NOTE]
> **当前实现与覆盖边界 · 2026-09-09**
> 本页已由目标预览更新为源码事实说明。**Root #2007 批准的有限组合链路已完成并通过集中验收；原图表达的通用插件平台愿景尚未全部实现。** 不能把有限链路通过理解为所有接口、任意事件与前端贡献都已统一接入。
>
> 源码核对基线：`ce355a56a4a3ec91acc627b5691daf06814c1225`。已完成的集中测试绑定 `2143c8d45676178b754376d6b8f4b552ad7a2b7d`，不是当前整个提交的新一轮测试。本轮核对的多贡献清单、授权、受管装配、Hook 内核、事件交付和安装历史治理关键文件相对该测试候选未变。

## 1. 原预期完成到哪一步

| 原预期 | 当前判断 | 代码事实与边界 |
| --- | --- | --- |
| HostExtension 与受管插件两种治理边界 | 已落地 | HostExtension 可信启动、随宿主重启；旧 RuntimeExtension / CapabilityPlugin 名称与输入分类保留 |
| 同包多贡献、逐贡献执行绑定 | 已落地 | v2 清单包含贡献声明与 `execution_bindings`，正式安装路径校验贡献与绑定；不等于所有贡献类型都有完整执行器 |
| 注册、依赖、数量、顺序与快照编译 | 已落地 | 复用类型化图、确定性拓扑排序和 Registry 快照；候选需权限与执行绑定就绪才能发布 |
| 权限不由插件自授 | 已落地 | 持久逐贡献授权、撤销和修订；宿主以当前授权检查执行，不能把 manifest 当 grant |
| 接口生命周期接入 | 有限完成 | 正式开放 `model_definitions.create` 的六个受管阶段；不自动开放所有接口 |
| 插件自行定义事件并相互订阅 | 有限完成 | 固定 Create → A → B/C 链；事件定义、发布者及部分数据权限仍有明确的宿主白名单 |
| 可靠通知、幂等、旧 ACK 拒绝 | 有限完成 | Outbox、逐订阅投递、独立 claim、幂等写入与回执事务；不保证任意外部服务 exactly-once |
| 升级、停用、精确恢复、旧资源退出 | 有限完成 | 新旧快照分开，冻结目标不可偷换；缺旧图或权限时暂停；积压会阻止清理 |
| 所有供应商、节点、前端组件走同一新总线 | 未完成统一接入验收 | 旧契约继续工作；存在声明类型不能证明已完成所有运行与前端挂载路径 |
| 新插件只声明、实现、安装，宿主无需按名字处理 | 尚未对任意贡献成立 | 受管事件仍检查 `acme.composition-a` 及 B/C 的固定契约，新增任意事件需要宿主扩展 |
| Rust native 反复热卸载、跨重启自动恢复所有旧处理器 | 不在本次完成范围 | HostExtension 仍按重启管理；无法重建旧执行身份时明确拒绝恢复 |

“有限完成”表示真实安装、授权、执行与故障场景已经闭合，并非只有接口占位；限制在于开放集合与验证范围。[源码入口见第 8 节](#8-源码与验收证据)。

## 2. 当前总览：共享组合机制，保留各执行 owner

```mermaid
flowchart TB
    HOST["HostExtension<br/>可信启动装配 · 重启边界"]
    PKG["v2 受管包<br/>多贡献声明与逐贡献执行绑定"]
    FACT["宿主持久事实<br/>安装 · 工作区分配<br/>逐贡献授权与撤销修订"]
    GRAPH["Extension Bus<br/>类型 · 依赖 · 顺序 · 权限校验"]
    PLAN["候选编译与完整发布<br/>Graph / Registry / 执行身份"]
    HOOK["Interface Kernel<br/>当前受管入口：Create 六阶段"]
    WORKER["RuntimeExtensionHost<br/>真实 SDK worker 与进程资源"]
    EVENT["Outbox 与事件交付器<br/>当前链路：Create → A → B/C"]
    DATA["业务 / PluginData 事务 owner"]
    LEGACY["既有 Provider、节点与前端贡献<br/>各自契约继续工作<br/>不宣称全部迁入新受管总线"]

    HOST --> GRAPH
    PKG --> GRAPH
    FACT --> GRAPH
    GRAPH --> PLAN
    PLAN --> HOOK
    PLAN --> EVENT
    HOOK --> WORKER
    EVENT --> WORKER
    EVENT --> DATA
    LEGACY -. "Provider 等运行时能力" .-> WORKER

    classDef control fill:#ccfbf1,stroke:#0d9488,color:#134e4a;
    classDef execute fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef legacy fill:#f1f5f9,stroke:#64748b,color:#0f172a;
    class FACT,GRAPH,PLAN control;
    class HOOK,WORKER,EVENT,DATA execute;
    class HOST,LEGACY legacy;
```

本图表达当前职责，不要求增加独立总线服务或消息中间件。Extension Bus 协调声明、权限、绑定与快照；业务事务、子进程资源和持久投递仍各有真实 owner。

原来的三个名称仍有意义：`HostExtension` 表示可信宿主扩展；`RuntimeExtension`、`CapabilityPlugin` 保留各自既有分类和入口。新架构把贡献、执行方式和作用域分开建模，没有批量改写旧配置。

普通模型供应商继续使用 **v1 manifest + `1flowbase.provider/v2`**。新受管多贡献包采用 v2 manifest 与 `1flowbase.extension-bus/v1`，两种版本不是互相替换的同一层协议。

## 3. 多贡献与授权：安装成功不等于可以执行

```text
正式包安装
  → 校验 module / contribution / execution binding
  → 分配工作区
  → 保存独立贡献的宿主授权
  → 编译候选图并准备执行绑定
  → 检查候选仍满足当前权限和版本
  → 完整发布有效计划
```

同一个包中，每项贡献有自己的处理器、执行绑定、所需权限和作用域。不能将贡献甲获得的权限并入贡献乙，也不能凭旧快照、旧 claim 或已入队事件恢复被撤销的权限。

当前清单也能表达节点、前端区块、依赖和数据模型等 payload 引用；**清单能表达不等于任意组合已具备端到端运行证据**。本次真实受管闭合以 Create Hook、声明式自有数据及 A/B/C 事件处理为主。

宿主提供独立的贡献授权查询、授予、撤销，以及执行状态、恢复和退休操作。它们使用各自 console operation；旧的配置权限不能代替这些治理权限。

## 4. 接口调用：主业务先产生结果，再选择回调

当前正式受管入口是创建**数据建模定义**：

```text
model_definitions.create
POST /api/console/settings/data-models/model-definitions
```

它不是大语言模型推理或供应商注册。该入口通过真实 HTTP / MCP 路径进入 typed Kernel，开放有限的受管输入视图。

```mermaid
flowchart TB
    IN["协议入口与可信认证"]
    FREEZE["解析并冻结调用计划<br/>Interface / Binding / Graph / Registry"]
    POLICY["Authorization → Admission<br/>核心检查与扩展进一步否决"]
    BEFORE["Before<br/>受管 Create：只读检查，可否决"]
    BUSINESS["Dispatch → typed Handler<br/>主业务返回成功值或错误"]
    AFTER["After：成功回调<br/>受管视图：model_id"]
    FAILURE["Failure：拒绝或失败回调<br/>受管视图：classification"]
    COMPLETE["适用 Completion<br/>接收终态，记录观察执行结果"]
    OUT["保留主结果与 Receipt<br/>协议适配器另行投影响应"]

    IN --> FREEZE --> POLICY
    POLICY -->|"通过"| BEFORE
    POLICY -->|"适用的拒绝路径"| FAILURE
    BEFORE -->|"通过"| BUSINESS
    BEFORE -->|"拒绝或失败"| FAILURE
    BUSINESS -->|"Ok"| AFTER
    BUSINESS -->|"Err"| FAILURE
    AFTER --> COMPLETE
    FAILURE --> COMPLETE
    BUSINESS -. "取消 / 超时收尾" .-> COMPLETE
    COMPLETE --> OUT
```

这是主要路径；认证失败、解析失败、取消时点与流式终态的适用规则见[请求生命周期](Request-Architecture-and-Invocation-Lifecycle-CN)。不能推导为每个失败都执行所有 Hook。

| 阶段 | 何时使用 | 当前受管契约 |
| --- | --- | --- |
| Authorization | 权限阶段 | 只能进一步否决，不能推翻核心拒绝 |
| Admission | 准入阶段 | 根据有限 Create 视图增加接纳约束 |
| Before | 主业务执行前 | 只读校验和否决，不允许 patch 请求 |
| After | 主业务返回成功值后 | 接收 `model_id`，观察成功结果 |
| Failure | 适用的拒绝或失败路径 | 接收失败分类；某些前置拒绝发生时主业务尚未执行 |
| Completion | 适用调用的最终收尾 | 接收终态，不是完整业务结果，也不是事务提交或客户端 ACK |

**After / Failure 不负责决定主业务成败。** Kernel 先获得主业务的 `Ok` / `Err`，再调用对应回调；主业务结果与观察插件自身结果分别记录。创建成功而观察插件失败时，记录“业务成功、观察失败”，不能据此伪造业务回滚。

观察插件可返回 `Observed` 或 `Failed`；后者用于观察执行诊断，不改写主结果。After / Failure / Completion 共用有界收尾预算，错误、panic 或超时不替换主结果。流式调用由唯一 completion owner 等待真正终态并完成收尾，不能把流建立成功当成整个业务成功。

原图中 Before 的“有限输入修改”只是通用接口可能提供的能力，不适用于本次受管 Create；这里已改为实际的只读契约。

## 5. 当前可靠事件链：Create → A → B/C

当前事件契约明确限定为：

- `model_definition.committed@v1`：真实 Create 的提交事实。
- `acme.composition-a.processed@1`：A 消费后发布的派生事实。
- B/C 的 `apply_processed`：消费派生事实并写入各自 `processed_models`。

```mermaid
sequenceDiagram
    participant T as Create 业务 owner
    participant DB as PostgreSQL / Outbox
    participant D as 交付器
    participant A as 插件 A
    participant BC as 插件 B 或 C

    T->>DB: T1：业务变更、提交事实与冻结目标同事务
    DB-->>T: 提交成功；原调用不等待订阅者完成
    D->>DB: 领取 A 的独立投递 claim
    D->>A: Create 事实与宿主绑定身份
    A-->>D: 请求发布受限 processed 事实
    D->>DB: T2：宿主校验当前授权后持久发布派生事实与目标
    D->>DB: 分别领取 B、C 的投递
    D->>BC: 派生事件、冻结处理版本和当前授权
    BC-->>D: 返回受支持的自有数据效果
    D->>DB: 消费事务：自有数据效果与幂等回执原子提交
    D->>DB: 使用本次 claim 确认投递
    Note over D,DB: ACK 丢失可重投；回执防止重复数据效果，旧 claim 不能确认新投递
```

B/C 各有独立投递记录，一个失败不要求重做另一个已完成的消费。T1 回滚不会产生可交付的提交事实；T2 是独立事务，不能宣称 A 的派生发布与此前 Create 同事务。

发布、订阅、插件自有数据写入分别校验权限。工作区、安装、贡献和因果关联来自宿主可信上下文；载荷限定为 `model_id`、`status`、`result_reference` 等受约束字段，不开放任意 SQL 或任意业务对象写入。

**尚未开放任意插件事件。** 当前 `is_managed_composition_event`、宿主授权策略和发布校验仍明确识别 A/B/C 的固定身份与契约。新事件名、载荷或消费者能力需要扩展宿主契约及装配，不能只改 manifest。

其他事件通道也有不同职责：同步 Hook 受当前调用等待；持久 Outbox 独立交付；运行时必需事件流保持背压；诊断通道允许有界丢弃并记录。进程内 AfterCommit lane 不替代持久 Outbox。幂等保证覆盖当前宿主事务中的效果，不延伸到任意外部服务。

## 6. 版本、停用、恢复与回收

```mermaid
flowchart TB
    CHANGE["新安装 / 新版本 / 授权变更"]
    CHECK["准备候选 G2<br/>校验权限、制品和逐贡献执行绑定"]
    READY{"候选可发布？"}
    KEEP["保留 G1<br/>返回阻塞原因"]
    PUBLISH["完整发布 G2<br/>新调用使用新计划"]
    OLD["旧调用与旧投递<br/>保留原图、处理器、版本和执行身份"]
    VALID{"精确目标可用<br/>且当前授权允许？"}
    RUN["按原目标完成或显式恢复"]
    PAUSE["明确暂停并保留积压<br/>不切换到 latest"]
    GC["引用和积压清空<br/>满足退休条件后回收"]

    CHANGE --> CHECK --> READY
    READY -->|"否"| KEEP
    READY -->|"是"| PUBLISH
    PUBLISH -. "不改写冻结身份" .-> OLD
    OLD --> VALID
    VALID -->|"是"| RUN --> GC
    VALID -->|"否"| PAUSE
    PAUSE -. "满足条件后显式恢复" .-> VALID
```

- **停用或撤权**：阻止相应新执行，保留暂停的持久投递；重新启用或 grant 不自动 resume。
- **精确恢复**：指定 `event_id`、`subscriber_id` 及预期 graph / handler / version，重新校验目标与当前权限。旧 epoch 或图无法重建时拒绝恢复，不转交新版。
- **退休与删除**：当前目标不能退休；冻结引用、真实执行与持久积压都有自己的 owner。无法证明积压清空时阻止清理，不能用分页展示的“空列表”代替安全检查。
- **同版本恢复**：受管同一 `plugin_id + version` 只接受原始归档字节一致的恢复。改内容、仅改 gzip 时间戳导致 checksum 不同，也不能覆盖原身份；缺可信历史 checksum 时拒绝。
- **历史归属**：查询依据持久安装身份、作用域和冻结目标，不依赖当前 manifest 还列不列出旧贡献。未知 legacy 历史保守保留并阻止不安全清理。
- **关闭与资源回收**：先停止交付器新批次，等待真实交付与业务执行 owner，再等待冻结引用和 worker 等资源。超时明确报告未完成，不删除数据库积压。

这不承诺 HostExtension 热切换，不承诺所有旧 handler 跨重启自动可用，也不包含数据库与文件系统跨进程崩溃的一体化恢复保证。

## 7. 成熟模型：哪些已使用，哪些只是分析工具

| 模型 | 当前落点 | 不应推导出的结论 |
| --- | --- | --- |
| 微内核与声明式控制面 | 宿主契约、模块声明、图编译与执行 owner 分工 | 不是所有能力已统一成一条通用调用通道 |
| DAG 与确定性拓扑排序 | 编译器用入度和有序集合处理依赖；有环则拒绝 | 拓扑顺序不能自动消除业务副作用冲突 |
| 权限交集、进一步否决 | 核心拒绝不能被扩展 allow 恢复；逐贡献授权限制执行 | 不能把包声明或其他贡献的 grant 当权限来源 |
| 不可变快照、类似 RCU 的思路 | 保留旧 `Arc` 快照及冻结身份，完整发布新计划 | 不等于实现无锁 RCU，也不证明 native 库可卸载 |
| Transactional Outbox 与幂等消费者 | 提交事实、逐订阅投递、数据效果与回执事务 | 不保证外部服务副作用 exactly-once |
| Lease 与 Fencing | 每次领取独立 claim，过期 ACK 无法确认新 claim | 不意味着所有外部资源都已接入 fencing |
| 背压与有界资源 | 队列、并发、批次、历史查询及关闭等待有边界 | 没有负载测试就不能给出吞吐或稳定积压保证 |
| Little 定律 `L = λW` | 可用于稳定系统的容量分析 | 本次没有据此完成生产容量建模或性能验收 |
| 状态机与有限故障场景 | 有目标切换、撤权、重装、ACK 丢失等真实测试 | 有限测试不是穷尽模型检查；本轮未取得形式化证明证据 |

## 8. 源码与验收证据

下列源码链接固定到本页核对基线，避免后续分支变化让图与依据失去对应关系。

| 要核对的机制 | 源码入口 |
| --- | --- |
| v2 多贡献与执行绑定校验 | [managed_manifest.rs][manifest] |
| 类型化图与拓扑编译 | [compiler.rs][compiler] |
| 插件事件定义的有限开放 | [descriptor.rs][descriptor] |
| 宿主授权上限与固定事件范围 | [contribution_authority.rs][authority] |
| 持久授权与修订 | [plugin_contribution_authority_repository.rs][authority-store] |
| 候选发布与实际装配 | [managed_activation.rs][activation] |
| Create 的有限 Hook 输入与插件结果 | [managed_hook_contract.rs][hook-contract] |
| 主结果分支与收尾 | [invocation.rs][invocation] |
| 派生事件发布及事务入口 | [managed_event_publication.rs][publication] |
| Outbox 领取、确认、暂停与重试 | [lifecycle_outbox_dispatcher.rs][dispatcher]、[lifecycle_outbox_repository.rs][outbox] |
| 同版本安装身份准入 | [plugin_installation_commit_repository.rs][install] |
| 完整机制与资源边界补充 | [本地架构文档的源码副本][local-doc] |

[最终集中 CI](https://github.com/taichuy/1flowbase/actions/runs/34246349333) 已核实为 `completed / success`，候选为 `2143c8d4`。已有独立复核记录 **268 个唯一 Rust 测试通过，其中 50 个为必需测试子集；35 个 Node 测试通过**。AC-001–010、AUTH-01–10 及 F01 修复在批准的有限矩阵内完成。

[Root #2007](https://github.com/taichuy/1flowbase/issues/2007) 当前仍开放等待用户最终验收；本文更新不代替关闭 Root。Root 中记录的 beta SHA 是当时验收候选，当前 beta 已前进到本页核对基线。

本轮采用源码对照、历史差异核对与既有候选证据，没有重新运行全仓测试、性能测试、跨平台发布或真实生产部署验收。本地架构文档仍含当时“尚待 QA”的过程说明，验收状态以绑定候选的 CI 与 Root 记录核对，不能从那句旧说明推断当前实现未完成。

## 相关资料

- [插件扩展总览](Plugin-Extensions-CN)
- [GitHub 一键登录认证插件](Plugin-GitHub-Login-CN)
- [新增模型供应商插件](Plugin-Model-Provider-CN)
- [请求架构与调用生命周期](Request-Architecture-and-Invocation-Lifecycle-CN)
- [OSGi 服务层](https://docs.osgi.org/specification/osgi.core/8.0.0/framework.service.html)
- [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Idempotent Consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html)

[← 返回架构目录](Architecture-CN)

[manifest]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/api/crates/extension-package-runtime/src/managed_manifest.rs
[compiler]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/api/crates/plugin-framework/src/extension_bus/compiler.rs
[descriptor]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/api/crates/extension-contracts/src/extension_bus/descriptor.rs
[authority]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/api/crates/control-plane/src/plugin_management/contribution_authority.rs
[authority-store]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/api/crates/storage/durable/postgres/src/plugin_contribution_authority_repository.rs
[activation]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/api/apps/api-server/src/extension_bus/managed_activation.rs
[hook-contract]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/api/crates/extension-contracts/src/managed_hook_contract.rs
[invocation]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/api/crates/interface-runtime/src/invocation.rs
[publication]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/api/crates/control-plane/src/managed_event_publication.rs
[dispatcher]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/api/crates/control-plane/src/lifecycle_outbox_dispatcher.rs
[outbox]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/api/crates/storage/durable/postgres/src/lifecycle_outbox_repository.rs
[install]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/api/crates/storage/durable/postgres/src/plugin_installation_commit_repository.rs
[local-doc]: https://github.com/taichuy/1flowbase/blob/ce355a56a4a3ec91acc627b5691daf06814c1225/docs/architecture/plugin-composition.md
