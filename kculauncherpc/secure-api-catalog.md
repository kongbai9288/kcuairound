# KCU 启动器安全 API 目录（105 · 271 条）

> 主仓实现：`src/plugins/api_catalog.rs` · 状态机：`src/plugins/inner_route.rs`
> 守卫：`scripts/secure_api_guard.py`（CI 第 47 步）· 决策：`docs/decisions/105-secure-routing-and-api-catalog.md`（主仓）

## 0. 三层

| 层 | 条数 | 谁能用 |
| --- | --- | --- |
| `outer` | 245 | 所有插件，默认开放 |
| `inner` | 18 | 经 owner 认证的安全插件（或 owner 本人） |
| `core` | 8 | 仅抽象调用，禁止直接读 token / 保护文件 |

标记：`destructive`（删除/破坏性，必带 `confirm`）、`selfdeny`（禁止自管理）、
`direct_read_denied`（永拒直读）、`protected/localonly/audit/abstract`（核心保护层四件套）、
`certified`（内层）、`owner`（仅用户）、`certify`（用户认证动作）、`model/ui/network/lifecycle`。

## 1. 按功能域逐条列出

### appearance（9 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `appearance.theme.list` | `outer` | `read` |
| `appearance.theme.set` | `outer` | `write,confirm` |
| `appearance.font.set` | `outer` | `write,confirm` |
| `appearance.scale.set` | `outer` | `write,confirm` |
| `appearance.accent.set` | `outer` | `write,confirm` |
| `appearance.background.set` | `outer` | `write,confirm` |
| `appearance.preview.render` | `outer` | `ui` |
| `appearance.reset` | `outer` | `destructive,confirm` |
| `appearance.assets.list` | `outer` | `read` |

### auth（11 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `auth.list_accounts` | `outer` | `read` |
| `auth.add_account` | `outer` | `write,confirm` |
| `auth.remove_account` | `outer` | `destructive,confirm` |
| `auth.switch_account` | `outer` | `write,confirm` |
| `auth.refresh_token` | `core` | `protected,localonly,audit,abstract` |
| `auth.read_token_file` | `core` | `protected,localonly,audit,direct_read_denied` |
| `auth.use_credential` | `core` | `protected,localonly,audit,abstract` |
| `auth.pair_code_start` | `outer` | `write,confirm` |
| `auth.pair_code_poll` | `outer` | `read` |
| `auth.login_page_replace` | `outer` | `destructive,confirm,owner` |
| `auth.login_page_verify` | `outer` | `read` |

### backup（8 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `backup.create` | `outer` | `write,confirm` |
| `backup.list` | `outer` | `read` |
| `backup.restore` | `outer` | `write,confirm` |
| `backup.delete` | `outer` | `destructive,confirm` |
| `backup.migrate` | `outer` | `write,confirm` |
| `backup.verify` | `outer` | `read` |
| `backup.schedule.set` | `outer` | `write,confirm` |
| `backup.snapshot.read` | `outer` | `read` |

### cli（8 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `cli.command.list` | `outer` | `read` |
| `cli.command.run` | `outer` | `write` |
| `cli.command.delete` | `outer` | `destructive,confirm` |
| `cli.command.restrict` | `outer` | `write,confirm,owner` |
| `cli.session.read` | `outer` | `read` |
| `cli.history.read` | `outer` | `read` |
| `cli.history.clear` | `outer` | `destructive,confirm` |
| `cli.output.capture` | `outer` | `read` |

### diagnostics（9 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `diagnostics.log.read` | `inner` | `read,certified` |
| `diagnostics.log.tail` | `outer` | `read` |
| `diagnostics.audit.read` | `inner` | `read,certified` |
| `diagnostics.audit.watch` | `inner` | `write,certified` |
| `diagnostics.report.generate` | `outer` | `write` |
| `diagnostics.report.export` | `outer` | `write,confirm` |
| `diagnostics.diag_line.emit` | `outer` | `read` |
| `diagnostics.health.read` | `outer` | `read` |
| `diagnostics.crash.report` | `outer` | `write,confirm` |

