# PonForge Flash · Windows 一键三态刷机与运维台

> 本仓库 **仅发布 Windows 运行成品与使用说明（`PonForge-Flash-V1.3.exe` / `PonForge-Flash-V1.3-guide.html` / `SHA256SUMS`），不含源码**。  
> 适用平台：**Airoha AN7581 系列 XG-PON 光猫 / 网关**（`Nokia XG-040G-MD` 实机验证；支持同平台多款设备）。

---

> **PonForge Flash 当前版本：V1.3**（2026-12-15）
>
> 本仓库此前**一直没有正式发布**（v1.0 长期停留 draft），本版为**首次公开**：
> `PonForge-Flash-V1.3.exe` + `.sig` + `PonForge-Flash-V1.3-guide.html`（中文说明）+ `SHA256SUMS`。
> 工具能力：三态安全刷写（运行态 SSH / Web U-Boot / 原厂固件）、云端拉取固件（GitHub/Gitee）、
> 工具自更新、线路迁移（PON SN / PPPoE / VLAN / MTU / CPU 频点）、全分区备份、一键体检与进 Web U-Boot。

## 三件套版本矩阵（当前）

| 组件 | 版本 | 说明 |
|---|---|---|
| PonForge OS | **V1.3** | 系统镜像（`.itb`） |
| PonForge Boot | **V1.3** | Web U-Boot（`.fip`，11 机型） |
| PonForge Flash | **V1.3** | 本仓库：`PonForge-Flash-V1.3.exe` |

本工具与 OS 版本线同步发布；OS/Boot 可独立升级，但 Flash 建议用最新版（旧版可能不适配新资产命名）。

---

## 一、官方三件套仓库（国际 GitHub + 国内 Gitee 直连）

| 组件 | 说明 | GitHub | Gitee 国内源 |
|---|---|---|---|
| **PonForge OS** | 主系统 OpenWrt 固件（`.itb` + 签名） | <https://github.com/keunlo/ponforge-os/releases> | <https://gitee.com/th-one/ponforge-os/releases> |
| **PonForge Boot** | 独立 Web U-Boot 救砖引导（`.fip`） | <https://github.com/keunlo/ponforge-boot/releases> | <https://gitee.com/th-one/ponforge-boot/releases> |
| **PonForge Flash** | Windows 一键三态刷机与运维台（`.exe`） | <https://github.com/keunlo/ponforge-flash/releases> | <https://gitee.com/th-one/ponforge-flash/releases> |

---

## 软件界面预览

| ① 三态刷机与云端拉取 | ② 光猫线路与主频迁移 |
|---|---|
| ![三态刷机](docs/screenshots/01-flash.png) | ![线路配置](docs/screenshots/02-line-config.png) |

| ③ 全分区流式备份 | ④ 健康诊断与一键进 U-Boot |
|---|---|
| ![流式备份](docs/screenshots/03-backup.png) | ![健康诊断](docs/screenshots/04-diagnostics.png) |

---

## 二、核心功能介绍

1. **三态识别与安全刷写**：
   - **运行态 PonForge / OpenWrt (SSH)**：自动探测 `board_name` 并校验双向 SHA256、`fwtool` 机型身份与 `sysupgrade -T` 兼容性；刷 `.fip` 写入 UBI `fip` 卷后自动逐字节回读核验，支持保留配置或纯净重装。
   - **Web U-Boot 恢复态 (`192.168.1.1`)**：有线接入 **1G LAN 口**，本地预验 FIT/FIP 合法性后经 `/api/upload` + `/api/task`（并兼容传统 multipart 接口）刷写并自动重启。
   - **原厂出厂固件态（仅针对移动 XG-040G-MD 社区免拆方案）**：内置「原厂无拆机转换向导」，支持通过 `CMCCAdmin` 开启 FTP 后经 `user` + `su user_ftp` 提权，**自动经 FTP 拉取备份 `mtd0 / mtd6(bosa) / mtd7(ri)` 至电脑并核对 SHA256 后**，由免管理员权限内置 TCP 服务写后回读刷入自备 512 KiB 过渡 `tcboot.bin`（或 3.3V 串口 XMODEM 迁移）。*（注：未在未改机原厂实机跑过整套流程，写入前请确认本地备份已校验通过。）*
2. **云端拉取与工具自更新**：
   - 内置目标机型下拉框，可直接从 GitHub（支持 `gh-proxy.com` 加速）或国内 Gitee 直连下载对应机型的最新 `.itb` 与 `.fip` 并核对 `SHA256SUMS`。
   - 右上角「在线检查工具更新」支持新版客户端自动校验 SHA256 后替换重启。
3. **线路迁移、全分区备份与一键救砖**：
   - 支持一键从旧设备回读并下发 `PON SN` / `PPPoE 账号密码` / `VLAN` / `MTU` 与 CPU 频点；
   - 流式全分区备份所有 `mtd` 分区与系统配置包（不占光猫 `/tmp` 内存）；
   - 一键体检光功率、WireGuard、PPE 硬件加速、SoC 温度，并支持弹窗确认一键重启进入 Web U-Boot。

---

## 三、支持机型列表

- **✅ 实机全流程验证**：`Nokia XG-040G-MD (UBI / USB-SFP)`
- **同平台编译适配（未实机测试，固件/工具支持识别与核验）**：
  - `Nokia XG-040G-TF (UBI)`
  - `FiberHome 烽火 HG5382A` / `HG5585F (CT / CU / USB-SFP)` / `AN4475-G2`
  - `Gemtek 智易 XG2010G` / `XR1710G (仅 U-Boot)`
  - `Unionman 九联 UNG00A`
  - `ZNXT 兆能 ZN504XG-D` / `ZN515XG-D`
  - `H3C 华三 HM2004-DU (仅 U-Boot)`

---

## 四、使用提示与反馈

- 运行环境：Windows 10 / 11（内置 `.NET Framework 4.x` 与系统 `OpenSSH`，单文件免安装）。
- 详细操作图文请参阅同目录下 `PonForge-Flash-V1.3-guide.html`。
- 交流反馈：QQ 群 `711079978`。
