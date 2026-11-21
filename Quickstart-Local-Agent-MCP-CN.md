# 快速接入：让本地 Agent 通过 MCP 接管 1flowbase

[English version](Quickstart-Local-Agent-MCP)

你可以把 1flowbase 暴露为一个远程 HTTP MCP 服务器，交给本地 Agent（Codex CLI、Codex App、Claude Code、OpenCode 或任意支持 HTTP MCP 的客户端）直接发现并调用工作区内的能力。

```text
设置 → MCP 管理：复制官方 1flowbase 实例（脱离配置包更新覆盖）
                          ↓
      编辑复制出的实例：将状态从 draft 改为 enabled
                          ↓
   点击「连接客户端」：生成并填入 1flowbase 用户 API Key
                          ↓
按客户端接入：
  ├─ Codex / Claude Code / OpenCode ──► 复制 CLI 一键命令执行
  ├─ Codex App 桌面端               ──► 图形界面填 URL + Authorization 标头
  ├─ 通用 HTTP MCP 客户端           ──► 复制「通用」标签的完整 JSON
  └─ ChatGPT Web 端                 ──► 使用 OAuth 自动发现（见专篇）
                          ↓
     在本地 Agent 中执行一次只读目录查询，确认接管成功
```

> 本文截图来自实际控制台页面，域名与 API Key 均已脱敏打码；示例地址统一使用 `https://YOUR_HOST`、示例实例 ID 使用 `1flowbase_copy`，操作时请替换为你的实际访问地址与实例 ID。

---

## 准备工作

- 1flowbase 服务已运行，且运行本地 Agent 的机器能够访问该服务地址（本机调试可用本机地址，跨机器访问请使用公网或局域网可达的 HTTPS 地址，不要填 `localhost`）。
- 当前登录账号具备 **MCP 管理** 与 **API Key 管理** 权限。
- 所在工作区已存在官方内置的 `1flowbase` MCP 实例（配置包来源通常为 `1flowbase/application-template@...`）。

---

## 第一步：复制官方 MCP 实例

**为什么要先复制，而不是直接修改官方实例？**

官方内置的 `1flowbase` 实例绑定了配置包来源（如 `1flowbase/application-template@1.0.0`），后续系统或官方配置包更新时可能会覆盖内置实例的目录与配置。先复制出一个独立实例，再把本地 Agent 接到复制实例上，可以避免升级冲掉你的自定义分组、裁剪和接入配置。

复制实例的行为说明：
- 新实例脱离原配置包来源（「配置包来源」显示为 `-`），不受后续官方包更新覆盖；
- 自动复制原实例的分组目录、Tool 挂载、描述、默认入口路径与目录发现配置，并复用全局 Tool 定义；
- **不会**复制原实例已保存的客户端 API Key 凭据；
- 复制完成后默认处于 `draft`（草稿）状态，需要手动启用。

操作步骤：

1. 进入 **设置 → MCP 管理**（`/settings/mcp-management`），在 **MCP 实例** 标签页找到官方的 `1flowbase` 实例。
2. 点击该行右侧的 **更多操作**（`⋮`），选择 **复制实例**。

![第一步：在 MCP 实例列表中找到官方 1flowbase 实例，点击更多操作 → 复制实例](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/local-agent-mcp/01-copy-official-instance.png)

3. 在 **复制 MCP 实例** 弹窗中填写新的 `instance_id` 和 **实例名称**（例如都填写 `1flowbase_copy`），点击 **复制**。

![第二步：在复制 MCP 实例弹窗中填写 instance_id 与实例名称](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/local-agent-mcp/02-copy-instance-modal.png)

---

## 第二步：启用复制后的实例

新复制的实例初始状态为 `draft`，在此状态下外部客户端无法调用。需要将其切换为 `enabled`：

1. 在列表中找到刚创建的 `1flowbase_copy`，确认当前状态为 `draft`，点击右侧操作栏的 **编辑** 图标（铅笔图标）。

![第三步：复制出的实例默认状态为 draft，点击编辑按钮修改状态](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/local-agent-mcp/03-copied-instance-draft.png)

2. 在 **编辑** 弹窗中，将 `status` 从 `draft` 修改为 `enabled`，点击 **确定** 保存。

![第四步：将 status 修改为 enabled 并保存](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/local-agent-mcp/04-enable-instance.png)

---

## 第三步：获取客户端配置并填入 API Key

