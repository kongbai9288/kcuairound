# KCU 插件运行时契约（102）

主仓 `kongbai9288/KCU-launcher-for-pc` · 公仓 `kongbai9288/kcuairound`
实现：`src/plugins/{util,bus,own_registry,window_overlay,i18n,host_bridge,models,runtime,cli}.rs`
可执行 CLI：`src/bin/kcu_pluginctl.rs` · 集成示例：`tests/plugin_runtime.rs`
101 的统一 API 注册表（`api_registry.rs`）**原样保留**，`api::v1` 一个字节没动。

---

## 1. 一句话

两个插件现在可以：互相定向发消息、互相调用 API、各自持有私有注册表、
在窗口上叠遮盖层、自带语言包、调用启动器已内置的第三方库（UUID 生成
等）、从命令行操作整套系统；翻译模型与排序模型是**特殊的统一集合槽位**，
插件可注册自己的实现覆盖宿主兜底。

```rust
use kcu_core::plugins::{PluginRuntime, SendOutcome, OwnResult};
use serde_json::{json, Value};

fn double(v: &Value) -> Value {
    json!({"n": v.get("n").and_then(Value::as_i64).unwrap_or(0) * 2})
}

let mut rt = PluginRuntime::new();          // 5 个宿主能力 + 2 个模型槽位已就位

// 插件 alpha：发布 API、私有状态、窗口遮盖、语言包、模型
{
    let mut a = rt.bind("alpha").unwrap();
    let (id, r) = a.expose("double", "1.0.0", double, &["math"]);
    assert!(r.accepted());                 // id = plugin.alpha.double
    a.own_set("seed", json!({"v": 7}));
    a.publish_key("seed");               // 发布成共享只读视图
    a.cover_window("host.main", "veil", 10, [0,0,800,600], 70, true, json!({}));
    let mut pack = std::collections::BTreeMap::new();
    pack.insert("plugin.alpha.title".to_string(), "标题".to_string());
    a.i18n_register("zh-CN", &pack);
    a.deny("spam");                      // 自己的黑名单
    a.set_alias("ui", "plugin.ui.main");
    a.send("@ui", &json!({"go": true})); // 定向到另一个插件
}

// 插件 beta：询问、调用、读共享、收消息、回信
{
    let mut b = rt.bind("beta").unwrap();
    assert_eq!(b.ask("plugin.alpha.double").code(), "present");
    assert_eq!(b.invoke("plugin.alpha.double", &json!({"n": 21})).value, json!({"n": 42}));
    assert_eq!(b.read_shared("alpha", "seed"), Some(json!({"v": 7})));
    assert_eq!(b.window_view("host.main").top, Some("veil".to_string()));
    assert_eq!(b.t("zh-CN", "plugin.alpha.title").text, "标题");
    assert_eq!(b.send("alpha", &json!({"hi": 1})), SendOutcome::Delivered);
}
```

命令行等价操作：

```bash
kcu_pluginctl help
kcu_pluginctl list-apis
kcu_pluginctl probe host.uuid.v5
kcu_pluginctl call-host host.uuid.v5 '{"name":"seed"}'
kcu_pluginctl grant alpha host.semver.matches
kcu_pluginctl send alpha beta '{"n":1}'
kcu_pluginctl poll beta
kcu_pluginctl model invoke model.translate '{"text":"hello"}'
kcu_pluginctl dump
```

---

## 2. 本轮需求逐条对照

| 你的要求 | 落点 |
| --- | --- |
| 跨插件信息传输 | `MessageBus` 定向 `send` / 广播 `broadcast` / 收件箱 `poll` / `drain` |
| 插件定向到另一个插件 | `send(to)`、`@alias` 显式别名、`set_alias`、`reply` 定向回信 |
| 插件拥有自己的注册表 | `OwnRegistry`：私有 set/get/keys/remove + `publish` 共享只读 |
| 插件写黑名单 | `deny/allow`（插件级双向）+ `global_deny`（宿主级） |
| 窗口遮盖 | `WindowOverlayRegistry`：z-order、透明度、点击穿透、保留窗口 |
| 多语言化 | `PluginI18n`：插件自带语言包、宿主包注入、5 级 fallback 链 |
| 调用已有第三方库（UUID） | `HostBridge` 5 个能力 + 逐插件授权 |
| 使用 CLI | 20 条命令 + `src/bin/kcu_pluginctl.rs` 可执行入口 |
| 翻译与排序 model | `model.translate` / `model.rank` 槽位 + `pending_model` 兜底 |
| 「还有一些功能你去想象」 | 订阅、配额、幂等发送、审计、依赖就绪、快照，见第 10 节 |

