# Smart LLM Routing for AI Agents: One Endpoint, Many Models

[中文版](Smart-LLM-Routing-for-AI-Agents-CN)

Most AI agent clients start with one configured model. That is convenient for setup, but it becomes limiting very quickly:

```text
Simple tasks do not need the most expensive model.
Complex coding or reasoning tasks may need a stronger model.
Image, file, browser, or tool-heavy tasks may need a different model path.
Provider outages need fallback.
Customers should not configure every provider, key, model, and routing rule themselves.
```

Smart routing in 1flowbase solves this by turning routing into a workflow-backed virtual model endpoint.

Routing is not useful only because it picks a cheaper model. It is useful when you can see why a route was chosen, which branch spent the tokens, where fallback happened, and whether the final answer improved.

The external client still calls one model name. Behind that endpoint, 1flowbase can let the main model call a mounted routing tool, switch to a branch LLM, allow that branch LLM to use external tools, and return the result back to the main node as a tool result.

```text
Claude Code / Codex / Cursor / SDK
  -> one 1flowbase virtual model endpoint
  -> main LLM
  -> smart routing tool
  -> branch LLM with external tools
  -> tool result
  -> main LLM final answer
```

This is different from a hidden LLM router. You can inspect the route, tool call, branch model execution, token usage, latency, failure status, and final result in the run log.

## How this differs from the multimodal guide

The previous multimodal pattern mounts a vision model as a tool. The branch LLM reads uploaded image blocks and returns visual context to the main model.

Smart routing is more powerful:

- The branch LLM is allowed to take over the routed task.
- The branch LLM can call enabled external tools.
- The branch result returns to the main node as a structured tool result.
- The client still sees one normal model endpoint.

In other words:

```text
Multimodal mounting: the branch model reads media.
Smart routing: the branch model can work with tools and return the finished sub-result.
```

Use smart routing when the routed task needs tool access, not only another model's opinion.

## When to use smart routing

Good use cases:

- Route screenshot or file inspection to a model that can call `Read`, `Glob`, browser, OCR, or internal tools.
- Route simple classification, formatting, or extraction to a cheap or local model.
- Route complex coding, planning, or review to a stronger model.
- Route private data to a local or domestic provider.
- Route provider failures to a fallback model.
- Build one product-facing model endpoint while keeping provider complexity inside 1flowbase.

Avoid smart routing when:

- A normal single-model answer is enough.
- You do not want branch models to use tools.
- You cannot tolerate extra latency.
- You have not reviewed the branch model's tool permissions.

## Demo scenario

In this demo, the external client is Claude Code. The user only sends a normal request:

```text
uploads\test-01.png

看看这张图代码在哪里？
```

Claude Code does not need to know which model should inspect the image or which tools should be used. It only calls the 1flowbase virtual model endpoint.

![Claude Code sends a normal request to one model endpoint](assets/smart-routing/claude-code-smart-routing-demo.png)

Inside 1flowbase, the main LLM sees that image/file inspection should be handled by a mounted smart routing tool. That tool switches to the configured branch LLM, lets it use external tools, and returns the result to the main LLM.

## Workflow structure

A minimal workflow looks like this:

```text
Start
  -> Main LLM: user-facing reasoning and final answer
      -> Mounted tool: image_llm
          -> Branch LLM: task-specific model
          -> External tools: Read / Glob / browser / app tools
          -> Tool result: structured sub-result
  -> Main LLM: final response
```

The main model does not have to do every step itself. It can delegate a subtask to the smart routing tool, then use the returned result to answer the user.

## Step 1: Add a mounted LLM tool

Open the main LLM node settings, enable **Mount LLM**, then add a tool registration.

For the demo:

```text
Tool name: image_llm
Tool identifier: tool_1
```

Use a description that tells the main model when this route should be used. For example:

```text
Use this tool when the user asks to inspect an image, file path, screenshot, code location, UI screenshot, or uploaded media. The routed model may use enabled external tools to read files, inspect context, and return a structured result.
```

The important part is not the exact name. The important part is that the description gives the main model a clear routing policy.

## Step 2: Enable branch LLM and Smart routing mode

In the tool registration:

- Enable **Allow branch LLM**.
- Set **Tool mode** to `Smart routing`.
- Enable **open external tools**.

![Configure a mounted LLM tool with Smart routing and external tools](assets/smart-routing/smart-routing-tool-registration.png)

These switches change the behavior:

- **Allow branch LLM** lets the mounted tool call downstream LLM nodes.
- **Smart routing** tells 1flowbase that this is a routed work handoff, not a simple text transform.
- **open external tools** lets the branch LLM use the external tools you expose to it.

Only enable external tools for routes that actually need them. A branch model with tool access is more capable, but it also needs clearer boundaries.

## Step 3: Connect the branch model

Choose a branch LLM that matches the task.

Examples:

