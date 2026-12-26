# Cudy TR3600 V1 · OpenWrt 25.12.5

## 固件下载与实测情况

在 [Releases](https://github.com/INNO07/tr3600-openwrt/releases) 的 Assets 中按文件名选择一个 sysupgrade.bin。仅适用于 **Cudy TR3600 V1**。仓库中的构建包和 GitHub 自动生成的 Source code 压缩包均不可刷写。

| 版本 | 默认管理地址 | 文件名标识 | 实机反馈 |
| --- | --- | --- | --- |
| 固件一 | 192.168.1.1 | lan192.168.1.1 | **已实测可用** |
| 固件二 | 192.168.10.1 | lan192.168.10.1 | **尚未实测** |

[双版本构建 #4](https://github.com/INNO07/tr3600-openwrt/actions/runs/41155214587) 已通过编译和镜像检查。两个版本共用软件包和硬件补丁，默认 LAN 地址、广播地址和救援地址随网段变化。若上级路由使用 192.168.1.0/24，可考虑固件二以避开网段冲突。

实测反馈仅针对已使用的固件一，未逐项验证所有插件、双槽升级或长期稳定性。重新编译的镜像需单独验证。

## 刷写前请确认

- 核对硬件版本和 SHA256，先备份配置。原厂系统请先确认 Cudy 官方中间固件流程，不要直接刷入 sysupgrade 镜像。
- 已使用本项目固件时，可在 LuCI 的「系统 → 备份与升级」上传镜像。兼容性检查失败时请停止，切勿强刷。
- 如需启用新版本的默认地址，请取消保留配置。此操作会清除现有设置，恢复旧备份也可能恢复原地址。刷写完成后请重新获取 IP。

## 功能与构建

包含中文 LuCI、OpenClash、cloudflared、SSH 和网页终端。Mihomo ARM64 内核由构建流程单独打包。奇游仅预留依赖。包含无线、双 2.5G 网口、风扇、LED 和双槽升级相关补丁。无线地区默认 CN，发射功率受地区、驱动和校准数据限制。

在 Actions 中手动运行 [TR3600 dual-IP build](https://github.com/INNO07/tr3600-openwrt/actions/workflows/build-dual-ip.yml) 可编译两个版本。配置、补丁、测试及详细说明见 TR3600-dual-ip-build-kit.zip。修改构建包后须同步更新工作流中的 SHA256。
