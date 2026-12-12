# AX3600-25.12

- 设备：小米 AX3600（qualcommax / ipq807x，父母家）
- 上游：immortalwrt/immortalwrt `openwrt-25.12`
- 产物：适配 xiaomi_ax3600-stock 的 sysupgrade 镜像
- 默认 IP：10.10.10.1
- 编译：Actions → `Build Firmware (ImmortalWrt 25.12)` → Run workflow → 分支选 `AX3600-25.12`

配置来源：jh0072110/OwnCusWRT-Multi 同分支（2026-12-12 拉取）。
workflow 已改为 GitHub 官方 `ubuntu-22.04`，不再用 self-hosted。
