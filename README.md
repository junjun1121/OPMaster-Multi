# X86-25.12

- 设备：x86-64 软路由（家里主路由）
- 上游：immortalwrt/immortalwrt `openwrt-25.12`
- 产物：immortalwrt-x86-64-generic-erofs-combined-efi.img
- 默认 IP：172.17.17.1
- 编译：Actions → `Build Firmware (ImmortalWrt 25.12)` → Run workflow → 分支选 `X86-25.12`

配置来源：jh0072110/OwnCusWRT-Multi 同分支（2026-12-12 拉取）。
workflow 已改为 GitHub 官方 `ubuntu-22.04`，不再用 self-hosted。