### download（12 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `download.queue.add` | `outer` | `write` |
| `download.queue.pause` | `outer` | `write` |
| `download.queue.resume` | `outer` | `write` |
| `download.queue.cancel` | `outer` | `write,confirm` |
| `download.queue.retry` | `outer` | `write` |
| `download.queue.clear` | `outer` | `destructive,confirm` |
| `download.progress.read` | `outer` | `read` |
| `download.progress.aggregate` | `outer` | `read` |
| `download.mirror.select` | `outer` | `write,confirm` |
| `download.mirror.list` | `outer` | `read` |
| `download.history.read` | `outer` | `read` |
| `download.history.clear` | `outer` | `destructive,confirm` |

### i18n（8 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `i18n.locale.list` | `outer` | `read` |
| `i18n.locale.set` | `outer` | `write,confirm` |
| `i18n.pack.load` | `outer` | `write` |
| `i18n.pack.read` | `outer` | `read` |
| `i18n.key.resolve` | `outer` | `read` |
| `i18n.plugin.register` | `outer` | `write` |
| `i18n.fallback.trace` | `outer` | `read` |
| `i18n.missing.report` | `outer` | `read` |

### installer（9 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `installer.page.read` | `outer` | `read` |
| `installer.component.list` | `outer` | `read` |
| `installer.component.toggle` | `outer` | `write` |
| `installer.dir.set` | `outer` | `write,confirm` |
| `installer.dir.validate` | `outer` | `read` |
| `installer.progress.read` | `outer` | `read` |
| `installer.progress.render` | `outer` | `ui` |
| `installer.start` | `outer` | `write,confirm` |
| `installer.rollback` | `outer` | `destructive,confirm` |

### instance（12 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `instance.list` | `outer` | `read` |
| `instance.create` | `outer` | `write,confirm` |
| `instance.delete` | `outer` | `destructive,confirm` |
| `instance.rename` | `outer` | `write,confirm` |
| `instance.duplicate` | `outer` | `write,confirm` |
| `instance.import` | `outer` | `write,confirm` |
| `instance.export` | `outer` | `write,confirm` |
| `instance.switch_active` | `outer` | `write` |
| `instance.read_meta` | `outer` | `read` |
| `instance.repair` | `outer` | `write,confirm` |
| `instance.pin` | `outer` | `write` |
| `instance.audit_state` | `inner` | `read,certified` |

### java（8 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `java.runtime.list` | `outer` | `read` |
| `java.runtime.detect` | `outer` | `read` |
| `java.runtime.select` | `outer` | `write,confirm` |
| `java.runtime.install` | `outer` | `write,confirm` |
| `java.runtime.remove` | `outer` | `destructive,confirm` |
| `java.args.set` | `outer` | `write,confirm` |
| `java.memory.set` | `outer` | `write,confirm` |
| `java.compat.check` | `outer` | `read` |

### launcher（12 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `launcher.boot.read_state` | `outer` | `read` |
| `launcher.boot.select_mode` | `outer` | `write` |
| `launcher.boot.shutdown` | `outer` | `lifecycle,destructive,confirm` |
| `launcher.boot.restart` | `outer` | `lifecycle,destructive,confirm` |
| `launcher.boot.check_update` | `outer` | `read,network` |
| `launcher.boot.apply_update` | `outer` | `write,destructive,confirm` |
| `launcher.boot.switch_channel` | `outer` | `write,confirm` |
| `launcher.boot.read_build_info` | `outer` | `read` |
| `launcher.boot.lock_session` | `outer` | `write,confirm` |
| `launcher.boot.unlock_session` | `outer` | `write,confirm` |
| `launcher.boot.health_probe` | `outer` | `read` |
| `launcher.boot.route_internal` | `inner` | `read,certified` |

### lifecycle（8 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `lifecycle.plugin.load` | `outer` | `write,selfdeny` |
| `lifecycle.plugin.unload` | `outer` | `write,selfdeny` |
| `lifecycle.host.shutdown` | `outer` | `lifecycle,destructive,confirm,owner` |
| `lifecycle.host.restart` | `outer` | `lifecycle,destructive,confirm,owner` |
| `lifecycle.deps.resolve` | `outer` | `read` |
| `lifecycle.ready.check` | `outer` | `read` |
| `lifecycle.state.dump` | `inner` | `read,certified` |
| `lifecycle.self.manage` | `outer` | `destructive,confirm,selfdeny,deny_all` |

