# GitHub 登录与账号绑定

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

进入 **设置 → 扩展中心**，安装并启用 **GitHub**。如果使用本机验证包，选择上传对应平台的 `.1flowbasepkg` 文件；正式发行包使用扩展中心的官方来源。

安装和启用是两个步骤。启用后宿主会为该认证贡献准备精确执行权限，插件才能验证身份和使用宿主 HTTP 出口。

本文验证的开发构建仍报告版本号 `0.5.7`，本机使用独立的 `0.1.0-dev.20261020.4` 验收包，通过正式上传和启用流程安装。该本地上传流程实际只要求确认自构建包的风险，没有出现版本兼容性确认。官方目录会依据插件声明的最低宿主版本检查兼容性；若使用已包含认证改动的开发构建，需先核对源码再处理其兼容性提示。普通已发行 `v0.5.7` 用户应升级宿主，确认提示不能替代缺失能力。

![扩展中心中的 GitHub 登录插件，完整 PC 页面](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/01-extension-center.png)

## 2. 从认证模板新建登录入口

打开 **设置 → 认证中心**（`/settings/auth-center`），点击新建，认证类型选择 **GitHub**，填写入口名称并保存。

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

![GitHub 认证入口完整配置示例，客户端 ID 为示例值，密钥不回显](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/03-configuration.png)

## 3. 管理个人登录方式

进入 **个人中心 → 安全设置**（`/me/security`）。默认打开 **账号密码** 标签；启用的认证插件会声明自己的标签，例如 **GitHub**。同一插件的多个登录入口归在同一个标签内。

![默认账号密码标签，完整 PC 页面](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/06-password-tab.png)

账号密码标签会说明是否已设置密码。GitHub 注册的新账号没有本地密码：点击使用已绑定 GitHub 验证身份，完成授权后回到本站，再设置并确认至少 8 个字符的新密码。验证仅对当前账号和当前浏览器会话有效，5 分钟内只能使用一次；完成设置后旧登录会话失效，需要重新登录。

已有密码的账号仍通过输入原密码修改密码。仅有邮箱资料不代表已经设置密码。

![GitHub 验证后首次设置密码，完整 PC 页面，未填写密码](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/07-first-password-verified.png)

### 绑定已有账号

如果已经有 1flowbase 账号，先用原有方式登录，打开 **GitHub** 标签，点击绑定入口，完成 GitHub 授权。首次 GitHub 注册则创建独立的本站账号，不按相同邮箱或用户名自动合并。

GitHub 标签显示当前绑定状态、GitHub 账号、昵称、头像、个人主页及绑定时间。插件或入口停用后，历史绑定信息仍可见，但不能用它登录或验证身份。

![个人安全设置中的 GitHub 标签，完整 PC 页面](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/04-link-account.png)

### 解绑和恢复

只有账号还保留另一种实际可用的登录方式，才允许解绑。GitHub 是唯一登录方式时，请先验证身份并设置密码，或绑定另一种可用方式。

解绑会保留 GitHub 不可变身份与原本站账号的历史关联，并记录解绑时间。解绑后直接在登录页使用同一 GitHub，不会创建新用户，也不会静默恢复绑定。请通过另一种方式登录原本站账号，在 GitHub 标签点击 **恢复绑定**，再次完成该 GitHub 的授权。

同一 GitHub 不能同时属于两个本站账号。如果绑定时提示冲突，可以切换本站账号或取消操作。账号迁移需要分别验证双方账号并明确确认；本批未提供跨账号迁移入口，也不会自动迁移角色、资源或合并账号。

## 4. 使用 GitHub 登录

退出当前账号，在登录方式列表点击 **GitHub**，即直接进入 GitHub 授权，完成后返回 1flowbase。无需再打开包含第二个登录按钮的中间页面。

若直接打开 GitHub 入口链接，或站点只有这一个登录入口，页面会显示一个 GitHub 按钮，由用户点击发起。取消授权或登录失败后不会自动跳转重试。

![登录方式列表中的 GitHub 入口，完整 PC 页面](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/github-login/05-sign-in.png)

## 注册规则如何生效

| 当前情况 | 结果 |
| --- | --- |
| GitHub 身份已绑定本地账号 | 直接登录；不受首次注册开关和最低年限限制 |
| 历史已解绑的 GitHub 身份 | 不建新账号、不自动恢复；使用其他方式登录原账号后主动恢复绑定 |
| 从未绑定，关闭新用户注册 | 不创建账号；提示先登录已有账号并绑定 |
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

