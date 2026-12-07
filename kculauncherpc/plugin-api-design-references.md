# KCU 插件 API 设计参考与 103 草案

> 方法论：API 拿不准时，先看成熟项目的仓库和官方文档，再定签名。
> 本文先列「别人怎么做」，再给「我们怎么定」；**草案层是纯数据，不改 102 运行时**。
> 主仓实现：`src/plugins/manifest.rs` · 决策：`docs/decisions/103-api-reference-research.md`

---

## 0. 一句话

102 把跨插件通信、私有注册表、窗口遮盖、多语言、宿主能力桥、CLI、
翻译/排序模型槽位都做出来了，但「插件包长什么样、真实 dll 怎么握手、
模型输入输出按什么契约」这些 API 当时是凭经验定的。103 不拍脑袋：
翻了 10 类现成项目，把可借鉴的字段与规则抄成一张可编译的草案数据层，
用 CLI 就能验证，102 一行行为都没改。

---

## 1. 调研矩阵：别人怎么做 → 我们怎么定

| 参考 | 原文做法 | 103 草案落点 |
| --- | --- | --- |
| Extism 官方 Manifest | `wasm[]`(path/data/url)、`memory.max_pages/max_http_response_bytes/max_var_bytes`、`allowed_hosts`、`allowed_paths`（宿主路径→插件路径）、`config`、`timeout_ms`；白名单为空即全禁 | `limits` 用白名单键 + 有界值；`config` 自由 map 但键受 id 校验 |
| VS Code 官方扩展清单 | `contributes`、`activationEvents`(`onLanguage:...`/`onCommand:...`)、`engines.vscode` 最低 API 版本、`extensionDependencies`、`capabilities` | `contributes[]`、`activationEvents[]`、`dependsOn[]`、`apiVersion` 字符串 |
| Hypaware LLP 0005 / Authoring | 声明式 contributes 与命令式 `register*` **并存**；manifest 是 fast path、activate 是 fallback；命令 name/summary 必须与注册一致；包格式冻结后难改 | 保留 102 的 `PluginCtx::expose`，manifest 只作可选声明层，不替换 |
| Arcade plugin model | `plugin.json` = `toolManifest` + `schemaVersion` + 作者/来源/license + `componentSha256`；`apiVersion` 是**字符串**必须等于 `"1"`；WIT 包 `arcade:tool@1.0.0`；**声明权限 ≠ 授权**，安装单独批准、每次调用复查、禁止静默提权 | `schemaVersion`/`apiVersion`/`componentSha256`；`capabilities` ⊆ 白名单、`grants` ⊆ `capabilities` |
| wasmnest validation / api_registry | id 反向域名（`com.wasmnest.xxx`）、拒绝大写/下划线/空段；**目录名必须 = manifest id**；「注册即声明，未声明不可调」；`owner_of` 单锁内判定；抢占 fail-closed | `valid_reverse_domain_id` + `dirBinding == id`；沿用 102 的 probe/expose 语义 |
| abi_stable prefix_types | `#[sabi(last_prefix_field)]` 标记首版末字段，后续只能**追加到末尾**；缺失字段 getter 返回 `Option`；对齐 ≥ usize 且新版本不得改 | `struct_size` 判断 v1/v2 世代，`< V1` 直接拒绝 |
| 真实 Win32 DLL 插件 / x64dbg / Ark / cbSize | `GetDescriptor(uint32_t host_abi)`，不支持的版本返回空；描述符含 struct size + ABI + 唯一 id + init/shutdown；**逆序关闭**；不跨 DLL 传 STL/异常/需另一模块释放的内存；`cbSize >= FIELD_OFFSET(...) + sizeof(...)` 判世代 | `AbiDescriptor` + `negotiate(host_abi, d)`；目前只协商，**不加载** |
| ek-core / wasmnest bus | `deps()` 只是排序提示；服务目录自报、现场取最新；私有 topic 用 `::` 按属主定向投递，插件 id 字符集不含 `:` 故零歧义 | 102 的 `depends_on`/`ready`/定向 bus 保持不变 |
| DeepL / LibreTranslate | `text[]`(或 `q[]`) + `source_lang`/`source`(可 `auto`) + `target_lang`/`target` + `format(text|html)` + `alternatives` + `context`；响应 `translations[]`/`translatedText` **按请求顺序** + `detectedLanguage` | `TranslateRequest` 字段与顺序保持；pending 时 `text: null` |
| Cohere Rerank v2 | `model/query/documents[]/top_n/max_tokens_per_doc`；`results` **按重排顺序**，`index` 指向提交时的 documents 下标而非新名次；`relevance_score` | `RankRequest` + `pending_rank` 的 `index_semantics=submitted_document_index`；pending 分数为 null |
| VS Code LanguageModelChat / LLP 0009 | `justification`/`modelOptions`/流式 `stream`；核心拥有 dispatch 与 help，插件只注册命令，禁止互相注入选项 | 102 CLI 与模型槽位继续核心分发，草案层不注入 |

