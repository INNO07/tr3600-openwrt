# Cudy TR3600 V1 · OpenWrt 25.12.5

## 固件下载与实测情况

仅适用于 **Cudy TR3600 V1**。按默认管理地址选择一个已编译好的固件，点击即可下载，无需解压或自行编译。

| 默认管理地址 | 直接下载（约 29.2 MiB） | 实机反馈 |
| --- | --- | --- |
| 192.168.1.1 | [下载固件一 .bin](https://github.com/INNO07/tr3600-openwrt/releases/download/v25.12.5-dual-5/openwrt-25.12.5-mediatek-filogic-cudy_tr3600-v1-lan192.168.1.1-build5-squashfs-sysupgrade.bin) | 原版本已实测可用，本次重编译后尚未实测 |
| 192.168.10.1 | [下载固件二 .bin](https://github.com/INNO07/tr3600-openwrt/releases/download/v25.12.5-dual-5/openwrt-25.12.5-mediatek-filogic-cudy_tr3600-v1-lan192.168.10.1-build5-squashfs-sysupgrade.bin) | 尚未实测 |

[SHA256 校验文件](https://github.com/INNO07/tr3600-openwrt/releases/download/v25.12.5-dual-5/SHA256SUMS) · [发布说明](https://github.com/INNO07/tr3600-openwrt/releases/tag/v25.12.5-dual-5)

两个版本均已通过构建检查和下载校验。软件包与硬件补丁相同，默认 LAN 地址、广播地址和救援地址随网段变化。若上级路由使用 192.168.1.0/24，可选择固件二避开网段冲突。

## 刷写前请确认

- 核对硬件版本和 SHA256，先备份配置。原厂系统请先确认 Cudy 官方中间固件流程，不要直接刷入 sysupgrade 镜像。
- 已使用本项目固件时，可在 LuCI 的「系统 → 备份与升级」上传镜像。兼容性检查失败时请停止，切勿强刷。
- 如需启用新版本的默认地址，请取消保留配置。此操作会清除现有设置，恢复旧备份也可能恢复原地址。刷写完成后请重新获取 IP。

## 固件功能

包含中文 LuCI、OpenClash、cloudflared、SSH 和网页终端。Mihomo ARM64 内核由构建流程单独打包。奇游仅预留依赖。包含无线、双 2.5G 网口、风扇、LED 和双槽升级相关补丁。无线地区默认 CN，发射功率受地区、驱动和校准数据限制。