### mod（12 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `mod.search` | `outer` | `read,network` |
| `mod.detail.read` | `outer` | `read,network` |
| `mod.install` | `outer` | `write,confirm` |
| `mod.uninstall` | `outer` | `destructive,confirm` |
| `mod.update` | `outer` | `write,confirm` |
| `mod.enable` | `outer` | `write` |
| `mod.disable` | `outer` | `write` |
| `mod.dependency.resolve` | `outer` | `read` |
| `mod.translate.request` | `outer` | `model` |
| `mod.rank.request` | `outer` | `model` |
| `mod.collection.list` | `outer` | `read` |
| `mod.collection.add` | `outer` | `write` |

### model（8 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `model.translate.invoke` | `outer` | `model` |
| `model.rank.invoke` | `outer` | `model` |
| `model.slot.list` | `outer` | `read` |
| `model.slot.register` | `outer` | `write,confirm` |
| `model.provider.bind` | `inner` | `write,confirm,certified` |
| `model.phase.read` | `outer` | `read` |
| `model.pending.read` | `outer` | `read` |
| `model.fallback.run` | `outer` | `model` |

### network（10 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `network.mirror.list` | `outer` | `read` |
| `network.mirror.set` | `outer` | `write,confirm` |
| `network.region.detect` | `outer` | `read,network` |
| `network.request.send` | `outer` | `write,network,confirm` |
| `network.endpoint.read` | `inner` | `read,certified` |
| `network.endpoint.set` | `outer` | `write,confirm,owner` |
| `network.doh.toggle` | `outer` | `write,confirm` |
| `network.lan.discover` | `outer` | `write,network` |
| `network.lan.pair` | `outer` | `write,network,confirm` |
| `network.proxy.set` | `outer` | `write,confirm` |

### notice（8 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `notice.list` | `outer` | `read` |
| `notice.read` | `outer` | `read` |
| `notice.dismiss` | `outer` | `write` |
| `notice.sponsor.open` | `outer` | `ui,network` |
| `notice.publish` | `outer` | `write,confirm,owner` |
| `notice.subscribe` | `outer` | `write` |
| `notice.center.open` | `outer` | `ui` |
| `notice.history.clear` | `outer` | `destructive,confirm` |

### plugin（13 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `plugin.list` | `outer` | `read` |
| `plugin.install` | `outer` | `write,confirm` |
| `plugin.unload` | `outer` | `destructive,confirm,selfdeny` |
| `plugin.enable` | `outer` | `write,selfdeny` |
| `plugin.disable` | `outer` | `write,selfdeny` |
| `plugin.upgrade` | `outer` | `write,confirm,selfdeny` |
| `plugin.delete` | `outer` | `destructive,confirm,selfdeny` |
| `plugin.grant` | `outer` | `write,confirm,selfdeny` |
| `plugin.blacklist.add` | `outer` | `write,confirm,selfdeny` |
| `plugin.blacklist.remove` | `outer` | `write,confirm,selfdeny` |
| `plugin.alias.set` | `outer` | `write,confirm,selfdeny` |
| `plugin.self.manage` | `outer` | `destructive,confirm,selfdeny,deny_all` |
| `plugin.api.expose` | `outer` | `write` |

### projection（9 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `projection.file.list` | `outer` | `read` |
| `projection.format.read` | `outer` | `read` |
| `projection.decision.step` | `outer` | `write` |
| `projection.scale.set` | `outer` | `write` |
| `projection.view.set` | `outer` | `write` |
| `projection.preview.render` | `outer` | `ui` |
| `projection.workshop.open` | `outer` | `ui` |
| `projection.entry.register` | `outer` | `write` |
| `projection.path.validate` | `outer` | `read` |

### route（10 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `route.table.read` | `inner` | `read,certified` |
| `route.table.resolve` | `inner` | `read,certified` |
| `route.tier.query` | `inner` | `read,certified` |
| `route.plugin.certify` | `outer` | `write,owner,certify` |
| `route.plugin.revoke` | `outer` | `write,confirm,owner` |
| `route.plugin.list_certified` | `inner` | `read,certified` |
| `route.outer.query` | `outer` | `read` |
| `route.outer.invoke` | `outer` | `write` |
| `route.inner.invoke` | `inner` | `write,certified` |
| `route.core.abstract_call` | `core` | `protected,localonly,audit,abstract` |

