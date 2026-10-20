# GitHub 一键登录

[返回插件扩展](Plugin-Extensions-CN) · [插件源码](https://github.com/taichuy/1flowbase-official-plugins/tree/main/runtime-extensions/@taichuy/github-login)

在认证中心新建 GitHub 登录入口后，用户在登录方式列表点击“GitHub”即可直接发起授权，完成后进入 1flowbase。管理员可以决定是否允许新用户注册，以及首次注册时要求 GitHub 账号已注册满几年。

首次使用可能仍需要在 GitHub 登录和同意授权。“一键登录”表示不需要再为 1flowbase 输入另一套密码。

## 准备工作

- 使用包含本次受管 GitHub 认证支持的宿主构建。插件最低兼容发行目标为 **0.5.8**；截至 2026-10-20，已发布的 **v0.5.7 不含此能力**，不能只升级到该旧发行版。本文演示使用包含本次改动的 `dev` 构建，具体提交见文末验证记录。
- 准备浏览器可访问的固定站点地址。本文演示 `https://1flowbase.taichuy.cn`；部署到自己的环境时替换为自己的域名。
- 在 GitHub 的 **Settings → Developer settings → OAuth Apps → New OAuth App** 创建应用。

GitHub OAuth App 的两个地址示例：

| 字段 | 示例 |
| --- | --- |
| Homepage URL | `https://1flowbase.taichuy.cn` |
| Authorization callback URL | `https://1flowbase.taichuy.cn/api/public/auth/external/callback` |

宿主需要配置固定公开 origin，修改后重启后端：

```dotenv
API_AUTH_PUBLIC_ORIGIN=https://1flowbase.taichuy.cn
```

本地使用外网穿透时，前端端口和 `/api` 代理都要能正常访问后端。OAuth App 回调地址应指向公开域名，不填写后台设置页地址，也不填写只在服务器上可访问的 localhost。

保存 GitHub 提供的 **Client ID**，并生成 **Client Secret**。Client Secret 只填入后台密钥表单，不放进登录区块、URL、截图或公开文档。登录仅申请读取已验证邮箱所需的 `user:email` 权限，不申请仓库 `repo` 权限。

## 1. 安装并启用插件

进入 **设置 → 扩展中心**，安装并启用 **GitHub 一键登录**。如果使用本机验证包，选择上传对应平台的 `.1flowbasepkg` 文件；正式发行包使用扩展中心的官方来源。

安装和启用是两个步骤。启用后宿主会为该认证贡献准备精确执行权限，插件才能验证身份和使用宿主 HTTP 出口。

本文验证的开发构建仍报告版本号 `0.5.7`，本机使用独立的 `0.1.0-dev.20261020.3` 验收包，通过正式上传和启用流程安装。该本地上传流程实际只要求确认自构建包的风险，没有出现版本兼容性确认。官方目录会依据插件声明的最低宿主版本检查兼容性；若使用已包含认证改动的开发构建，需先核对源码再处理其兼容性提示。普通已发行 `v0.5.7` 用户应升级宿主，确认提示不能替代缺失能力。

![扩展中心中的 GitHub 登录插件，完整 PC 页面](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/01-extension-center.png)

## 2. 从认证模板新建登录入口

打开 **设置 → 认证中心**（`/settings/auth-center`），点击新建，认证类型选择 **GitHub 一键登录**，填写入口名称并保存。

![认证中心选择 GitHub 登录模板，完整 PC 页面](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/02-create-entry.png)

打开新入口的配置表单：

| 配置 | 如何填写 |
| --- | --- |
| 客户端 ID | GitHub OAuth App 的 Client ID |
| 客户端密钥 | GitHub OAuth App 的 Client Secret |
| 回调地址 | 宿主生成的只读地址；原样复制到 GitHub OAuth App |
| 允许新用户注册 | 开启后，符合条件的未知 GitHub 身份可以注册为普通成员 |
| GitHub 账号最低注册年限 | 非负整数，`0` 表示不限；仅检查首次注册 |

保存后密钥不会回显。再次编辑时留空会保留原密钥，填写新值则替换。确认配置完成后启用入口。

插件默认关闭新用户注册。如果希望 GitHub 首次登录创建独立的本站账号，请明确开启“允许新用户注册”；新账号使用普通成员权限。已有账号则可以保持注册关闭，登录后主动绑定 GitHub。

![GitHub 认证入口完整配置页面，填写真实凭据前截图](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/03-configuration.png)

## 3. 已有账号先绑定 GitHub

如果已经有 1flowbase 账号，先用原有方式登录，进入 **个人中心 → 安全设置**，在外部账号绑定中点击 **绑定 GitHub**，按提示完成 GitHub 授权。

![个人安全设置中的外部账号绑定，完整 PC 页面](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/04-link-account.png)

绑定必须在同一次有效登录会话中完成。同一 GitHub 身份只能关联一个本地账号；绑定不会改变本地账号的角色或权限。复制登录入口也不会自动绑定任何用户。

## 4. 使用 GitHub 登录

退出当前账号，在登录方式列表点击 **GitHub**，即直接进入 GitHub 授权，完成后返回 1flowbase。无需再打开包含第二个登录按钮的中间页面。

若直接打开 GitHub 入口链接，或站点只有这一个登录入口，页面会显示一个 GitHub 按钮，由用户点击发起。取消授权或登录失败后不会自动跳转重试。

![登录方式列表中的 GitHub 入口，完整 PC 页面](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/05-sign-in.png)

## 注册规则如何生效

| 当前情况 | 结果 |
| --- | --- |
| GitHub 身份已绑定本地账号 | 直接登录；不受首次注册开关和最低年限限制 |
| 未绑定，关闭新用户注册 | 不创建账号；提示先登录已有账号并绑定 |
| 未绑定，开启注册且达到最低年限 | 使用已验证主邮箱创建普通成员和外部身份绑定 |
| 未绑定，但未达到最低年限 | 拒绝首次注册并说明账号年龄要求 |
| 未绑定，没有已验证主邮箱 | 提示先在 GitHub 验证主邮箱 |
| 邮箱已被已有账号使用 | 不自动合并；先登录已有账号，再显式绑定 |
| 本地账号、登录入口或插件停用 | 拒绝登录 |

最低年限按 GitHub 返回的账号创建时间计算 **UTC 日历周年**。例如设置 `1` 时，要到下一年的对应日期和时间才满足条件；2 月 29 日的周年在非闰年按 2 月 28 日计算。该规则只控制新注册，不会把已绑定用户踢出登录。

自动注册的成员使用现有默认普通成员角色，不创建密码登录身份，也不会因 GitHub 账号名称或邮箱相同取得已有用户权限。

首次注册会按下表初始化个人资料：

| 本站字段 | 来源与规则 |
| --- | --- |
| 账号 | 优先使用 GitHub 用户名；与已有账号重名时自动添加唯一后缀 |
| 昵称 | GitHub 公开名称；为空时使用 GitHub 用户名 |
| 头像 | GitHub 头像地址 |
| 邮箱 | GitHub 已验证的主邮箱 |
| 真实姓名 | 留空，公开名称不作为实名证明 |

这些资料只在首次建号时初始化。再次登录不会覆盖你在本站修改过的资料；已有账号主动绑定 GitHub，也不会改写原账号资料或权限。GitHub 身份仍按不可变数字 ID 识别，用户名只用于首次账号初始化。

## 常见问题

**GitHub 提示回调地址不匹配（The redirect_uri is not associated with this application）**

核对 GitHub OAuth App、认证中心只读回调地址和 `API_AUTH_PUBLIC_ORIGIN`。三者的协议、域名和路径需要一致。必须编辑当前 Client ID 对应应用的 **Authorization callback URL**；只修改 Homepage URL 不会修复回调配置。修改公开 origin 后重新启动后端，再从本站重新发起授权，不复用旧链接。

**授权后提示请求过期或已使用**

OAuth 登录事务有效期为 10 分钟，并绑定发起授权的浏览器。不要复制回调 URL 到另一浏览器，也不要刷新或重复使用旧回调；返回登录页重新发起。

**关闭注册后，新用户无法登录**

这是预期行为。关闭注册仍允许已有绑定账号登录；已有本地账号的用户应先用原方式登录，再在安全设置绑定 GitHub。

**邮箱相同，为什么没有直接登录原账号？**

邮箱相同不代表用户允许账号合并。平台按 GitHub 不变的数字用户 ID 与认证连接解析身份，关联已有账号必须显式绑定。

**更改 GitHub 用户名是否会丢失绑定？**

不会仅因用户名变化而丢失。身份使用 GitHub 数字 ID，不使用可修改的用户名或邮箱作为主体标识。

**为什么 GitHub 名称没有自动填入真实姓名？**

GitHub 的公开名称是可自由修改的展示名称，会用于初始化昵称。真实姓名需要用户自行填写，不从公开名称推断。

**怎样替换泄露的 Client Secret？**

先在 GitHub OAuth App 中生成新密钥，更新认证中心表单，再撤销旧密钥。不要依赖后台回显找回旧密钥。

## 实现与验证边界

GitHub 插件负责授权 URL、token 兑换、GitHub 用户资料及账号年龄规则。宿主负责密钥加密、浏览器绑定、state 和 PKCE、一次性回调、内部用户事务、显式绑定以及正常会话签发。

本文截图均来自实际浏览器，尺寸为 1920×1080，保留页面导航及上下文。配置截图在填入真实凭据之前拍摄。

- 宿主实现已合入 `dev`：[6705dc0a](https://github.com/taichuy/1flowbase/commit/6705dc0a23ba125daaa86b130e85099b1e3e9359)；插件实现已合入官方插件仓库 `main`：[e4e8586b](https://github.com/taichuy/1flowbase-official-plugins/commit/e4e8586b8b538b9b378c8fe820b153bc05ff0133)。
- [专项 CI](https://github.com/taichuy/1flowbase/actions/runs/39355993677)：93 项通过，包含认证契约、首次注册资料映射、并发账号重名、事务回滚、既有账号资料保护、OAuth 安全边界及入口动作。插件行为测试 8 项通过。
- 本机实际验证：插件上传启用、模板创建、凭据保存与留空保留、整数年限校验、公共接口密钥隔离、公开域名跳转、浏览器绑定、取消与重放拒绝。
- 真实 GitHub 授权及首次注册已由使用者完成。本文截图展示配置和登录入口，不包含个人密码、验证码或 OAuth 回调参数。资料映射修正已由上述真实 PostgreSQL 测试验证。
- 本文演示的是开发安装包；正式分发状态请以[插件仓库 Releases](https://github.com/taichuy/1flowbase-official-plugins/releases)为准。源码合入不代表已发布兼容的宿主发行版。