1. 回到 **MCP 实例** 列表，确认 `1flowbase_copy` 状态已变为 `enabled`，点击操作栏的 **连接客户端** 图标（链接图标）。

![第五步：点击启用实例操作栏的连接客户端图标](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/local-agent-mcp/05-connect-client-entry.png)

2. 打开 **MCP 客户端配置** 弹窗后，完成 API Key 准备：
   - 如果还没有可用的用户 API Key，点击右上角 **生成 API Key**（会跳转到 `/settings/api-key-authentication`）创建一个新的用户 API Key。
   - 将生成的 API Key（通常形如 `pat_...`）粘贴到弹窗中的 **API Key** 输入框；下方各客户端标签页会自动把 Key 拼入配置或命令中。
   - 如希望下次打开弹窗时不必重复粘贴，可点击右下角 **保存**（Key 会按当前用户、工作区与 MCP 实例加密存储，随时可点 **清除认证** 删除）。

![第六步：在 MCP 客户端配置弹窗中生成并填入 API Key](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/local-agent-mcp/06-client-config-modal.png)

> **安全提示**：弹窗生成的客户端命令或 JSON 会将 API Key 明文写入本机客户端的用户级配置文件，并替换同名 MCP 配置。请勿把包含真实 Key 的命令、配置文件或截图提交到仓库或公开分享。

---

## 第四步：按客户端接入 MCP

**MCP 客户端配置** 弹窗按顺序提供 5 个标签页：`通用`、`ChatGPT`、`Codex`、`Claude Code`、`OpenCode`。请按你使用的客户端选择对应方式：

| 客户端 | 推荐入口 | 认证方式 |
| --- | --- | --- |
| **Codex CLI** | 弹窗 **Codex** 标签（一键命令） | `Authorization: Bearer <API_KEY>`（写入 `~/.codex/config.toml`） |
| **Claude Code CLI** | 弹窗 **Claude Code** 标签（一键命令） | `Authorization: Bearer <API_KEY>`（写入用户级 MCP 配置） |
| **OpenCode CLI** | 弹窗 **OpenCode** 标签（一键命令） | `Authorization=Bearer <API_KEY>`（CLI 写入用户级配置） |
| **Codex App（桌面端）** | 应用内「插件 → MCP」图形界面 | 表单填写 URL + `Authorization: Bearer <API_KEY>` 标头 |
| **其他 HTTP MCP 客户端** | 弹窗 **通用** 标签（完整 JSON） | HTTP Header `Authorization: Bearer <API_KEY>` |
| **ChatGPT Web 端** | 弹窗 **ChatGPT** 标签 | OAuth 自动发现 + 1flowbase 授权页（无需在弹窗填 Key） |

### 方式 A：CLI 一键接入（Codex / Claude Code / OpenCode）

填入 API Key 后，切换到对应的客户端标签页，按当前操作系统选择命令直接粘贴到终端执行：

- **Codex CLI**：提供 **macOS / Linux Shell**、**Windows PowerShell**、**Windows CMD** 三种一键安装/更新命令，以及对应的 `codex mcp remove` 移除命令。命令会先清理同名旧配置，再以 HTTP Header 方式写入 `${CODEX_HOME:-~/.codex}/config.toml`。
- **Claude Code CLI**：提供 **macOS / Linux Shell** 与 **Windows PowerShell** 命令，先清理同名用户级配置，再通过 `claude mcp add --scope user --transport http` 写入新配置；同时提供一键移除命令。
- **OpenCode CLI**：提供 **macOS / Linux Shell** 与 **Windows PowerShell** 安装命令（`opencode mcp add ...`）。当前 OpenCode CLI 尚不支持通过命令移除 MCP 配置，如需移除请手工编辑 `~/.config/opencode/opencode.json`（或 `opencode.jsonc`）删除对应实例。

### 方式 B：Codex App 桌面端图形界面接入

如果你使用 Codex App 桌面客户端，可以在图形界面中直接添加远程 HTTP MCP 服务器（或先用方式 A 写入 `config.toml` 后重启应用自动识别）：

1. 打开 Codex App，进入左侧 **设置 → 集成 → 插件**，切换到 **MCP** 标签页。
2. 点击右上角 **添加**，选择 **添加 MCP 服务器**。

![第七步：在 Codex App 的设置 → 插件 → MCP 中点击添加 MCP 服务器](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/local-agent-mcp/07-codex-app-add-mcp.png)

