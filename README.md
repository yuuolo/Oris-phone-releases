# Oris-phone

Oris-phone Android 安装包分发仓库。源码在独立私有仓库维护；这里仅提供 APK、SHA-256、更新清单与安装说明，不存放源码或签名密钥。

首个 Oris-phone 版本正在验收，尚未发布。后续安装包见本仓库 Releases。

## 从 Prism 迁移

1. 不要先卸载原 Prism。先安装 **迁移助手（bridge）**，原包名 `dev.prism.android`、原签名，覆盖保留旧数据。
2. 另行安装 **Oris-phone**，新包名 `dev.oris.phone`。
3. 断开 VPN，从旧应用首页“迁移到 Oris-phone”发起，两边确认。新应用需尚无节点或完整配置，已有配置时拒绝覆盖。
4. 迁入后核对节点、规则与 DNS，再重新授予 VPN 权限。确认正常后可自行卸载旧 Prism。

迁移包含节点及凭据、订阅、分流、DNS、完整配置与脚本、providers 缓存及地区数据。流量与节点质量历史留在旧应用，VPN 权限不迁移。

旧硬编码私有仓库地址的版本可能无法检查更新，需要手动安装一次原签名迁移助手。旧更新通道只发原包桥接，不向旧包推送新包名 APK。

`android-updates` 仅供 Oris-phone；`android-legacy-updates` 仅供迁移助手。仍处于 Beta，真机长时稳定性条件尚未完成。