### security（12 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `security.confirm.pending` | `outer` | `read` |
| `security.confirm.one` | `outer` | `write,confirm` |
| `security.confirm.approve_all` | `outer` | `write,confirm,owner` |
| `security.confirm.revoke_all` | `outer` | `write,confirm,owner` |
| `security.protected.list` | `inner` | `read,certified` |
| `security.protected.read_raw` | `core` | `protected,localonly,audit,direct_read_denied` |
| `security.credential.use` | `core` | `protected,localonly,audit,abstract` |
| `security.credential.sign` | `core` | `protected,localonly,audit,abstract` |
| `security.audit.read` | `inner` | `read,certified` |
| `security.audit.export` | `inner` | `write,confirm,certified` |
| `security.policy.read` | `outer` | `read` |
| `security.policy.set` | `outer` | `write,confirm,owner` |

### server（10 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `server.create` | `outer` | `write,confirm` |
| `server.start` | `outer` | `lifecycle,confirm` |
| `server.stop` | `outer` | `lifecycle,confirm` |
| `server.list` | `outer` | `read` |
| `server.port.check` | `outer` | `read` |
| `server.upnp.probe` | `outer` | `read,network` |
| `server.motd.set` | `outer` | `write` |
| `server.whitelist.edit` | `outer` | `write,confirm` |
| `server.tps.read` | `outer` | `read` |
| `server.log.tail` | `outer` | `read` |

### settings（10 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `settings.root.read` | `outer` | `read` |
| `settings.root.write` | `outer` | `write,confirm` |
| `settings.group.list` | `outer` | `read` |
| `settings.group.read` | `outer` | `read` |
| `settings.item.set` | `outer` | `write,confirm` |
| `settings.defaults.restore` | `outer` | `destructive,confirm` |
| `settings.validate` | `outer` | `read` |
| `settings.export` | `outer` | `write,confirm` |
| `settings.import` | `outer` | `write,confirm` |
| `settings.registry.read` | `inner` | `read,certified` |

### skin（9 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `skin.list` | `outer` | `read` |
| `skin.preview.render` | `outer` | `ui` |
| `skin.draft.create` | `outer` | `write` |
| `skin.draft.save` | `outer` | `write` |
| `skin.draft.delete` | `outer` | `destructive,confirm` |
| `skin.draft.restore` | `outer` | `write,confirm` |
| `skin.activate` | `outer` | `write` |
| `skin.character.create` | `outer` | `write` |
| `skin.texture.export` | `outer` | `write` |

### storage（8 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `storage.cache.read` | `outer` | `read` |
| `storage.cache.clear` | `outer` | `destructive,confirm` |
| `storage.file.list` | `outer` | `read` |
| `storage.file.read` | `outer` | `read` |
| `storage.file.write` | `outer` | `write,confirm` |
| `storage.file.delete` | `outer` | `destructive,confirm` |
| `storage.path.validate` | `outer` | `read` |
| `storage.protected.read` | `core` | `protected,localonly,audit,direct_read_denied` |

### ui（9 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `ui.page.route` | `outer` | `write` |
| `ui.pane.list` | `outer` | `read` |
| `ui.pane.open` | `outer` | `ui` |
| `ui.pane.close` | `outer` | `ui` |
| `ui.button.bind` | `outer` | `write` |
| `ui.dialog.open` | `outer` | `ui` |
| `ui.dialog.confirm` | `outer` | `ui,confirm` |
| `ui.progress.render` | `outer` | `ui` |
| `ui.state.snapshot` | `outer` | `read` |

### version（10 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `version.list` | `outer` | `read` |
| `version.install` | `outer` | `write,confirm` |
| `version.remove` | `outer` | `destructive,confirm` |
| `version.set_default` | `outer` | `write` |
| `version.resolve_loader` | `outer` | `read` |
| `version.check_compat` | `outer` | `read` |
| `version.install_fabric` | `outer` | `write,confirm` |
| `version.install_api` | `outer` | `write,confirm` |
| `version.rollback` | `outer` | `destructive,confirm` |
| `version.read_manifest` | `outer` | `read` |

