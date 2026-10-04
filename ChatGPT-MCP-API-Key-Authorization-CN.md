# ChatGPT MCP：使用 API Key 完成 OAuth 授权

ChatGPT 通过 OAuth 连接受保护的 MCP。用户在 **1flowbase 自己的授权页**填写已有用户 API Key、核对工作区和 MCP 实例后授权，不需要登录管理后台。原 API Key 不发送给 ChatGPT，不放入 URL；ChatGPT 获得独立的访问令牌与刷新令牌。

## 部署

1. 部署包含此功能的 API 和前端，运行正式 migrations。
2. 设置 API 服务环境变量，值是用户和 ChatGPT 都能访问的**网站 origin**，不包含 `/api`、MCP 路径、查询参数或凭据：

   ```dotenv
   API_MCP_OAUTH_ISSUER=https://1flowbase.example.com
   ```

   未设置时 OAuth 关闭。生产必须使用 HTTPS；本地开发允许 loopback HTTP。修改后重启 API。Docker 的三种应用 compose 文件均透传该变量。
3. Web、API 与授权页使用同一公开 origin。反向代理应将 `/api/` 和 `/.well-known/oauth-*` 转给 API，`/mcp/authorize` 转给前端。仓库 Nginx 和 Vite 配置已包含对应路由。
4. 确认 Cloudflare/WAF 没有阻止 ChatGPT 获取元数据、注册客户端或调用 MCP；这些机器请求不能要求浏览器挑战。不要通过关闭 MCP 鉴权解决网络拦截。

OAuth 公开地址是服务端配置真值，不从不可信 `Host` 或 `X-Forwarded-Host` 推断。公开地址改变后应重新建立连接。

## 图文操作

以下两张截图来自当前实现的本地浏览器界面，使用模拟 API 响应展示操作，工作区与实例名称均为示例；不是线上 ChatGPT 已连接成功的证明。截图为英文界面，步骤同时给出中文按钮名称。

### 第一步：取得 MCP 服务器地址


打开「设置 → MCP → 连接客户端 → ChatGPT」，确认 OAuth 配置已启用，复制服务器 URL。准备一个有效的 **1flowbase 用户 API Key**；它所属的工作区应包含你要连接的 MCP 实例。

如果显示「此部署尚未启用 ChatGPT 授权」，先完成上面的部署配置。

### 第二步：在 ChatGPT 创建连接

在 ChatGPT 的自定义 MCP 创建入口填写：

| 配置项 | 填写方式 |
| --- | --- |
| 服务器 URL | 第一步复制的完整 URL |
| 身份验证 | OAuth |
| 注册方式（如界面提供） | 动态客户端注册（DCR） |
| OAuth 客户端 ID / 密钥 | 使用 DCR 时无需手工填写；不要填入用户 API Key |

创建并连接后，浏览器应打开 1flowbase 的授权页面。ChatGPT 的入口名称可能随版本变化；本指南未附真人 ChatGPT 账号操作截图。

### 第三步：填写 API Key 并验证

确认当前页面属于你部署的 1flowbase 域名，在 **API key** 输入框填写 Key，然后点击 **验证 API Key / Verify API key**。

![步骤三：在 1flowbase 授权页面填写 API Key 并点击验证](assets/chatgpt-mcp/authorize-key.png)

Key 仅提交到 1flowbase 验证，不会发送给 ChatGPT，也不需要账号密码登录后台。输入框为空时，验证按钮不可用。若不想连接，可点击 **拒绝授权 / Deny authorization**。

### 第四步：核对工作区和实例，确认授权

验证通过后，页面会清空 Key 输入并展示服务端解析出的信息：

- **Requesting client**：申请授权的客户端，此处为 ChatGPT。
- **MCP instance**：准备授权的 MCP 实例。
- **Authorized workspace**：该 Key 对应的授权工作区。

![步骤四：核对工作区和 MCP 实例，然后确认授权](assets/chatgpt-mcp/authorize-consent.png)

