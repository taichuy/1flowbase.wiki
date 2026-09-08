# 插件组合架构：扩展总线、生命周期与事件

[← 返回架构目录](Architecture-CN) · [接口调用生命周期](Request-Architecture-and-Invocation-Lifecycle-CN)

> [!NOTE]
> **目标架构预览 · 2026-09-08**
> 本页展示插件架构完成后的职责与组合关系，供设计审阅。两种治理边界已经确认；具体协议、分类迁移和实现覆盖仍以对应设计与验收证据为准。

**HostExtension 扩展宿主，受管插件声明贡献，Extension Bus 管理组合，各执行通道完成调用与通知。**

## 1. 总览：两种治理边界，一套组合底座

```mermaid
flowchart TB
    subgraph SOURCES["模块与插件"]
        CORE["Boot Core<br/>稳定契约与装配规则"]
        HOST["HostExtension<br/>可信宿主扩展 · 随宿主重启"]
        PLUGIN["受管插件<br/>供应商 · 节点 · 组件<br/>Hook · 事件"]
    end

    subgraph BUS["Extension Bus · 统一治理"]
        DECL["注册与发现<br/>契约 · 贡献 · 订阅 · 作用域"]
        COMPILE["校验与组合<br/>依赖 · 权限 · 版本<br/>数量 · 顺序"]
        SNAPSHOT["有效快照<br/>Graph · Registry · 绑定计划"]
        DECL --> COMPILE --> SNAPSHOT
    end

    subgraph LANES["类型明确的执行通道"]
        INTERFACE["接口调用内核<br/>决策 · Hook · Handler"]
        RUNTIME["插件执行宿主<br/>进程 · Worker · 资源回收"]
        EVENTS["事件交付器<br/>订阅 · 重试 · 确认"]
        UI["前端贡献宿主<br/>节点 · 组件 · 挂载"]
    end

    CORE --> DECL
    HOST --> DECL
    PLUGIN --> DECL
    FACTS["安装意图 · 授权<br/>制品与执行器就绪"] --> COMPILE
    SNAPSHOT -. "调用计划" .-> INTERFACE
    SNAPSHOT -. "执行绑定" .-> RUNTIME
    SNAPSHOT -. "订阅计划" .-> EVENTS
    SNAPSHOT -. "可用贡献" .-> UI

    classDef core fill:#f1f5f9,stroke:#64748b,color:#0f172a;
    classDef host fill:#f3e8ff,stroke:#9333ea,color:#3b0764;
    classDef managed fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef control fill:#ccfbf1,stroke:#0d9488,color:#134e4a;
    classDef execution fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e;
    class CORE,FACTS core;
    class HOST host;
    class PLUGIN managed;
    class DECL,COMPILE,SNAPSHOT control;
    class INTERFACE,RUNTIME,EVENTS,UI execution;
    style SOURCES fill:#f8fafc,stroke:#cbd5e1,color:#0f172a;
    style BUS fill:#f0fdfa,stroke:#5eead4,color:#134e4a;
    style LANES fill:#f0f9ff,stroke:#7dd3fc,color:#0c4a6e;
```

实线表示声明与装配关系，虚线表示有效计划投影。本图表达逻辑职责，不要求增加服务进程或消息中间件。

| 边界 | 拥有的职责 | 生命周期 |
| --- | --- | --- |
| HostExtension | 平台模块、宿主契约、可信基础设施实现 | 原生实现启动时激活，随宿主重启 |
| 受管插件 | 在获准契约内提供一种或多种贡献 | 根据执行方式、实例绑定和作用域管理 |
| Extension Bus | 注册、发现、依赖与权限校验、绑定、版本快照、生命周期协调 | 发布新有效计划，保留旧调用所需身份与引用 |
| 领域与执行 owner | 业务规则、状态写入、事务，或具体运行资源与投递状态 | 各自持有真实状态，总线查询并协调 |

原 RuntimeExtension 与 CapabilityPlugin 的贡献能力纳入受管插件方向。供应商、节点、事件等保留各自契约；具体代码类型名称与迁移规则另行确定。

## 2. 一个插件可以贡献什么

贡献内容、执行方式与激活条件分别表达，不再用一种业务用途决定整个插件的运行等级。

| 贡献内容 | 典型用途 | 激活或使用方式 |
| --- | --- | --- |
| Runtime slot 实现 | 模型供应商、数据源、文件处理器 | 实例配置与执行目标绑定 |
| 接口生命周期贡献 | 进一步否决、输入校验、有界观察 | 绑定明确接口、阶段、契约与作用域 |
| 事件定义与订阅 | 发布自身命名空间中的事件，消费获准事件 | 契约登记、授权与订阅生效 |
| 节点或工具 | 文档提取、业务操作、工作流能力 | 用户在应用或工作流中显式选用 |
| 前端贡献 | 页面组件、编辑器组件 | 获准页面或编辑器作用域挂载 |