```text
image_llm       -> vision or UI inspection model
code_llm        -> stronger coding model
cheap_llm       -> cheap/local model for simple tasks
private_llm     -> local or domestic provider for private data
fallback_llm    -> fallback provider when the primary model fails
```

For the screenshot demo, the branch model can inspect the uploaded path, call tools such as `Read` or `Glob`, and return the relevant file locations and implementation details.

The branch result should be concrete:

```text
- files inspected
- likely code location
- relevant component or route
- evidence found
- next action or question
```

That makes the main LLM's final answer grounded in what the branch actually did.

## Step 4: Run from the client

Configure Claude Code, Codex, Cursor, OpenCode, Cline, Continue, LibreChat, or another client to call the published 1flowbase endpoint.

Conceptually:

```text
Base URL: your 1flowbase endpoint base URL
API key: your 1flowbase app key
Model: the published virtual model name
Protocol: Claude-compatible Messages API or OpenAI-compatible API
```

Then send a normal user request.

The client does not configure DeepSeek, GLM, Claude, Gemini, OpenRouter, fallback, branch tools, or model-specific routing rules. It just calls one model endpoint.

## Step 5: Inspect the smart routing log

Open **Log**, select the run, then open **Conversation log** and the **Track** tab.

In the demo run, the log shows:

- normal tool attempts such as `Glob` and `Read`
- `image_llm Smart routing Intercepted`
- `image_llm Smart routing Executed successfully`
- the tool input with `type: "visible_internal_llm_tool"`
- media reference such as `uploads/test-01.png`
- the final answer in the run details panel

![Inspect smart routing execution in the run log](assets/smart-routing/smart-routing-run-log.png)

This is the core value of 1flowbase. The router is not a black box. You can see which route was used, what the routed model received, which tools were available, and what came back to the main node.

## Recommended route decision schema

For production use, make the routing decision explicit. A branch or router node can output something like:

```json
{
  "task_type": "image_code_location",
  "risk_level": "medium",
  "reasoning_depth": "medium",
  "context_need": "workspace_files",
  "tool_access_required": true,
  "selected_route": "image_llm",
  "confidence": 0.82,
  "reason": "The user provided an uploaded image path and asked where the corresponding code is located."
}
```

This gives you something to audit later:

- Did the router choose the right branch?
- Did it route because the task was hard, visual, private, or tool-heavy?
- Did the branch model use the right tools?
- Did the route save cost or only add latency?

## Cost and quality warning

Smart routing should not mean "always use the cheapest model first."

In agent workflows, a cheaper model may need more retries, more tool loops, and more human correction. That can make the final outcome slower or more expensive.

Use the run log to compare:

```text
model selected
route reason
input tokens
output tokens
latency
tool calls
fallback events
final answer quality
```

The right metric is not only token price. The right metric is outcome quality, cost, and reliability for the full task.

## Troubleshooting

**The main model never calls the smart routing tool.**  
Strengthen the tool description. Mention the exact trigger: image path, screenshot, file inspection, code location, private data, fallback, or complex task.

**The branch model cannot use tools.**  
Check that **open external tools** is enabled and that the external tools are actually exposed to the routed branch.

**The wrong branch model is selected.**  
Make the routing instruction more specific. Separate task type, risk, context need, privacy need, and tool access need instead of relying only on token length.

**The route works but the answer is vague.**  
Require a structured branch result: files inspected, evidence, reasoning, and final sub-result.

**The workflow is too slow.**  
Use smart routing only for tasks that need it. Keep ordinary chat, simple formatting, and low-risk summaries on the main model path.

**The workflow is hard to trust.**  
Add route decision output and replay a small set of real tasks after changing the route prompt or branch model.

## Search terms this guide covers

This guide is relevant if you are searching for:

```text
smart LLM routing
LLM router for AI agents
dynamic model routing
model router
AI agent model routing
per-message model selection
per-task model selection
OpenAI-compatible endpoint
OpenAI-compatible proxy
Claude Code model routing
Codex model routing
Cursor model routing
workflow-backed model endpoint
multi-model agent workflow
model routing observability
cost attribution for LLM routing
route decision trace
one endpoint many models
```

## Core idea

```text
Your customer configures one model endpoint.
1flowbase runs the model routing workflow behind it.
The routed model can use tools, return a tool result, and stay visible in the trace.
```

If you are building AI agents, coding agents, or model-powered products, smart routing lets you keep the client simple while moving provider choice, tool access, fallback, and cost visibility into a workflow you control.

## Related links

- [1flowbase repository](https://github.com/taichuy/1flowbase)
- [Token Bill of Materials for Claude Code Agents](Token-Bill-of-Materials-for-Claude-Code-Agents)
- [Make GLM-5.2 See Images in Claude Code with 1flowbase](Make-GLM-5.2-See-Images-in-Claude-Code-with-1flowbase)
- [Fusion-Style Workflows: Publish a Multi-Model Panel as an Observable Virtual Model](Fusion-Style-Workflow)
