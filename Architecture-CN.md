# 1flowbase 架构目录

本目录从系统全景逐步进入局部实现。架构文档描述稳定职责、依赖方向、协议和验收不变量；具体实现状态仍以对应 Issue、候选提交和集中 QA Receipt 为准。

## 阅读顺序

```text
系统入口与请求生命周期
        │
        ├─ Interface Contract 与协议 Binding
        ├─ Authentication / Authorization / Principal
        ├─ Application / Domain / Transaction
        ├─ 插件 Extension Space
        ├─ Runtime Backend 与 Worker
        └─ Event / Outbox / Projection
```

建议先理解一次请求如何从协议入口进入业务系统，再分别查看插件、Runtime、数据与事件边界。

## 请求与接口

- [请求架构与 Interface Invocation 生命周期](Request-Architecture-and-Invocation-Lifecycle-CN)

该文档说明：

- HTTP、SSE、WebSocket、MCP 和内部调用如何进入后端；
- Canonical Interface Definition、Protocol Binding 和 Compiled Invocation Plan 的职责；
- Public、User、Application Principal 的边界；
- Resolve、Authorization、Admission、Hook、Dispatch、Execute、Terminal 和 Projection 的完整生命周期；
- 插件在 Interface 生命周期中的空间坐标和时间身份。

## 插件与扩展

- [插件扩展类目：开发入口与两个示例](Plugin-Extensions-CN)
- [GitHub 一键登录认证插件：宿主认证接入](Plugin-GitHub-Login-CN)
- [新增模型供应商插件：Provider 协议与打包](Plugin-Model-Provider-CN)
- [插件组合架构：当前实现、生命周期与事件](Plugin-Composition-Architecture-CN)

上述开发指南说明具体扩展入口。插件组合架构页面已按源码事实更新，通过四张图说明当前机制：

- HostExtension、受管贡献及保留既有契约的执行通道；
- Create 六阶段 Hook 与主业务结果、观察结果的区分；
- Create → A → B/C 的持久事件及幂等消费事务；
- 新旧版本快照、精确恢复、持久积压与资源回收。

Root #2007 的有限组合链路已完成；任意事件、全部接口和前端贡献的通用接入尚不能标为完成。页面列出源码基线、既有 CI 候选和逐项覆盖边界。

相关工程说明：

- [Console Route Registry 路由注册指南](Console-Route-Registry-Route-Registration-CN)
- [Schema UI 分层](Schema-UI-Layering-CN)

## Runtime 与执行

后续文档将覆盖：

- RuntimeExecutionPort 与 RuntimeExtensionHost；
- Provider、DataSource、Capability、Network Egress 执行边界；
- Worker generation、attempt、cancel、stream 和 failure；
- 单机 InProcess Backend 与未来 Remote Backend 的替换边界。

## 数据、事务与事件

后续文档将覆盖：

- Application、Domain、Repository 与 Transaction owner；
- 插件 additive schema 与 PluginData；
- Domain Event、Lifecycle Outbox、Notification、Broadcast 与 Interface Completion 的区别；
- durable truth、projection、重试、fencing 和恢复。

## 前端与控制台

- [Schema UI 分层：画布节点、系统页面与插件设置页的边界](Schema-UI-Layering-CN)
- [Console Route Registry 路由注册指南](Console-Route-Registry-Route-Registration-CN)

## 开发与质量治理

- [Git 工作空间与多 Agent 并发开发手册](Git-Workspaces-for-Multi-Agent-Development-CN)
- 架构讨论与实施采用 Root → Delivery、冻结 Assembly 和集中 QA；不以单个测试通过替代架构验收。

## 当前架构议题

- [#1893 后端与插件基础架构 Root](https://github.com/taichuy/1flowbase/issues/1893)
- [#1944 请求生命周期与 Interface Extension Space](https://github.com/taichuy/1flowbase/issues/1944)
