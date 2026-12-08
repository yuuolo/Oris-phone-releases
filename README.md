# Oris-phone

当前版本 **0.3.0-beta.1（code 21）**。源码在独立私有仓库维护；本仓库公开分发签名 APK、校验和与更新清单。

| 使用场景 | 下载 | 包名 |
| --- | --- | --- |
| 新安装、已迁入用户 | [Oris-phone 新应用](https://github.com/yuuolo/Oris-phone-releases/releases/tag/android-v0.3.0-beta.1) | `dev.oris.phone` |
| 原 Prism 用户迁移第一步 | [原签名迁移助手](https://github.com/yuuolo/Oris-phone-releases/releases/tag/android-v0.3.0-beta.1-bridge) | `dev.prism.android` |

每个发布页面提供 APK 和同名 `.sha256` 文件。安装包见上表，更新清单由应用使用。

## 从 Prism 迁移

1. **保留原 Prism**，先用迁移助手覆盖安装；原包名、原证书保留 UID、Keystore 与配置。
2. 另行安装 Oris-phone。新包名会产生独立应用。
3. 断开两边 VPN，在旧应用首页发起“迁移到 Oris-phone”，双方确认。新应用需尚无节点或完整配置，已有配置时拒绝覆盖。
4. 核对节点、规则、DNS 与显式 UID/包名分流后，重新授予新应用 VPN 权限再连接。
5. 确认正常后，可自行卸载旧应用；流量与节点质量历史仍留在旧应用。

迁移包含节点及凭据、订阅、分流、DNS、完整配置与 JavaScript、providers/远程规则集缓存和地区数据，新 UID 重新加密。旧应用数据保留，迁移不自动连接。若旧应用的分流名单选中了新 Oris-phone，请先在旧应用移除这一项，再迁移。

旧版本硬编码的源码仓库地址已私有化，无法检查更新时需手动安装一次原签名迁移助手。仍使用 `yuuolo/prism` 公开兼容通道的旧版本继续接收原包桥接。

`android-updates` 供新应用使用，`android-legacy-updates` 供迁移助手使用；旧 `yuuolo/prism/android-updates` 只发原包桥接。桌面更新通道保持原状。

本版已通过 Android 8/17 完整软件 CI、八份独立 180 秒后台报告，以及实际原签名 Beta.2 直接覆盖、新包迁移和独立加密验收。仍为 Beta，真机长时锁屏、耗电与真实切网条件待验收；高级新协议、iOS 与 HarmonyOS NEXT 继续暂停。