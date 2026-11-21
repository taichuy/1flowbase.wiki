# 1flowbase Wiki

1flowbase is an open-source AI gateway for local agent clients. It lets Claude Code, Codex, OpenCode, Cline, Continue, and SDKs call one normal model endpoint while 1flowbase runs an observable workflow behind it.

Use 1flowbase when you want to publish a workflow as an OpenAI-compatible or Claude-compatible virtual model, combine multiple models behind one endpoint, mount vision or specialist models as tools, and inspect traces, tokens, latency, failures, and cost for every run.

```text
Agent client -> one virtual model endpoint -> workflow -> trace / tokens / cost -> final answer
```



## Start Here

| Goal | Read this first |
| --- | --- |
| Let a local Agent (Codex / Claude Code / OpenCode) take over 1flowbase via MCP | [English guide](Quickstart-Local-Agent-MCP) / [中文指南](Quickstart-Local-Agent-MCP-CN) |
| Connect ChatGPT to MCP using an API key | [English guide](ChatGPT-MCP-API-Key-Authorization) / [中文指南](ChatGPT-MCP-API-Key-Authorization-CN) |
| Sync local Codex / Claude Code logs to 1flowbase | [Agent Logs 本地日志采集教程（中文）](Agent-Logs-Local-Agents-CN) |
| Exchange native and collected application logs with Langfuse or send OpenLIT traces | [English guide](Agent-Logs-OTLP-and-Langfuse) / [中文教程](Agent-Logs-OTLP-and-Langfuse-CN) |
| Deploy from Aliyun mirrors in mainland China | [中文教程](Docker-Aliyun-Deployment-CN) / [English guide](Docker-Aliyun-Deployment) |
| Install or upgrade 1flowbase | [Repository quickstart](https://github.com/taichuy/1flowbase#installation-or-upgrade) |
| Reset a Docker production root identity without changing its UID | [保留 UID 重置 root 账号、邮箱和密码](Docker-Production-Root-Identity-Reset-CN) |
| Make a text coding model understand screenshots | [让 GLM-5.2 在 Claude Code 里看图](Make-GLM-5.2-See-Images-in-Claude-Code-with-1flowbase-CN) / [English](Make-GLM-5.2-See-Images-in-Claude-Code-with-1flowbase) |
| Publish a multi-model reviewer as one endpoint | [Fusion 风格工作流](Fusion-Style-Workflow-CN) / [English](Fusion-Style-Workflow) |
| Route one client endpoint across several models | [智能路由](Smart-LLM-Routing-for-AI-Agents-CN) / [English](Smart-LLM-Routing-for-AI-Agents) |
| Understand token usage and agent cost | [Claude Code Agent 的 Token BOM](Token-Bill-of-Materials-for-Claude-Code-Agents-CN) / [English](Token-Bill-of-Materials-for-Claude-Code-Agents) |

## Evaluate a Scenario

- Application teams choosing a shared model API: [gateway checklist](Evaluate-a-Self-Hosted-AI-Gateway) / [中文](Evaluate-a-Self-Hosted-AI-Gateway-CN)
- Internal-tools teams building a run investigation queue: [run-review prototype checklist](Prototype-an-AI-Run-Review-App) / [中文](Prototype-an-AI-Run-Review-App-CN)

These checklists separate source-documented capabilities from the checks to run on your own installation. They do not claim a completed deployment test.

## What 1flowbase Is

1flowbase is not only a model proxy and not only a workflow canvas.

| Category | Typical behavior | 1flowbase difference |
| --- | --- | --- |
| LLM gateway / model router | Route one request to one provider or model | Compose multiple models, tools, verifiers, and formatters into one workflow-backed virtual model |
| AI workflow builder | Build an app-specific AI workflow | Publish that workflow as OpenAI-compatible and Claude-compatible model APIs |
| Agent framework | Code agent graphs in a framework | Provide a visual runtime, endpoint publishing, execution logs, and token visibility |
| Observability tool | Show traces or aggregate token totals | Connect cost and latency to workflow nodes, branch models, tool callbacks, and failures |

## Core Use Cases

### Add Vision To Text-First Coding Models

Use this when GLM-5.2, DeepSeek, or another strong text model should remain the main coding model, while images, screenshots, charts, PDFs, or UI mockups are routed to a mounted vision model.

- [中文指南](Make-GLM-5.2-See-Images-in-Claude-Code-with-1flowbase-CN)
- [English guide](Make-GLM-5.2-See-Images-in-Claude-Code-with-1flowbase)

### Build A Fusion-Style Multi-Model Reviewer

Use this when a task benefits from independent model perspectives, branch review, synthesis, and visible token/cost tradeoffs.

- [中文指南](Fusion-Style-Workflow-CN)
- [English guide](Fusion-Style-Workflow)

### Route Work Across Models Behind One Endpoint

Use this when clients should call one model name while 1flowbase handles routing, fallback, branch tools, provider choice, route reason, and trace logs.

- [中文指南](Smart-LLM-Routing-for-AI-Agents-CN)
- [English guide](Smart-LLM-Routing-for-AI-Agents)

### Inspect Agent Token Cost

Use this when Claude Code or another agent client feels expensive, slow, or opaque, and you need a per-run breakdown of model calls, cache-hit tokens, tool callbacks, routed work, latency, and failure state.

- [中文指南](Token-Bill-of-Materials-for-Claude-Code-Agents-CN)
- [English guide](Token-Bill-of-Materials-for-Claude-Code-Agents)

## 插件扩展

面向插件开发者的中文指南：先选择扩展入口，再参考具体示例实现和验证。

- [插件扩展总览：职责、治理边界与当前能力](Plugin-Extensions-CN)
- [GitHub 登录与账号绑定](Plugin-GitHub-Login-CN)
- [示例：新增模型供应商插件](Plugin-Model-Provider-CN)

## Engineering Notes

- 树状表接口与组织示例：[中文](Ordered-Tree-Tables-CN) / [English](Ordered-Tree-Tables)

- [1flowbase 架构目录](Architecture-CN)
- [请求架构与 Interface Invocation 生命周期](Request-Architecture-and-Invocation-Lifecycle-CN)
- [请求、插件与事件生命周期](Event-Lifecycle-CN) · [English](Event-Lifecycle)
- [事件目录中文参考：事件含义与触发时机](Event-Catalog-Reference-CN)
- [Console Route Registry 路由注册指南](Console-Route-Registry-Route-Registration-CN)
- [Schema UI 分层：画布节点、系统页面与插件设置页的边界](Schema-UI-Layering-CN)
- [Git 工作空间与多 Agent 并发开发手册](Git-Workspaces-for-Multi-Agent-Development-CN)

## Project Links

- [1flowbase repository](https://github.com/taichuy/1flowbase)
- [Installation and upgrade](https://github.com/taichuy/1flowbase#installation-or-upgrade)
- [Issues and feature requests](https://github.com/taichuy/1flowbase/issues)
- [Latest release](https://github.com/taichuy/1flowbase/releases)

## License

- [Software License and Rights Notice (English)](1flowbase-License-Agreement)
- [1flowbase 软件许可与权利声明（中文）](1flowbase%E2%80%90License%E2%80%90Agreement_cn)
