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
- [插件组合架构：扩展总线、生命周期与事件（目标架构预览）](Plugin-Composition-Architecture-CN)

上述开发指南对照当前代码基线说明职责和实现范围。目标预览页面通过四张图展示插件架构：

- HostExtension 与受管插件两种治理边界，以及多种可组合贡献；
- Extension Bus 的注册、依赖、权限、绑定与有效计划；
- 接口生命周期接入、事件独立投递与失败重试；
- 新旧版本快照、在途调用、持久订阅与资源回收。

目标预览页面用于设计审阅；具体 manifest、SDK、wire contract、分类迁移与实现覆盖仍需独立设计和验证。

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
