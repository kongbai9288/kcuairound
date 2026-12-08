# KCU 插件独立进程 · 出口网关契约（105 / 进程隔离主题）

> 主仓实现：`src/plugins/plugin_net_gate.rs`
> 主仓决策：`docs/decisions/105-plugin-process-isolation.md`
> 守卫：`scripts/plugin_net_gate_guard.py`（CI 一步）
>
> **同编号说明**：公仓已存在 `secure-api-catalog.md` / `round-105-secure-route.txt`
> （主题：271 条安全 API 目录 / 内路由 / 安全 CLI 闸门）。本文是**同一 105 编号下
> 的另一主题**——插件独立进程 + 断网 + 启动器转发，两份并存、互不覆盖、互不重写。
> 用户后续澄清：上一份 105 是此前被平台吞掉的对话里已下过的指令与交付，
> 按原话采纳，不推测被吞内容细节。

---

## 0. 需求一句话

插件跑在**另一个进程**里，插件侧出站**全部断网**；所有网络请求打到启动器侧
的防火墙/网关，由**启动器转发**，**响应也由启动器返回**。这样插件既不能自绘
微软登录窗口冒充启动器，也不能偷偷上传用户资料；资料默认留在用户/启动器侧。

## 1. 拓扑

```
[plugin_host 独立进程]  --egress DENY ALL (IPv4 + IPv6)--X--> Internet
        |
        | 本地 IPC：Windows named pipe / UDS / stdio framed
        | kcu.plugin.net.request
        | {plugin_id, request_id, method, target, scope, intent, ...}
        v
[firewall_gateway @ 启动器进程]
        |
        v
[launcher_core = 唯一出口] --真实请求--> 上游
        |
        | kcu.plugin.net.response
        | {origin=launcher_core, stripped=true, from_gateway=true, request_id}
        v
[plugin_host]  只拿到脱敏后的响应字节
```

| 角色 | 权限 |
| --- | --- |
| `launcher_core` | 唯一网络出口、文件系统、用户资料、登录面、防火墙策略 |
| `plugin_host` | CPU / 内存 / 本地 IPC；**无 socket、无文件直读、无子进程、无登录面** |
| `firewall_gateway` | 只收本地 IPC，不绑 WAN 端口 |
| `system_browser` | 仅 `launcher_core` 可拉起（PKCE + loopback） |

`firewall_plan()` 产出三条规则：插件进程 IPv4+IPv6 `deny_all_egress`、
启动器 `allow_sole_egress`、网关 `loopback_ipc_only`。
**规则是数据，不是已安装的 WFP 规则**；`status()` 里
`process_started / firewall_installed / real_forwarding` 三个全是 `false`。

## 2. 参考依据（先查再定）

| 参考 | 关键做法 |
| --- | --- |
| Chromium 多进程资源加载 | 所有网络由 browser 进程处理；renderer 用 IPC + 唯一 request id 转发，响应按同一 id 回传 |
| Chromium Process Trust Model | browser 持有机密/网络/文件；renderer 无网络无子进程；「低权进程已校验」不能当跳过校验的理由 |
| Chromium URLLoaderFactory | 浏览器铸造带 origin lock 的受限能力，敏感字段由浏览器填，不由低权进程声明 |
| Electron 沙盒 | renderer 默认沙盒，只能经 IPC 委派特权任务 |
| Arcade ADR 0004 / Arcadia 方案 | 不在核心进程加载原生插件；WASI P2 空 context、无允许网络地址；网络经宿主代理校验 HTTPS / 域名白名单 / 响应大小 / 超时；权限声明 ≠ 用户授予 |
| WFP per-process 出站规则 | 按可执行路径加 IPv4 + IPv6 出站阻断，白名单模式防外传；「直连受限」≠「所有流量必经代理」 |
| MSAL / Microsoft 标识平台 | 交互式登录用**系统浏览器** + PKCE + loopback；内嵌 WebView 破坏 SSO 且有窃取账号风险，主流 IdP 会拦截 |
| 104 登录页锁 | 登录页摘要编译期钉死，插件进程无写权限 |

## 3. 请求 / 响应信封

请求 `kcu.plugin.net.request`：

```json
{
  "plugin_id": "com.kcu.alpha",
  "request_id": "req-001",
  "origin_role": "plugin_host",
  "method": "GET",
  "target": "https:api.example.test/v1",
  "body_bytes": 0,
  "scope": "none",
  "intent": "network",
  "declared_capability": "net.read",
  "user_consent": false
}
```

- `plugin_id` 反向域名；`method` 六种白名单；`request_id` 非空 ≤64 字节。
- `target` 是不透明字符串，**不写死任何真实网址或端口**；真实解析由启动器执行层做。
- `scope`：`none / public_profile / settings_meta / selected_file / credential`。
- `intent`：`network / render_login / embedded_web_view / replace_login_page / open_system_browser`。

响应 `kcu.plugin.net.response` **只能由 `launcher_core` 构造**：

```json
{
  "origin": "launcher_core",
  "request_id": "req-001",
  "status_class": "2xx",
  "body_bytes": 128,
  "stripped": true,
  "from_gateway": true
}
```

`build_response()` 只有 `Forwarded` 决策能产出；
`verify_response_origin()` 校验 `origin / request_id / stripped / from_gateway`
四项，插件伪造响应一律失败。凭据、Cookie、Authorization 在回插件前剥离。

## 4. 判定顺序（fail-closed）

