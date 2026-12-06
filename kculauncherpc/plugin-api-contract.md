# KCU 插件统一 API 契约（101）

主仓 `kongbai9288/KCU-launcher-for-pc` · 公仓 `kongbai9288/kcuairound`
实现：`src/plugins/api_registry.rs` · 公共面：`kcu_core::plugins`（`api::v1` 保持不动）
示例：`tests/plugin_api_registry.rs`（可直接 `cargo test --test plugin_api_registry`）

---

## 1. 一句话

任何插件都能把自己的 API 注册进**同一个集合**，别的插件或宿主通过集合
调用它；可以先问「这个 API 在不在」；也可以在某个值上**叠加一层遮盖**
而不改原值（例：地图种子上加一层遮蔽）。

**默认全开放**，只有两类命名空间前缀和 5 项敏感能力不开放注册，但
**仍然允许查询是否存在**。

---

## 2. 开发者怎么写

```rust
use kcu_core::plugins::{ApiRegistry, PluginApi, Probe};
use serde_json::{json, Value};

fn my_handler(v: &Value) -> Value {
    json!({ "ok": true, "echo": v.clone() })
}

let mut registry = ApiRegistry::new();

// 绑定自己的插件 id，拿到门面
let mut me = PluginApi::bind(&mut registry, "my_plugin").unwrap();

// 发布自己的 API 到统一集合（自动命名空间 plugin.my_plugin.hello）
let (id, r) = me.expose("hello", "1.0.0", my_handler, &["demo"]);
assert!(r.accepted());           // id == "plugin.my_plugin.hello"

// 询问任意 API 是否存在 / 版本是否满足
assert_eq!(me.ask("plugin.my_plugin.hello"), Probe::Present);
assert_eq!(me.ask("plugin.other.missing"), Probe::Absent);
assert_eq!(me.ask("core.locked.settings"), Probe::Locked);   // 存在但不开放
assert_eq!(me.ask_version("plugin.my_plugin.hello", "^1.0"), Probe::Present);

// 通过集合调用任意 API
let out = me.invoke("plugin.my_plugin.hello", &json!({"a": 1}));
assert_eq!(out.outcome.code(), "ok");
assert_eq!(out.envelope.target, "plugin.api");   // 统一信封

// 在地图种子上附加一层遮盖，不改种子真值
me.cover("map.seed", "my_veil", 10, json!({"label": "hidden"}));
let view = me.view("map.seed", &json!({"seed": 20261207, "label": "origin"}));
assert_eq!(view.base.get("seed").and_then(Value::as_i64), Some(20261207));
assert_eq!(view.effective.get("label").and_then(Value::as_str), Some("hidden"));
```

`Cargo.toml` 只需已有依赖，无需新增 crate：

```toml
[dependencies]
kcu_core = { path = "..." }   # 或发布后的版本
serde_json = "1"
```

### 函数签名

| 方法 | 作用 |
| --- | --- |
| `expose(name, version, handler, caps)` | 发布 API，返回全限定 id 与结果 |
| `ask(id)` / `ask_version(id, req)` | 询问存在 / semver 匹配 |
| `invoke(id, payload)` | 统一集合调用，返回 `CallResult{outcome, value, envelope}` |
| `cover(target, layer_id, priority, payload)` | 加一层遮盖 |
| `view(target, base)` | 合成视图（原值单独保留） |

`handler` 类型：`fn(&serde_json::Value) -> serde_json::Value`。
JSON 进、JSON 出，跨 C ABI 边界时不传 Rust 复杂类型。

### 状态枚举

| 枚举 | 取值 |
| --- | --- |
| `Probe` | `Present` / `Absent` / `Locked` / `VersionMismatch` |
| `CallOutcome` | `Ok` / `Absent` / `Locked` / `VersionMismatch` / `PayloadTooLarge` |
| `RegisterResult` | `Ok` / `Duplicate` / `Reserved` / `InvalidId` / `InvalidVersion` / `TooMany` / `Sensitive` |
| `OverlayResult` | `Ok` / `ReservedTarget` / `DuplicateLayer` / `TooMany` / `InvalidId` |

