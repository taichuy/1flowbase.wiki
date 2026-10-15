# 使用 OTLP 与 Langfuse 交换应用日志

[English](Agent-Logs-OTLP-and-Langfuse)

Langfuse 通过公开官方运行时插件提供，源码在 [@taichuy/langfuse](https://github.com/taichuy/1flowbase-official-plugins/tree/main/runtime-extensions/%40taichuy/langfuse)。它支持把 **Agent Flow 原生聊天日志**和 **Agent Logs 采集日志**发送到 Langfuse，也支持将 Langfuse Trace 导入明确选择的 **Agent Logs** 应用。

底座负责来源适配、会话/任务/事件事实、标准 OTLP 和调用权限；插件负责 Langfuse API、转换、分页、连接设置。两种日志使用统一交换语义，保留各自存储职责。导入生成历史事实，不创建可执行的 Agent Flow run。

## 1. 安装插件并配置服务地址

1. 获取公开官方 **Langfuse** 运行时 `.1flowbasepkg` 包，在扩展中心通过上传包完成安装并激活，授予操作所需贡献权限及用户操作权限。宿主需要支持配套的 `ApplicationLogsV1`、`HttpEgressV1` 回调；升级时先部署配套宿主。本轮验证的是 CI 包上传安装；正式目录发布另行处理，不能据此认为插件已上架。
2. 打开 **设置 → Langfuse**（`/settings/langfuse`）。页面支持中文和英文切换。
3. 填写 Langfuse 部署根地址，以及目标项目的 **Public key**、**Secret key**。地址可以是 Langfuse Cloud 或自托管地址，支持路径前缀；不要填写 Trace 页面、OTLP endpoint 或包含密钥的 URL。
4. 点击 **保存**、**重新加载**，核对保存后的地址，再点击 **测试连接**。连接测试访问实际项目 API。

![保存并重载 Langfuse 连接](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-01-saved-connection.png)

地址保存在插件自有配置中，密钥由宿主凭据服务管理。读取配置只返回地址与凭据是否已配置，不返回密钥。两个密钥框都留空会保留现有凭据；替换时成对提供。1flowbase 服务端需要能够访问 Langfuse，出站路由由宿主网络中心的受管插件消费者管理。

## 2. 将 1flowbase 聊天记录导出到 Langfuse

1. 在 **导出应用日志**选择来源应用：支持 Agent Flow 和 Agent Logs。
2. 填写记录开始时间范围，使用含时区的 RFC3339，例如 `2026-10-01T00:00:00+08:00` 到 `2026-10-16T00:00:00+08:00`。下界包含，上界不包含；范围选择记录，不截取记录内部事件。
3. 点击 **导出完整记录**。插件遍历全部选择页，逐条读取完整事实并发送到 Langfuse。
4. 核对实际回执 `exported_records`、`exported_spans`、`trace_ids`，到同一 Langfuse 项目按 Trace ID 检查输入、输出、Span 及 metadata。

![导出 Agent Logs 采集日志](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-02-export-agent_logs.png)

![导出 Agent Flow 原生聊天日志](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-02-export-agent_flow.png)

![Langfuse 中的实际 Trace](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-03-langfuse-traces.png)

记录数、会话数、Trace 数和事件/Span 数不是同一单位。同一个来源会话可以包含多个任务。原生导出读取完整归档、规范消息及实际关联调用，不用页面摘要代替正文；不根据文本或缺失时间猜测成功与任务结束。

## 3. 将 Langfuse 日志导入指定 Agent Logs 应用

1. 在 **导入到 AgentLogs**选择目标 Agent Logs 应用，并确保该应用已启用日志接收。
2. 输入多个 Trace ID（逗号、空白或换行分隔），或启用 **按日期选择 Trace**并填写含时区的日期范围。
3. 点击 **导入完整 Trace**。每个 Trace 的 observation 分页完整读取后再转换、导入。日期选择按 Trace 开始时间，采用下界包含、上界不包含的范围；选中后导入整条 Trace。Langfuse v4 `events_only` 部署使用受支持的 observations v2 接口。
4. 查看 `accepted_events`、`duplicate_events`、`record_ids`，进入目标应用日志检查对话和原始轨迹。重复导入相同来源事实会去重；相同身份、不同内容会报冲突。

![指定应用导入并查看实际回执](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-04-import-receipt.png)

![按日期导入完整 Trace](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-04-date-import-receipt.png)

![目标应用中的导入对话](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-05-imported-logs.png)

宿主每次按真实调用者重新验证应用权限、工作区、操作授权和接收状态。插件在系统作用域激活不代表用户能读取其他工作区。应用 API Key 用于采集上报；插件设置使用登录 session、CSRF 和独立操作授权。

## 完整性、失败与重试

自身导出将中立 OTLP 属性 `1flowbase.agent_log.source_fact` 转成 Langfuse metadata 的 `1flowbase_agent_log` 字符串，保留带版本的 base64 原始事件；导入时恢复。它保留来源身份、顺序、正文、工具、用量、关系及嵌套 raw。缺失或冲突事实明确暴露；损坏、有歧义的自身 capsule 不会静默按恢复成功处理。外部 Trace 只转换实际存在的标准消息、工具、用量及关系，不根据 `endTime` 推断任务成功。

多来源导入按来源批次原子提交，整体操作可能部分完成。失败时查看错误码、已确认进度和当前步骤详情；未返回的记录 ID 不会伪造。使用未改变的来源事实重试，已提交事件会去重。远端导出有拒绝或警告时也不能视为完整成功。部分 Langfuse 部署通过队列异步处理；导出回执确认接收，实际入库结果应在 Langfuse 中核对。

插件不设置业务条数或正文大小上限。操作受宿主已有 deadline、取消和传输安全预算约束；超过预算明确失败，不静默截断。可以缩小日期范围后重试。

## 标准 OTLP 与原生归档

应用日志页保留 **日志交换 → 导出/导入 OTLP JSON**；原生 ZIP 归档独立保留。标准 OTLP 导出既支持原生来源，也支持采集来源；导入目标为 Agent Logs。

| 接口 | 输入与结果 |
| --- | --- |
| `POST /api/console/applications/{id}/logs/otlp/export` | 非空 `record_ids` 或 `log_conversation_ids` 二选一；返回标准 OTLP JSON 对象 |
| `POST /api/console/applications/{id}/logs/otlp/import` | `{ "otlp": { "resourceSpans": [...] } }`；回执含接收数、重复数和记录 ID |

插件 API 前缀为 `/api/console/managed-services/langfuse`：`GET/PUT /config`、`POST /test`、`GET /applications`、`POST /records/query`、`POST /export`、`POST /import`。插件业务结果位于 `data`，应核对 `success`；失败含 `error.code`、可选 `error.status`、`error.details`。仅 HTTP 2xx 不代表交换完整成功。

旧内置 `/logs/langfuse/export`、`/logs/langfuse/import` 已由插件设置页和上述插件接口替代。调用方须迁移到插件 API，不再随每次交换提交远端凭据。标准 OTLP Console 接口仍采用既有 HTTP 错误语义，包括部分导入的 `409 agent_logs_partial_import`；公开 SDK 接收端采用标准 OTLP acknowledgement。

<details>
<summary>移动端实测</summary>

![移动端连接配置](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/mobile-01-saved-connection.png)

![移动端原生日志导出](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/mobile-02-export-agent_flow.png)

![移动端导入回执](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/mobile-04-import-receipt.png)

![移动端导入对话](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/mobile-05-imported-logs.png)

</details>

## 已验证版本与安装包

2026-10-15 在 Langfuse **v4.44.0 OSS** 完成插件 **0.1.2** 的实际桌面与移动浏览器验收：[插件 CI / 安装包产物](https://github.com/taichuy/1flowbase-official-plugins/actions/runs/38701528184)、[配套宿主 CI](https://github.com/taichuy/1flowbase/actions/runs/38701529354)。从插件 CI 的 artifact 获取 `.1flowbasepkg`，在扩展中心上传；该验收包未签名，上传时按页面提示核对并确认已知风险。

宿主候选 `a72190c9b` 与插件源码 `463a78c0` 配对。实际导出覆盖采集日志 21 个事件（3 个任务、2 个会话）和原生日志 5 个事件，Langfuse 完整回读共 26 个唯一事实；指定目标首次导入接收 26 个事件，重复导入接收 0 / 重复 26，日期选择导入 2 条 Trace、接收 0 / 重复 21。完整原始事件相等、稳定身份与历史导入无可执行 run 均通过。宿主完成 106 次测试执行（24 个非空选择），插件 22 项测试通过。

包 SHA-256：`6468494d77b96c59bea5ca46739c4da85971ffb1ac52dc8d2834f14bdd28de12`。本轮仅在独立候选端口验收，未重启现有 7600 / 7800 服务；正式目录发布及运行中热重装不在本轮已验证范围内。

## 使用 OpenLIT SDK 直接上报 Trace

接收端只支持 **HTTP Trace**：`POST /api/logs/otlp/v1/traces`，JSON 或 protobuf，可使用 gzip。本轮不提供 gRPC、Metrics 或 Logs receiver。使用应用 API Key：`Authorization: Bearer <APPLICATION_KEY>`。

下面配置对应 OpenLIT TypeScript **1.15.0** 与 Python **1.45.0**。在需要观测的 SDK 调用前初始化，并遵守框架要求的初始化和 import 顺序。OpenLIT 提供被观测 SDK 中可获得的事实，不自动采集所有真人消息、Agent 工具或任务终态。

### TypeScript

```typescript
import OpenLIT from 'openlit';

OpenLIT.init({
  otlpEndpoint: 'https://YOUR_HOST/api/logs/otlp',
  otlpHeaders: { Authorization: 'Bearer <APPLICATION_KEY>' },
  disableMetrics: true,
  disableEvents: true,
});
```

该 SDK 使用 HTTP JSON Trace exporter，并在 `otlpEndpoint` 后追加 `/v1/traces`。不要在根地址中重复填写这一后缀。

### Python

```python
import os

# 在 import OpenLIT 前设置，确保选择 HTTP exporter。
os.environ['OTEL_EXPORTER_OTLP_PROTOCOL'] = 'http/protobuf'
os.environ['OTEL_EXPORTER_OTLP_TRACES_ENDPOINT'] = (
    'https://YOUR_HOST/api/logs/otlp/v1/traces'
)

import openlit

openlit.init(
    otlp_headers={'Authorization': 'Bearer <APPLICATION_KEY>'},
    disable_metrics=True,
    disable_events=True,
)
```

Python 未配置 gRPC 时默认使用 HTTP protobuf exporter。上面的 Trace 专属端点是完整 URL。执行真实的被观测调用后，在进程退出前等待 SDK batch exporter 完成 flush，再到应用日志查看记录与轨迹。

OpenLIT CLI 可同时发送 Metrics 和 Trace。其他信号应分别配置到支持的后端；将 CLI 通用 endpoint 指向这里，不能证明 CLI 全部遥测能力可用。


## 插件依赖范围

插件是独立 Rust 项目，显式声明下列直接依赖；版本由已提交的 Cargo.lock 固定。前端复用宿主 React、Ant Design 和 `@1flowbase/plugin-settings`，没有新增 npm 包。

| 包与锁定版本 | 用途 |
| --- | --- |
| `runtime-extension-sdk` 0.5.6（配套宿主精确 Git revision） | 统一回调、凭据、插件数据、日志与出站客户端 |
| `tokio` 1.53.3 | 异步受管 worker |
| `serde` 1.0.229、`serde_json` 1.0.154 | 协议与日志 JSON |
| `base64` 0.22.1、`sha2` 0.10.9 | capsule、Basic 认证编码与稳定标识 |
| `url` 2.5.8、`time` 0.3.55 | 服务地址和 RFC3339 范围 |
| `prost` 0.14.1 | 解码标准 OTLP protobuf acknowledgement |
