# 事件目录中文参考

本文按事件标识查找用途和触发时机，依据 2026-11-07 的 1flowbase `dev` 代码编写。实际目录取决于部署版本、权限、工作空间和已启用的能力；具体字段及可用触发阶段以后台事件详情为准。

**完整性说明：**2026-11-07 对照开发环境事件目录查询结果，共 86 条目录项。此前本文只概述了事件类型，没有逐项列出接口事件；下方[86 条完整索引](#86-条完整索引)按目录项补全。目录会随版本、插件和作用域变化，此数字不是所有部署的固定值。

## 先理解：事件是什么

事件是对一次发生过的事情的记录：**事件标识**描述事情的类型，**事件数据（payload）**描述这次发生时的具体内容。例如 `host.application.run.ended.v1` 表示一次应用运行结束，数据里的 `status` 区分成功、失败等结果。

事件目录说明“有哪些事件可以选择”，不代表事件已经发生，也不代表已有消费者或工作流。原始业务操作、事件投递和工作流执行结果是不同的事情。

| 想查什么 | 对应分类 |
| --- | --- |
| 应用运行开始或结束 | [应用运行](#应用运行) |
| 外部消息接收或发送结果 | [通信事件](#通信事件) |
| 积分余额、预留或结算 | [积分通知](#积分通知) |
| 模型定义提交或通知 | [模型定义](#模型定义) |
| 接口调用前后、Agent Logs | [接口调用与 Agent Logs](#接口调用与-agent-logs) |
| 工作流运行输出与诊断 | [运行时事件流](#运行时事件流) |

## 应用运行

| 事件标识 | 什么时候发生 | 典型用途 |
| --- | --- | --- |
| `host.application.run.started.v1` | 应用运行进入 `running` 并提交后 | 观察运行开始，关联运行 ID。 |
| `host.application.run.ended.v1` | 应用运行进入结束状态并提交后 | 根据状态汇总或通知运行结果。 |

主要字段包括 `workspace_id`、`application_id`、`flow_run_id`、`run_mode`、`status` 和 `occurred_at`。结束状态可能是 `succeeded`、`incomplete`、`failed` 或 `cancelled`；**结束不等于成功**。`run_mode` 可以区分调试、已发布 API、定时和事件触发等运行方式。

## 通信事件

| 事件标识 | 什么时候发生 | 典型用途 |
| --- | --- | --- |
| `system.communication.received` | 系统接收到一条通信输入时 | 根据来源、发送者、会话或消息内容触发后续处理。 |
| `system.communication.send_result` | 一次通信发送产生结果时 | 观察发送是否被接受、失败或结果未知。 |

发送结果目录提供 `accepted`、`failed`、`unknown` 三个筛选项：它们是对同一个 `system.communication.send_result` 的 `result_kind` 筛选，不是三次独立发送。`accepted` 表示发送被接受，不能据此推断对方已阅读；`unknown` 也不能当作明确失败。可按需查看 `instance_id`、`input_id`、`conversation_id`、`failure_code` 等字段，部分字段允许为空。

## 积分通知

`credit.integration_notification` 是积分业务的集成通知。目录可按 `payload.event_type` 细分为下列逻辑项；它们是同一类通知的筛选，不会额外产生一次业务操作或通知。

| 类型 | 含义 |
| --- | --- |
| `CreditReserved` | 积分已预留。 |
| `CreditSettled` | 预留积分已结算。 |
| `CreditReleased` | 预留积分已释放。 |
| `CreditGranted` | 积分已发放。 |
| `CreditCharged` | 发生积分扣取。 |
| `CreditRefunded` | 发生积分退还。 |
| `CreditAdjusted` | 积分发生调整。 |
| `CreditChargeSettingChanged` | 积分扣费相关设置发生变更。 |
| `CreditCommandRejected` | 一项积分命令被拒绝。 |

积分变更由积分业务负责；通知用于后续集成，不能替代账本查询，也不能用来撤销已经完成的业务变更。不同类型的具体数据应查看事件详情的 Schema。

## 模型定义

| 事件标识 | 含义 | 典型用途 |
| --- | --- | --- |
| `model_definition.committed` | 模型定义相关事务已提交的生命周期事实。 | 在模型定义提交后进行后续处理。 |
| `model_definition.integration_notification` | 模型定义业务产生的可选集成通知。 | 将模型定义变化交给通知订阅者处理。 |

二者不是同一事件的两个名字：一个是已提交事实，另一个是可选的集成通知。是否出现、是否存在投递目标取决于具体配置与执行路径。

## 接口调用与 Agent Logs

支持事件能力的接口可以生成 `interface.<接口标识>.before` 和 `interface.<接口标识>.completion` 两类目录项：

| 阶段 | 含义 | 注意 |
| --- | --- | --- |
| `before` | 接口调用进入执行前的观察点。 | 看见调用前事件不代表最终调用成功。 |
| `completion` | 本次接口调用结束的观察点。 | 应查看结果或错误；结束不等于成功。 |

Agent Logs 的特定接收、导入接口还会投影为 `host.application.operation.<接口标识>.before` 或 `.completion`，便于按应用查找。这里的完成是**该次 API 调用完成**，不是外部 Agent 任务已完成，也不是原生应用运行结束。不是所有接口都提供这些目录项。

## 运行时事件流

| 事件标识 | 用途 |
| --- | --- |
| `runtime-event-required-stream` | 运行时必需事件的通道。 |
| `runtime-event-diagnostic-stream` | 运行时诊断事件的通道。 |
| `runtime-event-after-commit-stream` | 提交后事件的通道。 |

这些是运行时事件流的不同通道，不等于单一业务事件。数据可包含 `run_id`、`node_run_id`、`sequence`、`event_type`、`text`、`source`、`durability` 和 `payload` 等；具体含义取决于实际 `event_type`。不要把每个流式增量都当作一次完整的业务操作。

## 自定义事件与 Schema

自定义事件由用户创建；系统事件由系统能力提供。事件标识用于识别事件类型，名称用于阅读，Schema 用于说明事件数据有哪些字段及其类型，方便检查数据和配置工作流字段映射。以后台当前展示及校验规则为准；标识中的 `.v1` 是标识本身的一部分，不能据此推断所有事件都使用相同的版本管理方式。

## 如何使用和排查

1. 在事件目录按标识、名称或分类找到事件，打开详情查看 Schema、来源和可用阶段。
2. 根据需要选择完整事件或更精确的筛选项，配置工作流触发条件和字段映射。
3. 实际执行一次对应业务，在当前队列和近期动态中观察相关活动，再检查工作流运行结果。
4. 区分“已发布”“被取走”和“处理成功”：前两者本身不证明后续工作流或外部系统已成功完成。

近期动态和队列观察是运行状态视图，不应当作完整、永久的审计日志；观察数据可能受内存、保留策略、运行实例和可见范围限制。可靠的生命周期 Outbox 另有持久化投递机制，不能把所有事件都视为使用同一种可靠性保证。涉及消息内容时，也应注意工作空间权限和敏感信息。

进一步理解 Hook、已提交事实、Outbox、ACK 与可靠投递，请阅读[请求、插件与事件生命周期](Event-Lifecycle-CN)。

## 86 条完整索引

以下是开发环境查询快照：通信命令 1 条、积分 10 条、应用日志操作 6 条、应用运行 2 条、接口调用 52 条、工作空间模型与运行时流 5 条、通信业务 5 条、系统作用域模型与运行时流 5 条，合计 **86 条目录项**。筛选项及不同作用域可能共用事件标识；数量不等于 86 种互相独立的底层事件。

### 通信命令（1 条）

| 目录名称 / 事件标识 | 做什么 |
| --- | --- |
| `1flowbase.communication.command.requested` | 请求处理一条通信命令；数据包含命令、参数、渠道、会话和输入等关联信息，供通信命令处理链使用。请求已产生不代表命令已执行成功。 |

### 积分（10 条）

以下 1 条基础通知和 9 条筛选项均对应事件标识 `credit.integration_notification`；筛选项按 `payload.event_type` 区分。

| 目录名称 | 做什么 |
| --- | --- |
| `credit.integration_notification` | 不限定类型，观察积分业务集成通知。 |
| `CreditAdjusted` | 积分调整时，用于同步或记录调整。 |
| `CreditChargeSettingChanged` | 扣费设置变更时，用于同步配置变化。 |
| `CreditCharged` | 积分被扣取时，用于消费记录或通知。 |
| `CreditCommandRejected` | 积分命令被拒绝时，用于排查或提示。 |
| `CreditGranted` | 积分发放时，用于余额变更通知。 |
| `CreditRefunded` | 积分退还时，用于退款后处理。 |
| `CreditReleased` | 已预留积分释放时，用于处理预留解除。 |
| `CreditReserved` | 积分被预留时，用于观察待结算额度。 |
| `CreditSettled` | 预留积分结算时，用于结算后处理。 |

### 应用日志操作（6 条）

这 6 条是应用维度的操作事件。`before` 为操作执行前，`completion` 为这次调用结束，不代表调用成功或外部 Agent 任务结束。

| 事件标识 | 做什么 |
| --- | --- |
| `host.application.operation.application.logs.events.ingest.before` | 接收 Agent 日志事件之前。 |
| `host.application.operation.application.logs.events.ingest.completion` | 接收 Agent 日志事件的调用结束。 |
| `host.application.operation.application.logs.otlp.traces.ingest.before` | 接收 OTLP traces 之前。 |
| `host.application.operation.application.logs.otlp.traces.ingest.completion` | 接收 OTLP traces 的调用结束。 |
| `host.application.operation.applications.logs.otlp.import.before` | 导入 OTLP 日志之前。 |
| `host.application.operation.applications.logs.otlp.import.completion` | 导入 OTLP 日志的调用结束。 |

### 应用运行（2 条）

| 事件标识 | 做什么 |
| --- | --- |
| `host.application.run.started.v1` | 应用运行开始并提交后，用于关联和观察运行。 |
| `host.application.run.ended.v1` | 应用运行结束并提交后，用于按状态处理结果；结束不等于成功。 |

### 接口调用（52 条）

每行对应两个独立目录项：完整事件标识分别是 `interface.` + 下表接口标识 + `.before` 或 `.completion`，对应界面中的“接口标识 · before / completion”。`before` 表示调用前，`completion` 表示本次接口调用完成，**不保证业务成功，也不保证异步任务已结束**。这些是接口生命周期能力，使用时按界面创建工作空间规则并选择阶段和结果条件；并非所有调用都会自动产生已配置的规则事件。

| 接口标识（每行包含 before 和 completion） | 做什么 |
| --- | --- |
| `application.logs.events.ingest` | 接收 Agent 日志事件。 |
| `application.logs.otlp.traces.ingest` | 接收 OTLP traces。 |
| `application.native.runs.create-async` | 异步创建原生应用运行。 |
| `application.native.runs.execute-blocking` | 阻塞方式执行原生应用运行。 |
| `application.native.runs.execute-stream` | 流式执行原生应用运行。 |
| `applications.create` | 创建应用。 |
| `applications.delete` | 删除应用。 |
| `applications.get` | 查询单个应用详情。 |
| `applications.list` | 查询应用列表。 |
| `applications.logs.otlp.import` | 导入 OTLP 日志。 |
| `applications.runtime.callback-tasks.complete` | 完成运行时回调任务。 |
| `applications.runtime.debug-runs.create` | 创建应用调试运行。 |
| `applications.runtime.debug-runs.stream.create` | 创建流式应用调试运行。 |
| `applications.runtime.debug-runs.stream.subscribe` | 订阅应用调试运行的数据流。 |
| `applications.runtime.nodes.debug-runs.create` | 创建单节点调试运行。 |
| `applications.runtime.runs.cancel` | 请求取消应用运行。 |
| `applications.runtime.runs.resume` | 请求恢复应用运行。 |
| `applications.update` | 更新应用。 |
| `communications.binding.get` | 查询通信绑定配置。 |
| `communications.binding.update` | 更新通信绑定配置。 |
| `communications.management.conversations.messages.list` | 管理端查询指定会话的消息。 |
| `communications.management.messages.get` | 管理端查询单条消息详情。 |
| `communications.management.messages.list` | 管理端查询消息列表。 |
| `communications.messages.list` | 查询通信消息列表。 |
| `communications.messages.retry` | 请求重试通信消息。 |
| `notifications.instances.send` | 通过通知实例发起发送。 |

例如，`interface.applications.create.before` 对应创建应用调用前，`interface.applications.create.completion` 对应创建应用调用结束。应用日志中的 `host.application.operation.*` 与这里的 `interface.*` 属于不同目录项，不能按名称相近就认为是同一个事件。

### 模型定义与运行时流（10 条）

每行分别在**工作空间作用域和系统作用域**各出现一次，共 10 条。两条可能名称和事件标识相同，但来源选择的作用域不同；配置时应查看详情中的作用域，不能只凭名称去重。可见范围及可选阶段以当前部署为准。

| 目录名称 / 事件标识 | 做什么 |
| --- | --- |
| `model_definition.committed` | 模型定义事务提交后的生命周期事实，用于提交后处理。 |
| `model_definition.integration_notification` | 模型定义业务的可选集成通知，用于通知订阅者。 |
| `runtime-event-after-commit-stream` | 承载运行时提交后事件的通道。 |
| `runtime-event-diagnostic-stream` | 承载运行时诊断事件的通道。 |
| `runtime-event-required-stream` | 承载运行时必需事件的通道。 |

运行时流是承载多种事件的通道，不是一条特定的业务动作；具体内容需结合 `event_type` 和事件详情判断。

### 通信业务（5 条）

| 目录名称 | 事件标识及做什么 |
| --- | --- |
| `system.communication.received` | `system.communication.received`：接收通信输入，用于按消息或会话触发后续处理。 |
| `system.communication.send_result` | `system.communication.send_result`：观察发送结果，不限定结果类型。 |
| `system.communication.send_result.accepted` | `system.communication.send_result`，筛选 `result_kind=accepted`：发送被接受，不代表对方已读。 |
| `system.communication.send_result.failed` | `system.communication.send_result`，筛选 `result_kind=failed`：发送明确失败，用于告警或后续处理。 |
| `system.communication.send_result.unknown` | `system.communication.send_result`，筛选 `result_kind=unknown`：发送结果未知，不应直接视为明确失败。 |