> 抓取边界：Extism 仓库 `runtime/src/manifest.rs` 的 raw 链接、Cohere 官方
> `v2/reference/rerank` 两次被安全策略挡下；前者改用官方 Manifest 概念页 +
> JS/.NET SDK 字段表，后者改用 v2 文档检索摘要 + Vercel AI Gateway 的
> `rerank()` 示例交叉核对。**没有把「搜到摘要」写成「读过源码」**。

---

## 2. 草案 A：插件包清单 `plugin.json`

参考 Arcade 的 `plugin.json` + Extism Manifest + VS Code 清单 + wasmnest id 校验。

```json
{
  "schemaVersion": "1",
  "apiVersion": "1",
  "id": "com.kcu.alpha",
  "version": "1.0.0",
  "name": "Alpha",
  "dirBinding": "com.kcu.alpha",
  "componentSha256": "<64 lowercase hex>",
  "entry": "native",
  "activationEvents": ["onStartup", "onCommand:plugin.alpha.run", "onModel:model.translate"],
  "contributes": [
    {"kind": "commands", "name": "plugin.alpha.run", "summary": "Run"},
    {"kind": "models",   "name": "model.translate",  "summary": "Translate"}
  ],
  "capabilities": ["host.uuid.v5", "model.translate"],
  "grants": ["host.uuid.v5"],
  "dependsOn": ["com.kcu.beta"],
  "limits": {"timeout_ms": 5000, "max_payload_bytes": 65536},
  "config": {"mode": "fast"}
}
```

关键校验（全部有明确错误码，不静默）：

- `schemaVersion` / `apiVersion` 必须是字符串 `"1"`（Arcade 用字符串而非数字，避免 JSON 数字/字符串歧义）。
- `id` 反向域名、全小写、段非空、无下划线；`dirBinding` 必须等于 `id`（防复制目录冒名）。
- `version` 用 `semver::Version::parse` 校验；`componentSha256` 必须 64 位小写 hex。
- `entry` 只允许 `native` / `wasm`（**二选一未定，见第 6 节**）。
- `capabilities` 必须在宿主白名单内；`grants ⊆ capabilities`；未声明的 grant 返回 `grant_escalation`。
  **声明 ≠ 授权**：安装批准与每次调用复查是两件事，102 的 `HostBridge::grant` / `call` 已按这个口径做。
- `activationEvents` 只允许 `onStartup` / `onCommand:` / `onApi:` / `onView:` / `onModel:`；`onModel:` 只接受两个保留槽位。
- `contributes[].kind` 白名单：`commands / apis / overlays / locales / models / panels / settings`。
- `limits` 键白名单且有上界（对齐 Extism / Arcade 的默认限额）：
  `timeout_ms≤30000`、`deadline_ms≤2000`、`max_pages≤1024`、`max_payload_bytes≤1MiB`、
  `max_var_bytes≤64KiB`、`fuel≤25,000,000`、`max_input_items≤1024`、`max_output_bytes≤8MiB`。

Rust 签名：

```rust
pub fn parse_manifest(raw: &str) -> Result<PluginManifest, ManifestReject>;
// ManifestReject { code: ManifestError, field: String }
// code: bad_schema_version / bad_api_version / bad_id / bad_dir_binding /
//       bad_hash / bad_entry / bad_activation / bad_contribution /
//       grant_escalation / unknown_capability / bad_limit / bad_dependency ...
```

---

## 3. 草案 B：原生 ABI 握手（Win32 DLL 路线）

参考 `GetDescriptor(host_abi)`、cbSize、abi_stable prefix types、x64dbg `pluginit`、Ark `ArkPluginInfoV1`。