---

## 3. 跨插件消息与定向

- **信封统一**：每条消息带 `Envelope(Kind::Event, "plugin.bus")`，payload 只放
  `from / to / topic / result`，`request_id` 沿用宿主的 UUID v5。
- **定向**：`send(from, to, json)` 只进 `to` 的收件箱；`send_dedup(from,to,json,key)`
  提供幂等键，重放返回 `Duplicate`。
- **别名定向**：`set_alias(owner, "ui", "plugin.ui.main")` 后 `send("@ui", ...)`
  精确解析；未登记的 `@name` 返回 `UnknownAlias`。不带 `@` 的名字一律当普通
  插件 id（也可命中同名别名），不会因设置了别名表就发不出去。
- **广播与订阅**：`subscribe(plugin, topic)` → `broadcast(from, topic, json)`
  扇出给所有订阅者，跳过发布者自己。
- **回信**：`reply(json)` 自动取最近一条来信的 `from` 定向回复。
- **黑名单**：`deny(owner, who)` 双向生效（对方发不进来、自己也发不出去）；
  `global_deny(who)` 由宿主写，对所有插件生效。被拦的 `send` 返回 `Blocked`，
  统一 `invoke` 返回 `code="blocked"`。
- **有界**：单收件箱 64 条、单 payload 64 KiB、黑名单 128 项、别名 64 项、
  订阅 128 项、审计 512 行；超限返回明确 code，不静默丢弃。
- **审计只记 code**：`audit_line(op, from, to, result)`，payload 文本、
  凭据、端点一律不写日志（延续 045 日志投毒口径）。

---

## 4. 插件私有注册表

- 每个插件一个 `BTreeMap<key, Value>`，只有属主可写，最多 128 键。
- `publish(key)` 把某个键复制进共享只读视图；其他插件用
  `read_shared(owner, key)` 读，但拿不到可变句柄。
- 私有值更新时，已发布的键**自动同步**到共享视图；`unpublish` 收回。
- `core.*` / `host.*` / `model.*` 命名空间不可占用。
- 插件卸载时私有与已发布条目一起清掉。

---

## 5. 窗口遮盖（与 101 的数据遮盖区分）

| | 101 `cover_seed` | 102 `cover_window` |
| --- | --- | --- |
| 对象 | 数据值（如 `map.seed`） | 窗口视觉层 |
| 字段 | priority + JSON 合并 | z / rect[x,y,w,h] / opacity / click_through |
| 合成 | 原值不动 + effective 合并 | 原窗口不动 + 有序层栈 + top id |
| 禁止 | `core.locked.*` / `core.secure.*` | 同左（`host.main` 允许遮盖） |

`compose(window)` 按 z 升序返回层栈，同 z 按 layer_id 排；总层数 128、
单插件 16 层；坐标 0..100000、宽高 >0、透明度 0..100；重复
`(provider, layer_id, window)` 返回 `Duplicate`。`unload(provider)` 只删自己的层。

借鉴 gpui `RootPlugin::decorate` 与 GPUI Kit 的 overlay 职责划分：**遮盖层由
宿主统一排序，插件只声明放什么、放哪里**，不改底层窗口内容。

---

## 6. 多语言化

- 插件用 `i18n_register(locale, entries)` 注入自己的语言包，键必须
  `plugin.<自己id>.` 前缀，不能抢别人的命名空间。
- `load_host_entries(locale, entries)` 由宿主注入语言包条目（例如从
  `demos/lang/*.js` 转换后传入），插件只读。
- `translate(locale, key)` 5 级 fallback：

  `本语言插件包 → en-US 插件包 → 本语言宿主包 → en-US 宿主包 → 原 key`

- 最后一级返回的 key 是 ASCII，**不会出现空白按钮**；`source` 字段标明
  命中哪一级（`pack / pack_fallback / host / host_fallback / key`）。
- `unload(owner)` 只删该插件的语言包。

---

## 7. 调用启动器已有的第三方库

宿主把 5 个能力一次性注册进 101 的统一集合（`provider="host"`），
插件通过 `call_host(api, json)` 或 `invoke("host.xxx", json)` 调用：