### window（9 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `window.overlay.add` | `outer` | `ui` |
| `window.overlay.remove` | `outer` | `ui` |
| `window.overlay.list` | `outer` | `read` |
| `window.overlay.zorder.set` | `outer` | `write` |
| `window.minimize` | `outer` | `ui` |
| `window.close` | `outer` | `ui` |
| `window.geometry.read` | `outer` | `read` |
| `window.resizable.set` | `outer` | `write,confirm` |
| `window.focus.read` | `outer` | `read` |

### world（10 条）

| API | 层 | 标记 |
| --- | --- | --- |
| `world.list` | `outer` | `read` |
| `world.open` | `outer` | `write` |
| `world.delete` | `outer` | `destructive,confirm` |
| `world.backup` | `outer` | `write,confirm` |
| `world.seed.read` | `inner` | `read,certified` |
| `world.seed.overlay.add` | `outer` | `write` |
| `world.seed.overlay.view` | `outer` | `read` |
| `world.map.render` | `outer` | `ui` |
| `world.nbt.read` | `outer` | `read` |
| `world.explore.start` | `outer` | `write` |

## 2. 单一路由决策顺序

1. `deny_all` → 永拒
2. `direct_read_denied` → 永拒（token 文件 / 保护文件）
3. `selfdeny` 且 target / 别名 / 委托链尾 == actor → 永拒
4. `core` 且非 `abstract` → 永拒
5. `localonly` 且 transport 非 `in_process|own_local_broker` → 永拒
6. `owner` 且非用户 → 永拒
7. `inner|certified` 且外层插件 → 永拒
8. `destructive|confirm` 且未确认 → `needs_confirmation`
9. 其余 → `allowed`

## 3. 确认与认证

- `confirm_one(owner, api, target)` 逐项确认；`approve_all(owner)` 一键授权所有确认（会话级）；`revoke_all(owner)` 可撤销。
- 插件不能自己确认（`plugin_cannot_confirm`）；认证只能由 owner 做（`certify`），插件不能自认证。
- 删除操作默认 `needs_confirmation`，approve-all 后连续删除全部放行。

## 4. 核心保护层

- `auth.read_token_file` / `storage.protected.read` / `security.protected.read_raw` 三条永拒直读。
- `auth.use_credential` / `security.credential.sign` / `auth.refresh_token` / `security.credential.use` / `route.core.abstract_call` 五条只允许抽象调用。
- 返回 `{result: performed, token: null, transport, audit_seq}`；不读文件、不建 socket、不起子进程、不调外部工具。
- transport 白名单只有 `in_process` / `own_local_broker`；`remote / external_tool / subprocess / url` 全拒。
- 每次调用写 `[KCU] secure actor=... api=... decision=... target=<opaque> transport=... rev=...`；target 用 SHA-512 摘要，不含密。
- 完整审计视图只对 owner + certified inner 开放；外层只拿计数。

## 5. 参考设计

- OpenSSH agent restriction：私钥不出 agent，只返回签名
- WASI capability security：默认无 ambient authority，宿主显式授予
- VS Code workspace trust：`true / limited / false` 三档静态声明
- OAuth 2.0 scope / consent：同意屏逐项或一次授予多个范围
- Android `protectionLevel=signature`：同签名才自动授予
- macOS XPC privileged helper：接口小而硬，调用方选不了「跑什么命令」
- OWASP Logging Cheat Sheet / NIST AU-3, AU-9：日志排除令牌、密码、会话标识

## 6. 明确未做 / 待拍板

- 102 既有 CLI 破坏性命令尚未改走确认闸门（Q-105-02）。
- approve-all 目前是进程内会话级，未跨进程持久化（Q-105-03）。
- owner 认证凭据形态、真实凭据后端、插件清单 capabilities 接线未定（Q-105-04/05）。
- 271 条是数据层清单，不是 271 个已实现功能；真实接线逐项待排。

## 7. 平台携带内容

按 102 起的澄清：消息里的链接、解析失败提示、工具调用停止提示等均为平台随消息携带的历史/系统内容，非用户发送、非需求输入。本轮未据此推断意图。