```rust
pub struct AbiDescriptor {
    pub struct_size: u32,        // 类似 cbSize，只增不改
    pub abi_version: u32,        // 与宿主协商，不匹配直接拒绝加载
    pub plugin_id: String,
    pub plugin_version: String,
    pub init_symbol: String,     // 草案值 "kcu_plugin_init"，宿主仍未调用
    pub shutdown_symbol: String, // 草案值 "kcu_plugin_shutdown"
}
pub fn negotiate(host_abi: u32, d: &AbiDescriptor) -> Negotiation;
// AcceptedV1 | AcceptedV2 | StructTooSmall | VersionMismatch |
// BadDescriptor | MissingSymbol
```

规则：

- `abi_version != host_abi` → `version_mismatch`，宿主不加载（Ark / RScript 的做法）。
- `struct_size < ABI_STRUCT_SIZE_V1` → `struct_too_small`，不能按新布局读旧结构体。
- `struct_size >= ABI_STRUCT_SIZE_V2` → `accepted_v2`，**新字段只能追加在末尾**，缺失字段按 Option 处理（abi_stable）。
- 生命周期约定：成功初始化的插件**逆序关闭**；`shutdown` 里必须注销自己注册的命令/回调，否则宿主会持有悬空函数指针（x64dbg）。
- 边界只走 C ABI：不跨 dll 传 STL 对象、C++ 异常、或需要另一模块释放的内存；所有回调自己捕获异常。

> `ABI_STRUCT_SIZE_V1 = 48` / `V2 = 64` 是**占位数字**，不是真实 `#[repr(C)]` 布局。
> 定 ABI 前要按实际字段算并固定 packing。目前 `negotiate` 只做纯数据判定，
> **没有 `libloading::Library::new`、没有 `dlsym`、没有 `init` 调用**。

---

## 4. 草案 C/D：贡献点、能力声明与 102 的兼容

Hypaware 0005 的教训：包格式一旦冻结就难改，所以声明式 contributes 必须
以**可选、增量**的方式加在命令式注册之上，manifest 作 fast path、activate 作
fallback。103 据此不改 102：

| 草案 | 真接线时委托给 | 现在 |
| --- | --- | --- |
| `contributes[]` | `ApiRegistry::register` / CLI dispatch | 只校验，不注册 |
| `capabilities` / `grants` | `HostBridge::grant` + 每次 `call` 复查 | 只做静态子集校验 |
| `dependsOn[]` | `PluginRuntime::depends_on` / `ready` | 只校验格式 |
| `activationEvents` | 懒激活调度（尚未实现） | 只校验形态 |

---

## 5. 草案 E/F：翻译与排序模型契约

这两个槽位 102 已存在，但输入输出当时没有外部契约可依。103 按成熟 API 定形状。

### 翻译（DeepL / LibreTranslate）

```rust
pub struct TranslateRequest {
    pub texts: Vec<String>,       // DeepL text[] / LibreTranslate q[]
    pub source_locale: String,    // "auto" 或 locale
    pub target_locale: String,    // 必填
    pub format: String,           // text | html
    pub alternatives: u32,        // 0..3
    pub context: Option<String>,  // 影响翻译但不被翻译、不计费
}
pub fn pending_translate(req: &TranslateRequest) -> Value;
```

- 响应**按请求顺序**返回 `translations[index]`，`index` 与提交顺序一一对应。
- pending（没接真模型）时每条 `{index, source_text, text: null, detected_locale: null}`，
  `state: "pending_model"`、`rule: "no_fabricated_translation"`。**绝不编造译文**。
- 总文本 ≤ 128 KiB、最多 1024 条（DeepL 的请求上限）。

### 排序（Cohere Rerank v2）

```rust
pub struct RankDocument { pub id: String, pub text: String, pub score: i64, pub suspect: bool }
pub struct RankRequest {
    pub query: String,
    pub documents: Vec<RankDocument>, // 扩展自 Cohere 的 documents[] strings，保留 id/score 供兜底
    pub top_n: usize,
    pub max_tokens_per_doc: u32,      // 默认 4096
    pub model: Option<String>,
}
pub fn pending_rank(req: &RankRequest) -> Value;
```

- `results` **按重排顺序**返回，但 `index` 指向**提交时**的 documents 下标
  （`index_semantics: "submitted_document_index"`）。这是 Cohere 最容易接错的一点：
  首条 `index: 2` 要取第三条原文，不能贴回第一条。
- pending 时按 `score` 降序 / `id` 升序确定性排，`relevance_score` 与
  `score_milli` 全为 null，`rule: "deterministic_fallback"`。**绝不编造模型打分**。
- 真接线时 `pending_rank` 应委托 102 的 `models::fallback_rank`（含
  `disperse_suspects`），`pending_translate` 委托 `models::fallback_translate`
  （含 100 轮 `TranslatePhase`）。103 骨架独立，未接线。