| API | 复用的库 | 输入 → 输出 |
| --- | --- | --- |
| `host.uuid.v5` | `uuid`（与启动器 envelope 同一个 `derive_id`） | `{"name":"seed"}` → `{"uuid":"...","version":"v5"}` |
| `host.semver.matches` | `semver` | `{"version":"1.4.2","req":"^1.0"}` → `{"matches":true}` |
| `host.json.canonical` | `serde_json` | 任意 JSON → 规范化字符串 |
| `host.hash.identity` | `ed25519-compact` + `hex` | `{"id":"alpha"}` → 32 位身份哈希 |
| `host.time.unix` | `std` | `{}` → 当前 Unix 秒 |

- **授权**：`runtime.grant(plugin, api)` 或 `grant(plugin, "host.*")` 通配；
  未授权返回 `permission_denied`。`host` 与 `cli` 身份默认放行。
- **插件不能自己注册 `host.*`**：`PluginCtx::expose` 自动加
  `plugin.<id>.` 前缀；统一 `invoke` 遇到 `host.*` 一律走授权桥，
  所以即使绕过注册表手写一个 `host.fake.evil` 也只会得到
  `unknown_host_api`，不会被执行。
- **零新增 crate**：全部复用 101 之前就在 vendor 构建中的依赖。

---

## 8. 翻译与排序模型（特殊槽位）

`model.translate` 与 `model.rank` 是集合里的保留槽位，`probe` 能查到
（`Present`），但**不走普通插件 API 注册**，走 `register_model`：

```rust
a.register_model("model.translate", "1.0.0", 50, my_translate_fn);
let out = b.model("model.translate", &json!({"text":"hello"}));
```

- 多个插件可注册同一槽位，**priority 高者胜**，同优先级按 provider 字典序；
  落败实现仍保留在 `providers(slot)` 列表里（借鉴 Plugin Kit 的 ServiceId 槽位）。
- 未注册任何实现时 `state(slot)=Pending`，调用返回宿主兜底：
  - **翻译**：保留原文本，输出 `phase` 来自 100 轮的 `TranslatePhase` 状态机
    （`english_first / skeleton_pending / han_rebound / direct_show`），
    `translation: null`，`state: "pending_model"`。**绝不编造译文**。
  - **排序**：按 `score` 降序、`id` 升序确定性排序；带 `suspect` 标记且
    可分散范围够时调用 100 轮的 `disperse_suspects`；输出
    `state: "pending_model"` 与 `rule: "deterministic_fallback"`。
    **绝不编造模型打分**。
- 插件注册后 `state=Ready`，调用返回 `ready_model` 并带 `provider`。
- 你之前说的「内置一个已经训练好的模型」还没收到，所以两个槽位默认
  都是 `pending_model`；收到后注册一次即可切换，不用改调用方。

---

## 9. CLI

`kcu_pluginctl` 是 `PluginRuntime` 的纯函数式前门，输出统一 JSON，
未知命令 / 坏 JSON 退出码 2。

| 命令 | 作用 |
| --- | --- |
| `help` / `list-apis` | 命令表 / 集合里的全部 API |
| `probe <id>` | 问 API 在不在 |
| `call <id> <json>` / `call-host <api> <json>` | 统一调用 / 宿主能力调用 |
| `grant <plugin> <api>` | 授权 |
| `send <from> <to> <json>` / `broadcast <from> <topic> <json>` | 定向 / 广播 |
| `subscribe <plugin> <topic>` / `poll <plugin>` | 订阅 / 收取件箱 |
| `blacklist <add\|remove\|list\|global> <owner> [who]` | 黑名单 |
| `alias <owner> <alias> <target>` | 定向别名 |
| `own <set\|get\|keys\|publish\|read> <owner> [key] [json]` | 私有注册表 |
| `window <add\|view\|count> ...` | 窗口遮盖层 |
| `i18n <set\|get\|packs> ...` | 多语言 |
| `model <slots\|state\|invoke\|providers> ...` | 模型槽位 |
| `depends <plugin> <api>` / `ready <plugin>` | 依赖声明 / 就绪检查 |
| `unload <plugin>` / `dump` | 卸载 / 全量快照 |

`dump` 只导出计数、id、状态与审计 code，不导出私有值或日志正文。

---

## 10. 本轮自行加入的功能（你授权「去想象」）