3. 按表单填写连接信息并点击 **保存**：
   - **URL**：填写实例端点，格式为 `https://YOUR_HOST/api/mcp/1flowbase_copy`（与「通用」标签 JSON 中的 `url` 一致；下图以演示实例 `1flowbase_lw` 为例，实际请替换为你自己的 `instance_id`）。
   - **标头（Headers）**：新增一条请求头，键填 `Authorization`，值填 `Bearer <你的 API Key>`（注意 `Bearer` 与 Key 之间有一个空格）。
   - 若不想在配置表单中明文存放 Key，也可使用界面提供的 **Bearer 令牌环境变量** 或 **来自环境变量的标头** 注入。
4. 保存后返回 MCP 服务器列表，确认该服务器的启用开关已打开。

![第八步：在 Codex App 中填写 MCP 服务器 URL 与 Authorization Bearer 标头](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/local-agent-mcp/08-codex-app-mcp-form.png)

### 方式 C：通用 JSON 配置（其他支持 HTTP MCP 的客户端）

如果你使用其他支持 Streamable HTTP / Remote HTTP MCP 的本地 Agent 或 IDE，可以直接复制弹窗 **通用** 标签下的完整 JSON 配置，放入客户端对应的 `mcpServers` 配置段中：

```json
{
  "type": "http",
  "url": "https://YOUR_HOST/api/mcp/1flowbase_copy",
  "headers": {
    "Authorization": "Bearer <你的 API Key>"
  }
}
```

### 方式 D：ChatGPT Web 端接入

ChatGPT Web 端采用 **OAuth 自动发现 + 1flowbase API Key 授权页** 流程，不需要在「MCP 客户端配置」弹窗中填写或保存 API Key。完整步骤请直接查看专篇文档：[把 1flowbase 连接到 ChatGPT：自动发现 → API Key 授权](ChatGPT-MCP-API-Key-Authorization-CN)。

---

## 第五步：验证本地 Agent 已接管 1flowbase

完成配置后，重启或刷新你的本地 Agent 客户端，使新 MCP 配置生效。

1. **查看已加载的工具**：1flowbase 采用目录式虚拟工具暴露机制，连接成功后客户端不会一次性加载数百个底层接口，而是固定暴露 4 个元工具：
   - `mcp_list`：浏览当前实例下的分组与工具目录
   - `mcp_get`：查看某个工具的详细说明与参数结构
   - `mcp_call`：执行具体工具调用
   - `mcp_result`：当返回内容超过内联预算时分页续读完整结果
2. **发一条只读指令验证**：在本地 Agent 对话框中输入类似指令：
   > “用 1flowbase MCP 列出根目录下的可用分组，先不要执行任何写操作。”
3. **完成标志**：Agent 成功调用 `mcp_list` 并返回你在 1flowbase 实例中配置的分组列表，说明连接、认证与工作区路由全部打通。

---

## 常见问题与排障

| 现象 | 常见原因与排查方式 |
| --- | --- |
| 连接报 404 或提示实例不可用 | 核对第二步是否已将复制实例的 `status` 从 `draft` 改为 `enabled`，并检查 URL 末尾的 `instance_id` 拼写是否完全一致。 |
| 报 401 / 403 鉴权失败 | 检查请求头是否为 `Authorization: Bearer <API_KEY>`（`Bearer ` 后有空格，无多余换行或引号）；确认该 API Key 未过期/未撤销，且所属用户与工作区包含该 MCP 实例。 |
| 本机客户端连不上远端 1flowbase | 检查 URL 是否误填了 `localhost` 或 `127.0.0.1`；跨机访问需使用客户端可达的域名/IP 及端口，并确认反向代理已转发 `/api/mcp/*`。 |
| 客户端里只看到 4 个工具而不是 294 个 | 这是 1flowbase 的正常设计：通过 `mcp_list` / `mcp_get` / `mcp_call` / `mcp_result` 按需发现和调用，避免一次性撑爆上下文窗口。 |
| 需要更换或回收 API Key | 在 **设置 → API key**（`/settings/api-key-authentication`）吊销旧 Key 并重新生成，然后在客户端重新执行一键更新命令或更新标头；如曾在弹窗点过「保存」，同步点击「清除认证」或更新保存。 |
| Codex CLI 重新执行命令是否会重复追加配置 | 不会；弹窗生成的命令会先执行 `codex mcp remove` 清理同名条目后再写入新配置。 |
