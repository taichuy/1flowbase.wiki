# 事件目录中文参考

本文按事件标识查找用途和触发时机，依据 2026-11-07 的 1flowbase `dev` 代码编写。实际目录取决于部署版本、权限、工作空间和已启用的能力；具体字段及可用触发阶段以后台事件详情为准。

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
