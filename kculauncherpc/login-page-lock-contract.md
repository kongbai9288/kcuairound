# KCU 启动器登录页替换锁定契约（104）

> 主仓实现：`src/lightweight/kcu_login_lock.rs`
> 决策登记：`docs/decisions/104-login-page-lock.md`（主仓）
> 守卫：`scripts/kcu_login_lock_guard.py`（CI 第 46 步）

---

## 0. 一句话需求

**登录页禁止任何人替换**，唯一例外是使用启动器所有者密钥完成校验的替换；
同时**保留所有 `kcu` / `KCU` 开头的命名**，一个都不改、不删。

## 1. 默认状态：锁死

启动器出厂时内置一份登录页字节，摘要编译期钉死：

```
KCU_LOGIN_PAGE_ID    = "lightweight.login.page"
KCU_LOGIN_PAGE_V1    = 114 字节（brand=KCU / 三级登录 / lock=owner_key_required）
KCU_LOGIN_DIGEST_V1  = 0fe5fd97bcb02ec88d15dcc88a4743533c5ac9df8538efe2765e8679387df765
```

- 加载内置页 → `allowed_builtin`，不需要密钥，正常启动零额外成本。
- 页面字节有任何变化 → 一律走密钥校验；**没配用户密钥时返回
  `denied_unconfigured`**，替换失败。
- `KCU_LOGIN_TRUSTED_FINGERPRINT` 与 `KCU_LOGIN_TRUSTED_PUBLIC_KEY`
  出厂为**全零占位**，仓库里不存任何真实所有者密钥。

## 2. 唯一合法替换通道：所有者密钥

「对照称密钥」措辞有歧义（Q-104-01）：按「对称密钥」与「配对/非对称密钥」
两种合理解读都实现，删除其中一条不影响其余行为。

| 通道 | 凭证 | 编译期锚点 | 校验链 |
| --- | --- | --- | --- |
| `symmetric_hmac_sha512` | `key_hex`（32B）+ `tag_hex`（32B） | `KCU_LOGIN_TRUSTED_FINGERPRINT` | `sha512(key)[..32]` 常数时间比对指纹 → HMAC-SHA512(key, page)[..32] 常数时间比对 tag |
| `asymmetric_ed25519_detached` | `public_key_hex`（32B）+ `signature_hex`（64B） | `KCU_LOGIN_TRUSTED_PUBLIC_KEY` | 公钥常数时间比对锚点 → `verify_detached(pk, page, sig)` |

**为什么绕不过**：指纹/公钥是编译期 `const`，模块内没有 `std::env::var`，
不能靠改环境变量换锚点；攻击者自造密钥并注入 `KCU_LOGIN_KEY` 也会因指纹
不匹配被拒。`KCU_LOGIN_KEY` 只是运行时注入位，不持久化、不进 argv、不进日志。

### 部署步骤（由所有者在自己本机执行，本轮未代做）

```python
import hashlib, hmac
key = bytes.fromhex("<你的 32 字节对称密钥 hex>")
fp  = hashlib.sha512(key).digest()[:32]
tag = hmac.new(key, new_page_bytes, hashlib.sha512).digest()[:32]
print("fingerprint", fp.hex())
print("tag", tag.hex())
```

1. 把 `fp.hex()` 写进主仓常量 `KCU_LOGIN_TRUSTED_FINGERPRINT`（或把你的
   Ed25519 公钥写进 `KCU_LOGIN_TRUSTED_PUBLIC_KEY`），**重新编译**。
2. 替换包携带新页面字节 + `tag`；运行时注入 `KCU_LOGIN_KEY`。
3. 宿主校验通过 → `allowed_with_key`，更新 `active_digest` 并 `revision += 1`。

> 指纹/公钥只能编译期替换，不要做成运行时可配置项。

## 3. 决策码

| code | 含义 | 是否放行 |
| --- | --- | --- |
| `allowed_builtin` | 与当前锁定摘要一致的内置页 | 是 |
| `allowed_with_key` | 所有者密钥校验通过的替换 | 是，并推进 revision |
| `denied_no_proof` | 页面被改但没带凭证 | 否 |
| `denied_key_mismatch` | 注入密钥指纹 / 公钥与编译期锚点不符 | 否 |
| `denied_bad_tag` | HMAC tag 错误或编码错 | 否 |
| `denied_bad_signature` | Ed25519 签名错误或页面被二次篡改 | 否 |
| `denied_invalid_page` | 空页或 >1 MiB | 否 |
| `denied_unconfigured` | 占位锚点未换成所有者真值 | 否 |