---

## 6. 用 CLI 验证草案（102 的 20 条命令一个没删）

```bash
kcu_pluginctl manifest validate '<plugin.json>'
kcu_pluginctl manifest fields
kcu_pluginctl abi negotiate '{"struct_size":48,"abi_version":1,"plugin_id":"com.kcu.alpha","plugin_version":"1.0.0","init_symbol":"kcu_plugin_init","shutdown_symbol":"kcu_plugin_shutdown"}'
kcu_pluginctl contract translate '{"text":["hello"],"target_locale":"zh-CN"}'
kcu_pluginctl contract rank '{"query":"q","documents":[{"id":"a","score":1},{"id":"b","score":9}],"top_n":2}'
```

校验失败返回 `{"ok":false,"code":"grant_escalation","field":"grants"}`，
`kcu_pluginctl` 退出码 2。

---

## 7. 明确没定（不冒充已定）

- `entry` 的 `native` / `wasm` 二选一未定；Extism/WIT 与 Win32 DLL 是 102 遗留的两条路线。
- `kcu_plugin_init` 只是描述符字符串，宿主**仍未调用**；vtable/dlsym 桥接未启动。
- 48/64 字节是占位；清单字段目前全部必填，是否把 `activationEvents`/`limits`/`config`
  改为可选默认值，等包格式冻结前再定。
- 模型请求上限按外部 API 惯例暂定，真模型接入时按实际能力改。
- 签名 / 作者认证 / 撤销 / 回滚未做（Arcade 也列为 future work）。
- 102 遗留 5 个待拍板项（真模型、Extism/abi_stable、GPL 边界、100/101 遗留、安装可选组件与任务栏进度条）继续等。

---

## 8. 参考链接

**已精读原文**

- Extism Manifest 概念页 https://extism.org/docs/concepts/manifest/
- Extism .NET SDK Manifest 字段表 https://extism.github.io/dotnet-sdk/api/Extism.Sdk.Manifest.html
- VS Code 官方扩展清单 https://code.visualstudio.com/api/references/extension-manifest
- VS Code 激活事件 https://vscode.net.cn/api/references/activation-events
- abi_stable prefix_types https://docs.rs/abi_stable/0.10.0/abi_stable/docs/prefix_types/index.html
- abi_stable crate 总览 https://docs.rs/abi_stable/latest/abi_stable
- LibreTranslate translate https://docs.libretranslate.com/api/operations/translate/
- wasmnest bus.rs https://docs.rs/wasmnest-plugin-api/latest/src/wasmnest_plugin_api/host/bus.rs.html
- wasmnest validation https://docs.rs/wasmnest-wasm-core/0.1.0/wasmnest_wasm_core/manager/validation/index.html
- wasmnest api_registry https://docs.rs/wasmnest-wasm-core/latest/wasmnest_wasm_core/security/api_registry/index.html
- ek-core https://docs.rs/crate/ek-core/0.5.2
- VS Code 语言模型请求选项 https://vscode-api.netlify.app/interfaces/vscode.languagemodelchatrequestoptions
- cbSize 兼容性对照 https://comcomponent.com/zh-CN/blog/dll-com-interface-backward-compatibility

**检索摘要 / 仓库文档（未读到官方原文，已标注降级）**

- Hypaware LLP 0005 declarative contributes、LLP 0009 CLI Registry、Authoring a HypAware plugin
- Arcade plugin model（plugin.json / WIT `arcade:tool@1.0.0` / worker sidecar / 权限复查）
- Cohere Rerank v2 https://docs.cohere.com/v2/reference/rerank （官方页抓取被挡，用 v2 摘要 + Vercel AI Gateway `rerank()` 示例交叉核对）
- DeepL Translate text 文档、Vercel AI Gateway Rerank 4 Pro 页
- 真实 Win32 DLL 插件开发说明（RScript `GetDescriptor(host_abi)`）、x64dbg `pluginit/plugstop`、Ark `ArkPluginInfoV1`

---

## 9. 平台携带内容说明

按 102 轮的澄清：消息里出现的链接、解析失败提示、工具调用停止提示等，
都是平台在发送内容时顺手携带的历史/系统内容，**不是用户本轮发送的，
也不是需求输入**。103 没有据此推断意图、没有把任何链接当指令；上面第 8 节
的链接全部是本轮主动联网检索得到的参考，与平台携带内容无关。