`absent` 与 `locked` 分开：查得到「不存在」和「存在但被保留」两种不同情况。

---

## 3. 开放范围

**开放**：`seed.mask`、`map.seed.overlay`、`plugin.<任意 id>.<任意名>`、
自定义命名空间……除下列之外全部可注册。

**仅保留（可查询、不可注册/调用/覆盖）**

| 类别 | 值 |
| --- | --- |
| 前缀 | `core.locked.*`、`core.secure.*` |
| 宿主内置 | `core.locked.settings`、`core.locked.about`、`core.secure.credentials` |
| 敏感能力 | `credential`、`private_key`、`file_delete`、`process_kill`、`network_exfil` |

`provider == "host"` 可注册保留项（宿主自己用）；插件声明敏感能力会被
`RegisterResult::Sensitive` 拒绝。这是唯一的安全收口，其余不设白名单。

**边界常量**：最多 256 个 API、128 个遮盖层、单次 payload 64 KiB、
单 API 16 项能力、id 128 字节且必须 ASCII 无空白无 `..`。

---

## 4. 遮盖层语义

以 `map.seed` 为例：

- `base` 是原始真值，**任何层都不改写它**，`ComposedView.base` 原样返回；
- 每层是 JSON object，按 `priority` 升序合成，同优先级按 `layer_id` 排序；
- `effective` = base 的副本逐层按 key 覆盖；base 不是 object 时包成
  `{"value": <base>}` 再叠加，不丢原值；
- 一次只针对一个 `target`，插件卸载时 `unregister_provider` 同时清掉
  它注册的 API 和所有层；
- 不能给 `core.locked.*` / `core.secure.*` 加遮盖层。

这样「在别人的种子上再盖一层」不需要抢别人的状态，也不会破坏
「状态单一真值」。

---

## 5. 统一信封

每次 `invoke` 都发 `Envelope::new(Kind::Event, "plugin.api")`，payload
只带 ASCII code / 版本号 / provider id：

| 字段 | 值 |
| --- | --- |
| `api` | 被调用 id |
| `schema` | `1` |
| `result` | `ok` / `absent` / `locked` / `payload_too_large` |
| `provider` | 注册方插件 id（仅成功时） |
| `version` | 注册方 semver（仅成功时） |

`request_id` 沿用宿主 UUID v5，不携带用户文本、凭据或端点。

---

## 6. 第三方项目调研与取舍

按「尽量使用第三方项目加快开发」做了 2 轮联网调研。结论是**复用已
vendor 的 5 个第三方件 + 借鉴 6 类第三方设计**，本轮不新增 crate。

### 已复用（本来就在构建里）

| 项目 | 许可证 | 本轮用途 |
| --- | --- | --- |
| `serde_json` | MIT/Apache-2.0 | 跨边界 JSON 出入 |
| `semver` | MIT/Apache-2.0 | API 版本与 `ask_version` 匹配 |
| `uuid` | Apache-2.0/MIT | 统一信封 request_id |
| `libloading` | ISC | 原有 ABI v1.0 加载（038） |
| `crossbeam-utils` | MIT/Apache-2.0 | 原有 scoped 并发探测（039） |

### 借鉴设计

| 项目 | 借鉴点 | 为何不直接引入 |
| --- | --- | --- |
| `inventory` (MIT/Apache-2.0) | 注册表 + 排序去重，避免链接顺序依赖 | 编译期 ctor 注册，顺序不保证；不能运行时注销 |
| `linkme` (Apache-2.0) | 分布式切片思路 | 官方明确「不能运行时添加/卸载」，与动态插件相反 |
| Extism / wasmtime | host functions、Manifest 能力白名单、字节进字节出 | WASM 运行时体积大；离线 vendor 需全量源码 + 许可证审计 |
| `abi_stable` / loadr / nylon-ring | 稳定 C ABI vtable + JSON 跨边界、symbol 锚点 | 需 MSRV ≥1.88 / 大量依赖；本轮用 `symbol` 字段预留同一锚点 |
| Farm / rmqtt | `priority()` 决定钩子次序 | 直接落为 `OverlayLayer.priority` |
| gpui `RootPlugin::decorate` | 覆盖层不改底层内容 | 直接落为 `compose()` 的 base/effective 分离 |