| 功能 | 说明 |
| --- | --- |
| 事件订阅 | `subscribe` / `broadcast`，配合定向消息形成完整通信面 |
| 配额 | `set_quota(from, n)`，消息与统一调用共用，超限 `quota_exhausted` |
| 幂等发送 | `send_dedup` 用 `(from,to,key)` 去重，防插件重发灌满收件箱 |
| 代码化审计 | 所有 send / deny / allow / unload 留 code-only 轨迹，有界 512 行 |
| 依赖就绪 | `depends_on(api)` + `ready()`，依赖的 API 全部 Present 才就绪 |
| 全量快照 | `dump()` 给 CLI 与调试用，不含私有数据 |
| 生命周期收口 | `unload(plugin)` 一次清掉 API、消息、别名、黑名单、私有表、窗口层、语言包、模型实现、授权与依赖 |

---

## 11. 调研依据（2 轮联网，第三方项目）

| 项目 | 借鉴点 |
| --- | --- |
| Extism host functions / uni-plugin-extism `HostFnRegistry` | 能力由宿主注册、按调用方逐项检查 grant，不做 ad-hoc 判断 |
| wasmnest bus 文档 | 私有 topic 命名空间 `::` 与「按属主定向投递、他人无法伪投递」 |
| Plugin Kit `ServiceRegistry` | 一个槽位多个实现竞争、最高优先级胜出、落败者仍可列 |
| OpenTUI 插件插槽 | append / replace / single-winner 三种槽位模式与 fallback 语义 |
| Farm / rmqtt | `priority()` 决定钩子次序（窗口 z 与模型 priority 直接采用） |
| gpui `RootPlugin::decorate` / GPUI Kit Overlays | 覆盖层由根视图统一排序，插件不改底层内容；透明/穿透/置顶是窗口策略 |
| hypaware LLP 0009 CLI Registry | 核心拥有 dispatch 与 help，插件只注册命令，不互相注入选项 |
| ek-core actor-over-bus | 插件之间不直调、一切通信走总线，宿主只做登记簿 |

**没引入 Extism / wasmtime / abi_stable 的原因**：离线 vendor 需要全量源码、
THIRD-PARTY-NOTICES 增补、GPL-3.0 兼容审计、Win GNU 重验；本轮按「尽量
复用已有第三方」先把 5 个已 vendor 的库通过能力桥开放，沙箱执行仍列为候选。

---

## 12. 边界与未启动

- `kcu_plugin_init` **仍不调用**，宿主不执行任何真实 `.dll` 代码；
  这里的 handler 都是进程内函数指针。
- 子进程 / WASM 崩溃隔离、真实 dlsym 桥接、插件清单 schema、
  067 扩展锁位与 `plugins/` 的接线，仍未启动。
- MSVC 目标、Win7 运行时、真实 `.dll` 加载未证实。
- GPL-3.0 插件分发边界见 101 记录里的 GNU FAQ 引用；同进程 C ABI 偏
  「组合程序」一侧，若要允许非 GPL 插件需改隔离路线，请你拍板。
- 演示页 `demos/ui-full-kcu-paper.html` 与 `api::v1` 本轮**一个字节没动**，
  43 个旧守卫 + 1 个新守卫全部通过。

---

## 13. 平台随消息携带的链接（非用户发送，仅登记元信息）

用户已澄清：下面两个链接、以及消息里出现的「工具调用停止」等提示，
都是平台在发送内容时顺手携带的历史/系统内容，**不是用户本轮发送的，
也不是需求输入**。本轮没有据此推断用户意图，没有把任何链接当成指令，
只把可查到的仓库元信息登记在这里备查，未改动、未导入。

- `https://github.com/KCU-Studios` 组织：公开仓库只有 1 个 `.github`
  （组织配置仓，无插件代码），描述为「KCU系列产品正式发部点」。
- `kongbai9288/kongbai` 里那个中文名 zip
  `文件（html导出-没有添加进度条-没有细化配置）.zip`：1135530 字节，
  9 个安装器 HTML 页（引导安装页、安装/卸载成功失败等待页、安装时展示
  AI 高度赋能 / 插件高自定义 / 文件飞鸟传书动画）。与 1.txt 第 2 行
  「安装时可选不安装」、第 9 行「任务栏进度条」相关，但本轮需求是插件
  运行时，**未改动、未导入**，只登记元信息。