例如，一个“文档智能处理”插件可以同时提供文件处理器、工作流节点和处理完成事件。每项贡献分别通过 contract、权限与执行器能力校验；同一个包不意味着共用同一个进程或全局权限。

## 3. 接口调用：在冻结阶段内组合

```mermaid
flowchart TB
    IN["协议入口<br/>HTTP · SSE · WebSocket · MCP"]
    AUTH["认证适配器<br/>建立可信 Principal"]
    RESOLVE["Resolve<br/>固定 Interface / Binding<br/>Graph / Registry / Plan"]
    POLICY["Authorization → Admission<br/>各阶段先核心决策<br/>再执行扩展否决"]
    BEFORE["Before<br/>校验与有限输入修改"]
    DISPATCH["Dispatch<br/>固定 Attempt / Target<br/>以及执行器 Generation"]
    HANDLER["一个 typed Handler<br/>领域服务与执行能力"]
    AFTER["After<br/>观察成功结果"]
    FAILURE["Failure<br/>观察拒绝或失败"]
    COMPLETE["适用 Completion<br/>有界收尾与执行记录"]
    TERMINAL["Terminal Receipt<br/>适配器另行投影响应"]

    IN --> AUTH --> RESOLVE --> POLICY
    POLICY -->|"通过"| BEFORE
    POLICY -->|"拒绝"| FAILURE
    BEFORE -->|"通过"| DISPATCH --> HANDLER
    BEFORE -->|"拒绝或失败"| FAILURE
    HANDLER -->|"成功"| AFTER
    HANDLER -->|"失败"| FAILURE
    AFTER --> COMPLETE
    FAILURE --> COMPLETE
    DISPATCH -. "取消 / 超时" .-> COMPLETE
    COMPLETE --> TERMINAL

    classDef control fill:#ccfbf1,stroke:#0d9488,color:#134e4a;
    classDef hook fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef business fill:#fef3c7,stroke:#d97706,color:#78350f;
    classDef failure fill:#ffe4e6,stroke:#e11d48,color:#881337;
    class RESOLVE,DISPATCH,TERMINAL control;
    class POLICY,BEFORE,AFTER,COMPLETE hook;
    class HANDLER business;
    class FAILURE failure;
```

图示主要业务路径；认证拒绝、不同取消时点和流式收尾的完整规则见[接口调用生命周期](Request-Architecture-and-Invocation-Lifecycle-CN)。

- 扩展只能进一步收缩核心许可，不能把核心拒绝改成允许。
- Before 的修改范围由接口 owner 定义；After、Failure、Completion 不改写主结果。
- 受管插件接入某个阶段，需要稳定的 typed transport 和执行适配器；阶段存在不等于自动开放。
- 同步调用仍采用冻结的 typed plan，可靠业务副作用由事务与事件交付契约承载。

## 4. 事件通知：一份事实，独立投递

```mermaid
sequenceDiagram
    participant T as 业务事务 owner
    participant DB as 数据库 / Outbox
    participant D as 事件交付器
    participant B as 订阅插件 B
    participant C as 订阅插件 C

    T->>DB: 同一事务写入业务变更、事件与冻结订阅目标
    alt 事务回滚
        DB-->>T: 不产生可投递事实
    else 事务提交
        DB-->>T: 提交成功
        D->>DB: 分别领取 B、C 的投递任务
        DB-->>D: 事件、订阅身份、冻结处理版本
        par 投递 B
            D->>B: 事件 E · 处理版本 v1
            B-->>D: 失败或超时
            D->>DB: 仅 B 等待重试
        and 投递 C
            D->>C: 事件 E · 冻结处理版本
            C-->>D: 本次处理完成
            D->>DB: 记录 C 已完成
        end
        D->>B: 重新投递 E · 仍使用 v1
        B-->>D: 幂等处理完成
        D->>DB: 记录 B 已完成
    end
```

图中插件返回只证明该 handler 按其契约完成，不能推导任意外部副作用恰好发生一次。

| 通道 | 当前调用是否等待 | 交付规则 |
| --- | --- | --- |
| 同步 Hook / 决策 | 等待结果 | 阶段、顺序、超时与失败语义明确 |
| 提交后可靠通知 | 原业务调用不等待订阅者完成 | 每个订阅者独立记录、确认与重试；消费者具备幂等契约 |
| 必需运行事件流 | 由流式契约决定 | 保持序列与背压，接收端关闭产生明确结果 |
| 诊断观察 | 不决定业务结果 | 有界缓冲、允许丢弃并记录丢弃情况 |

插件自行定义事件时，只能使用自身获准命名空间。发布者身份与作用域由宿主可信上下文提供，订阅权限与数据可见范围分别校验。

普通事件发布不能自行宣称与业务事务原子提交；AfterCommit 事实必须由真实事务 owner 产生。订阅者需要修改业务状态时，发起新的授权调用并保留因果关联。