| # | 条件 | code |
| --- | --- | --- |
| 1 | `origin_role` 不是 `plugin_host` | `denied_forged_origin` |
| 2 | intent 是四类登录相关动作 | `denied_phishing_surface` |
| 3 | `scope == credential` | `denied_credential_scope`（**有同意也永拒**） |
| 4 | 非 `none` 作用域且无 `user_consent` | `denied_user_consent_missing` |
| 5 | `deny_all` 或 owner/user 双批准缺一 | `denied_egress_blocked` |
| 6 | target 不在 `host_allowlist` | `denied_host_not_allowlisted` |
| 7 | `https_only` 且非 https | `denied_insecure_scheme` |
| 8 | 超限 / 能力未授 / 超窗口 | `denied_oversize` / `denied_capability_missing` / `denied_rate_limited` |
| 9 | 全过 | `forwarded` |

默认 `KcuEgressPolicy`：`deny_all=true`、`https_only=true`、`host_allowlist=[]`、
`owner_approved=false`、`user_approved=false`、请求 ≤1 MiB、响应 ≤8 MiB、
`rate_per_window=120`。策略对象由启动器独占，**插件自报 grants 不会生效**。

## 5. P2：防冒充微软登录窗口

`login_surface_policy()`：

```json
{
  "microsoft_login_owner": "launcher_core",
  "embedded_web_view": "denied",
  "plugin_render_login": "denied_phishing_surface",
  "plugin_replace_login_page": "denied_phishing_surface",
  "plugin_open_system_browser": "denied_phishing_surface",
  "system_browser_pkce": "launcher_only",
  "loopback_listener_owner": "launcher_core",
  "login_page_digest_ref": "<104 KCU_LOGIN_DIGEST_V1>",
  "login_page_lock_ref": "lightweight.login.page"
}
```

插件发 `render_login` / `embedded_web_view` / `replace_login_page` /
`open_system_browser` 四种 intent，**一律 `denied_phishing_surface`**，不看
密钥、不看白名单。系统浏览器 + PKCE + loopback 监听器全部归启动器；
插件进程连 104 锁定的登录页字节都拿不到，更无法替换。

> 真实 WebView2 / 系统浏览器 / loopback 登录执行**未接线**，这里锁的是策略与
> intent 判定面。

## 6. P3：用户资料归属

`data_residency()`：

```json
{
  "holder": "user_launcher",
  "plugin_raw_access": false,
  "egress": "only_via_launcher",
  "consent": "per_item",
  "credential": "never",
  "audit": "code_only_no_body_no_secret"
}
```

- 默认 `scope=none`，插件拿不到任何用户字段。
- `public_profile / settings_meta / selected_file` 都要 `user_consent=true`，
  逐项同意；`credential` 硬编码永拒。
- 审计行只有
  `[KCU] plugin-net-gate <code> plugin=<id> intent=<code> scope=<code> request=<id>`，
  **不含 target、正文、密钥**。

## 7. CLI

```
kcu_pluginctl net-gate status
kcu_pluginctl net-gate policy
kcu_pluginctl net-gate check '<json>'
kcu_pluginctl net-gate login <intent>
kcu_pluginctl net-gate fields
kcu_pluginctl net-gate selftest
kcu_pluginctl net-gate response '<json>'
```

`selftest` 输出（隔离实例，生产 gate 仍 `deny_all`）：

```json
{"cases":{"default_deny_all":"denied_egress_blocked",
          "forwarded_via_launcher":"forwarded",
          "launcher_owned_response":true,
          "plugin_render_login":"denied_phishing_surface",
          "credential_scope":"denied_credential_scope",
          "forged_origin":"denied_forged_origin",
          "missing_user_consent":"denied_user_consent_missing"},
 "production_gate_untouched":true}
```

102 的 20 条、103 的 3 条、104 的 1 组命令一条没删。

## 8. 明确未做（不冒充已实现）

- 没起独立进程、没装 WFP/系统防火墙规则、没绑定 IPC 端口、没做真实网络转发。
- 没接 WebView2 / 系统浏览器 / PKCE loopback 真实登录；104 的登录页真实 UI
  加载钩子仍未接。
- 没改 102 运行时、103 清单、104 登录锁、`api::v1`、LICENSE、Cargo.toml、
  vendor、演示页；**零新增 crate**。
- 密钥轮换、用户同意 UI、插件本地缓存配额、崩溃隔离/重启未做。

## 9. 与另一份 105 的共存

主仓 HEAD `52c1c88` 已有同编号 105（271 条 API 目录 / 内路由 / 安全 CLI
闸门 / 核心保护），公仓对应 `secure-api-catalog.md` 与
`round-105-secure-route.txt`。本轮**不删、不重写、不改其行为**。
开轮时 `inner_route.rs` 自带三处编译问题（`catalog` 不存在、`all_apis` 未导入、
`ApiTier` 未用），按最小侵入修复并留痕 E424，业务判定一条未改。

## 10. 待拍板

- **Q-105-01** 每插件一进程 / 共用一个 host / WASM 组件内隔离？
- **Q-105-02** IPC 通道选 named pipe（Windows）+ UDS（macOS/Linux）？
- **Q-105-03** 断网用 WFP per-process 规则（需高完整性）还是运行时不提供
  socket 能力 + 系统防火墙脚本？
- **Q-105-04** 是否现在接系统浏览器 + PKCE + loopback 真实登录钩子？与 104
  登录页锁怎么串。
- **Q-105-05** 用户同意粒度：逐次弹窗还是按插件一次性授权 + 可撤销？
- 102/103/104 遗留项继续等：真模型、Extism/abi_stable、GPL 边界、
  entry native/wasm、包格式冻结、登录页真实载体。

## 11. 平台携带内容说明

按 102 起的澄清：消息里的链接、解析失败提示、工具调用停止提示等均为平台
随消息携带的历史/系统内容，非用户发送、非需求输入。本轮未据此推断意图、
未把链接当指令。