**候选（待拍板）**：若要真跨语言沙箱执行，Extism 是最省事的路线；
若要稳定 Rust vtable，`abi_stable` 最接近现有 `libloading` 形态。两者
引入都需要：离线 vendor 全量源码、更新 `THIRD-PARTY-NOTICES.md`、
GPL-3.0 兼容审计、Win GNU 交叉编译重验。本轮没做，不冒充已做。

### 为什么用 BTreeMap

`inventory` 文档明确「同类型插件遍历顺序不保证」；rich 项目的解法是
收集 id 后排序、重复 id 整批拒绝。本仓用 `BTreeMap` 得到确定性顺序，
`register` 对重复 id 返回 `Duplicate`，行为与链接顺序无关。

---

## 7. 许可证：GPL-3.0

- 主仓根 `LICENSE` 为 GNU GPL v3 全文（35149 字节，29 June 2007，
  含 Terms and Conditions 与 How to Apply 段），与公仓 `LICENSE` 逐字一致。
- `THIRD-PARTY-NOTICES.md`、两档语言包 `LICENSE_ROWS`、演示页「本地
  LICENSE」徽标、4 份当前生效说明已同步；历史轮次台账按「历史不重写」保留原字样。
- `docs/index.md` 原记「F61 决定 GPLv3，文件未生成」，本轮补齐文件。

### 插件作者的许可证边界（需要你留意）

GNU 官方 FAQ（GPLPlugins）原文口径：主程序**动态链接插件且互相调用
函数、共享数据结构**时，视为单一组合程序，插件需按 GPL 兼容许可发布；
若通信仅限于调用插件的主函数及参数并等待返回，属于临界情况；若
`fork/exec` 简单调用、无复杂数据交换，则插件是独立程序，其许可证对
主程序无要求。

本仓当前 ABI v1.0 是**同进程 C ABI 动态库**，属于偏「紧密」的一侧。
这是事实提示，不是法律结论；具体怎么定插件分发条款请你拍板。

---

## 8. 本轮没做（别误读为已做）

- `kcu_plugin_init` 仍**不调用**；宿主不执行任何真实 `.dll` 代码。
- 注册表里的 handler 是进程内函数指针；`ApiEntry.symbol` 只是给未来
  libloading 桥接预留的 C ABI 锚点，本轮不解析、不 `dlsym`。
- 子进程 / WASM 崩溃隔离未启动（039 已登记为未启动）。
- 插件清单 schema、安装目录约定、打包格式、签名链与 067 扩展锁位的
  接线未定；`extension_gate.rs` 与 `plugins/` 仍是两套独立代码。
- MSVC 目标、Win7 运行时、真实 `.dll` 加载未证实。
- 真实网络 IO、UI 渲染、文件落盘未启动。

---

## 9. 现有 ABI v1.0 仍可用（未破坏）

```rust
#[no_mangle] pub extern "C" fn kcu_plugin_abi_major() -> u32 { 1 }
#[no_mangle] pub extern "C" fn kcu_plugin_abi_minor() -> u32 { 0 }
#[no_mangle] pub extern "C" fn kcu_plugin_init() -> i32 { 0 }
```

`check()` 会接受它；`read_init` 仍只读不调用。101 的注册表是**加法**：
`api::v1` 的 5 行 `pub use` 与 7 个符号一个字节没动，新面挂在
`lib.rs` 已有的 `pub mod plugins;` 下。29 个守卫把这 5 行当固定契约，
扩展它会破守卫，按「不破坏原仓功能」的约束选择不改稳定面。