## 5. 版本切换：新计划与旧执行分开管理

```mermaid
flowchart TB
    CHANGE["安装 / 配置 / 升级声明"]
    BUILD["编译并验证 G2<br/>契约 · 权限 · 依赖<br/>执行绑定就绪"]
    READY{"符合切换条件？"}
    CURRENT["继续使用 G1<br/>暴露不满足的条件"]
    PUBLISH["发布有效快照 G2"]
    NEW["新调用 / 新事件匹配<br/>使用 G2"]
    OLD["已有调用与投递<br/>保留 G1 的计划<br/>使用冻结的处理版本"]
    HOLD["执行与交付 owner<br/>保留 / 排空 / 明确暂停"]
    RELEASE["满足条件后回收旧资源<br/>原生 HostExtension<br/>随宿主退出"]

    CHANGE --> BUILD --> READY
    READY -->|"否"| CURRENT
    READY -->|"是"| PUBLISH --> NEW
    OLD --> HOLD --> RELEASE
    PUBLISH -. "不重写已冻结身份" .-> OLD

    classDef fresh fill:#ccfbf1,stroke:#0d9488,color:#134e4a;
    classDef old fill:#fef3c7,stroke:#d97706,color:#78350f;
    classDef neutral fill:#f1f5f9,stroke:#64748b,color:#0f172a;
    class BUILD,PUBLISH,NEW fresh;
    class CURRENT,OLD,HOLD old;
    class CHANGE,RELEASE neutral;
```

这是逻辑版本模型。若执行器不能保留旧版本，先排空受影响的旧工作再切换；本图不承诺原生 HostExtension 热切换或跨重启自动恢复旧 handler。

**冻结身份保证不会悄悄错用版本；保留制品、执行器和资源引用，才能让旧工作继续完成。**

| 生命周期对象 | 所属 owner | 退出规则 |
| --- | --- | --- |
| 插件安装意图 | 安装与治理 owner | 停用改变期望状态，不伪造执行资源已释放 |
| 有效绑定与快照 | 装配 / Registry owner | 新调用采用新快照，旧调用保留原计划 |
| 临时监听 | Invocation、连接或 UI mount | 所属作用域结束时释放监听与任务 |
| 持久订阅 | 订阅配置 owner | worker 重启后仍存在，退出需显式处置积压 |
| Worker 与进程资源 | 执行宿主 | 按契约排空、取消、停止与回收 |

## 6. 总线背后的成熟模型

| 需要回答的问题 | 采用的模型 | 关键边界 |
| --- | --- | --- |
| 谁定义契约、谁实现贡献？ | 微内核 + 声明式控制面 | 领域业务与执行资源仍由各自 owner 管理 |
| 组合是否合法、先后顺序是什么？ | 类型化图 + 约束校验 + 拓扑排序 | 顺序确定不代表修改没有业务冲突 |
| 多个权限贡献如何合并？ | 交半格：允许动作集合取交集 | 适用于纯约束结果，不覆盖任意副作用 |
| 升级时如何保持一次调用一致？ | 不可变快照 + RCU 思路 | 引用存活不等于原生动态库可卸载 |
| 通知重试如何避免重复业务效果？ | Transactional Outbox + Idempotent Consumer | 外部副作用需要对方的幂等契约 |
| 旧 worker 恢复后还能写入吗？ | Lease + Fencing | 受保护资源必须校验过期代次 |
| 是否会持续积压？ | Little 定律 + 背压与有界队列 | 统计口径、稳态前提和处理容量必须明确 |
| 并发切换是否满足不变量？ | 状态机 + 有限模型检查 | 模型验证还需映射到真实实现与故障场景 |

## 7. 如何审阅这张架构图

以一个同时提供处理器、节点和事件订阅的插件为例，检查以下问题：

1. 每项贡献的契约、权限、作用域与生效时机能否解释？
2. 新增插件是否只需要声明、实现和安装，而无需在宿主按插件名称写分支？
3. 一次接口调用是否使用同一份完整计划，并记录真实的阶段与结果？
4. 某订阅者失败、重复执行或升级时，其他订阅者与原业务结果是否保持正确？
5. 停用后，新执行、旧调用、持久积压和临时资源是否各有明确去向？

这些问题构成目标验收方向；本页不替代真实插件装配、协议验证或并发故障测试。

## 相关资料

- [请求架构与 Interface Invocation 生命周期](Request-Architecture-and-Invocation-Lifecycle-CN)
- [OSGi Service Layer：注册、发现与绑定](https://docs.osgi.org/specification/osgi.core/8.0.0/framework.service.html)
- [VS Code Extension Manifest：贡献、激活与执行位置](https://code.visualstudio.com/api/references/extension-manifest)
- [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Idempotent Consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html)
- [Reactive Streams：有界缓冲与背压](https://github.com/reactive-streams/reactive-streams-jvm/blob/master/README.md)

[← 返回架构目录](Architecture-CN)