审计：每次尝试写一行 `[KCU] lightweight login-lock <code> revision=N digest=<hex>`，
**只有 code、revision、digest**，页面字节与密钥永不入审计。
合法替换后，旧内置页再回来也按「替换」处理，仍需密钥（防回滚）。

## 4. CLI（`kcu_pluginctl login-lock ...`）

```
login-lock status                 # locked / owner_key_configured / revision / 摘要
login-lock verify <page-hex>       # 用默认生产 guard 判定，不改状态
login-lock fields                 # 契约字段与决策码快照
login-lock selftest               # 隔离实例演示 5 个分支，不碰生产 guard
```

`selftest` 输出示例（隔离实例，生产 guard 仍是全零占位）：

```json
{"cases":{"builtin":"allowed_builtin",
          "replacement_without_key":"denied_no_proof",
          "wrong_key":"denied_key_mismatch",
          "owner_symmetric_key":"allowed_with_key",
          "owner_ed25519_key":"allowed_with_key"},
 "default_guard_replacement":"denied_unconfigured",
 "production_guard_untouched":true}
```

102 的 20 条命令、103 的 3 条命令一条没删，只新增这一组。

## 5. 保留全部 kcu 命名（可验证）

守卫把 103 结束时的 **56 个** kcu/KCU 前缀命名冻结成基线，用同一正则扫当前
工作区：**允许新增，不允许缺失**，缺一个即 CI FAIL。基线包含（不限于）：

```
kcu-core / kcu_core / kcu_pluginctl / kcu_plugin_init / kcu_plugin_shutdown /
kcu-launcher-desktop / kcu-launcher-verifier / kcu-paper / kcu-plugin /
kcu_plugin_abi_major / kcu_plugin_abi_minor / kcu_mod_download_ /
kcu_lifecycle_ / kcu_fixture_ / kcu_api_ / kcu_recorder / kcu_robust_048 /
kcuBound / KCU_PAT / KCU_LANG / KCU_BACKEND_BASE / KCU_MIRROR_BASE /
KCU_NAMESPACE / KCU_TEST_ROOT / KCU-7F3A / [KCU] ...
```

本轮新增同样延续前缀：`KcuLoginGuard` / `KcuLoginProof` /
`KcuLoginDecision` / `KCU_LOGIN_*` / `kcu_login_*` /
`kcu_login_lock.rs` / `kcu_login_lock_guard.py`。

原 `src/lightweight/login.rs`（`AuthKind` / `LoginSession` / 三级登录回退）
一行未改；`api::v1` 四行 `pub use`、101/102/103 模块、LICENSE、Cargo.toml
依赖、演示页、vendor 全未动，**零新增 crate**（HMAC 用仓库已有
`ed25519_compact::sha512` 手写，Ed25519 复用 `updater::verify`）。

## 6. 明确未做

- 占位常量还没换成你的真实指纹/公钥（需要你给值或自己本地改）。
- 登录页真实载体（内嵌 HTML / 磁盘文件 / WebView2 资源）的加载钩子未接线；
  当前锁的是模块内建页面字节。
- 密钥轮换、撤销、安装器层写保护未做。
- 生产纪律：密钥不进 argv、不进日志、不进仓库；CLI `selftest` 用的是隔离实例，
  演示密钥不是所有者密钥。

## 7. 待拍板

- **Q-104-01**「对照称密钥」= 对称密钥 / 配对（非对称）密钥 / 两者都要？当前两者都做。
- **Q-104-02** 登录页真实载体与加载时机？接线未做。
- **Q-104-03** 是否现在替换占位锚点（需你提供真值）。
- 102/103 遗留项继续等：真模型、Extism/abi_stable、GPL 边界、entry native/wasm。

## 8. 平台携带内容说明

按 102 起的澄清：消息里的链接、解析失败提示、工具调用停止提示等均为平台
随消息携带的历史/系统内容，非用户发送、非需求输入。本轮未据此推断意图、
未把链接当指令；与 104 需求无关。