确认无误后，点击 **同意授权并返回 / Authorize and return**。若 Key 对应的工作区不对，点击 **使用其他 API Key / Use another API key**，重新验证后再授权。

### 第五步：返回 ChatGPT 验证连接

浏览器返回 ChatGPT 后，检查连接状态，并尝试调用一个你有权限使用的工具。仅完成 Key 验证还不代表连接完成，仍需点击确认授权并成功回跳。

不需要在「MCP 客户端配置」弹窗保存 API Key。已有通用、Codex、Claude Code、OpenCode 的请求头接入方式保持可用。

## 权限与失效

- OAuth 只授权指定 MCP 实例和对应 Key 的工作区，不能用该令牌登录管理台或访问其他实例。
- 后端每次使用令牌都重新校验原 Key、用户及角色权限；实际工具调用继续通过既有业务权限检查。
- 后台网页登录会话到期不会使该连接失效。
- 访问令牌最长有效 1 小时，到期后使用刷新令牌续期；刷新令牌轮换，重复使用旧刷新令牌会使关联授权失效。
- 每次授权最长持续 30 天，刷新不会延长这个总期限；届时需在 ChatGPT 重新连接并填写有效 Key 授权。原 Key 更早失效时，连接也会提前失效。
- 原 Key 到期、撤销或用户被禁用后，访问和刷新都应失败。可通过撤销原 Key 终止其关联连接；恢复使用需填写有效 Key 重新授权。
- 授权请求或授权码过期、刷新失败时，从 ChatGPT 重新连接，不要反复复用旧授权页面。

## 协议与验证边界

采用授权码 + PKCE S256，客户端注册只接受 ChatGPT 的 HTTPS 回调；不支持任意客户端回调或 CIMD 外部元数据获取。授权码与刷新令牌由数据库原子消费，持久化的是令牌 hash 和关联数据，而不是 API Key 原文。

本地已验证真实 PostgreSQL 上的核心授权、刷新与撤销行为，以及模拟 API 下的授权界面。HTTP Cookie / Origin / 401 / PAT 适配器的完整端到端运行仍未验证。真实 ChatGPT 账号的授权回跳、公网证书和 Cloudflare 可达性需要在部署后验证，不能由本地测试替代。

参考：[OpenAI MCP 认证要求](https://developers.openai.com/apps-sdk/build/auth/)；[MCP Rust SDK OAuth 示例](https://github.com/modelcontextprotocol/rust-sdk/blob/main/examples/servers/src/complex_auth_streamhttp.rs)。示例用于核对协议形状，不复用其演示用内存令牌存储或日志策略。

## 常见问题

| 现象 | 处理方式 |
| --- | --- |
| 后台登录会话过期 | 不影响已建立的 MCP OAuth 授权；无需为了续期重新登录管理台。 |
| API Key 验证失败 | 检查 Key 是否有效、用户是否启用、工作区与实例是否匹配；使用有效 Key 重新验证。 |
| 授权页提示请求无效或过期 | 从 ChatGPT 重新发起连接，不要复用旧授权页地址。 |
| 连接在授权 30 天后失效 | 从 ChatGPT 重新连接并填写有效 Key；自动刷新不会延长授权总期限。 |
| Key 已撤销或相关权限发生变化 | 原授权可能失效，使用当前权限下的有效 Key 重新授权。 |
| 元数据或 MCP 请求返回 Cloudflare 挑战 / 403 | 检查公开路由和 WAF 策略，让必要的机器请求可达；保留 MCP 的 OAuth 鉴权。 |

## 版本与源码

本页对应 2026-10-04 合入 `dev` 的实现（`ef72ab63b`）。部署需要包含该功能的前后端及数据库迁移；发布本文不代表线上已经升级。

- [仓库接入说明](https://github.com/taichuy/1flowbase/blob/dev/docs/integrations/chatgpt-mcp.md)
- [实现与验收记录](https://github.com/taichuy/1flowbase/issues/2249)