**点击 GitHub 后为什么没有看到授权确认页？**

GitHub 已登录且此前授权过同一个 OAuth App 时，GitHub 可以直接返回本站，不再显示授权确认页。登录入口仍会先访问 GitHub，由 GitHub 验证当前身份。登录失败或取消后，本站保留登录方式选择页，需要主动点击重试，避免反复跳转。

**点击后等待较久，如何定位？**

分别查看开始跳转、GitHub 授权和本站回调三个阶段。回调需要兑换授权码，再读取 GitHub 身份资料和已验证的主邮箱；资料和邮箱查询可并行，但两者都必须成功，网络较慢时仍会等待。宿主对认证 HTTP 权限使用可并发的读取保护，撤权或停用仍须等待在途请求结束。

后端日志中的 `external authentication provider invocation` 和 `authentication HTTP exchange` 记录阶段、HTTP 状态、耗时及传输错误分类，不记录授权码、令牌、密钥或完整请求。失败返回的通用提示不能单独证明是账号删除、绑定残留或 GitHub 配置问题，应结合当次日志排查。

**授权后提示请求过期或已使用**

OAuth 登录事务有效期为 10 分钟，并绑定发起授权的浏览器。不要复制回调 URL 到另一浏览器，也不要刷新或重复使用旧回调；返回登录页重新发起。

**关闭注册后，新用户无法登录**

这是预期行为。关闭注册仍允许已有绑定账号登录；已有本地账号的用户应先用原方式登录，再在安全设置绑定 GitHub。

**邮箱相同，为什么没有直接登录原账号？**

邮箱相同不代表用户允许账号合并。平台按宿主验证的插件身份命名空间、签发者及 GitHub 不变的数字用户 ID 解析身份；同一可信插件的不同认证连接共用该身份。关联已有账号必须显式绑定。

**更改 GitHub 用户名是否会丢失绑定？**

不会仅因用户名变化而丢失。身份使用 GitHub 数字 ID，不使用可修改的用户名或邮箱作为主体标识。

**为什么 GitHub 名称没有自动填入真实姓名？**

GitHub 的公开名称是可自由修改的展示名称，会用于初始化昵称。真实姓名需要用户自行填写，不从公开名称推断。

**怎样替换泄露的 Client Secret？**

先在 GitHub OAuth App 中生成新密钥，更新认证中心表单，再撤销旧密钥。不要依赖后台回显找回旧密钥。

## 实现与验证边界

GitHub 插件负责授权 URL、token 兑换、GitHub 用户资料及账号年龄规则。宿主负责密钥加密、浏览器绑定、state 和 PKCE、一次性回调、内部用户事务、显式绑定、历史身份归属、最后可用登录方式保护、首次密码验证以及正常会话签发。绑定、解绑及恢复的身份和本地账号关联变化与审计日志在同一事务中提交。

本文截图均来自实际浏览器，尺寸为 1920×1080，保留页面导航及上下文。配置截图中的客户端 ID 使用示例值，密钥未展示；截图时未保存这些演示改动。

- 宿主源码已合入并推送 `dev`：[b4324cae1](https://github.com/taichuy/1flowbase/commit/b4324cae125b4930243562007e27aae6d865112e)；插件源码已合入并推送 `main`：[8863ad3](https://github.com/taichuy/1flowbase-official-plugins/commit/8863ad3187813f99754737fb99f67684f8848e78)。
- [后端专项 CI](https://github.com/taichuy/1flowbase/actions/runs/39367808472) 111 项通过；最终候选的后端源码与该 CI 一致。认证方式面板 10 项、既有登录与个人资料相关场景 21 项通过；插件行为测试 8 项通过。
- 已实际完成 GitHub 新注册、资料读取、默认账号密码与 GitHub 标签、最后登录方式保护、GitHub 验证首次密码资格、退出后再次登录同一账号。没有替使用者设置或修改密码。
- 解绑、恢复、跨连接身份归属、并发最后登录方式保护及审计回滚由真实 PostgreSQL 测试验证；首次密码写入和旧会话失效由受控 API 测试验证。高级跨账号迁移未提供自动入口。
- 本文演示的是开发安装包；正式分发状态请以[插件仓库 Releases](https://github.com/taichuy/1flowbase-official-plugins/releases)为准。源码合入不代表已发布兼容的宿主发行版。
