# PonForge Flash · Windows 刷机 / TTL 串口救砖与运维台

> 本仓库 **仅发布 Windows 运行成品与使用说明（`PonForge-Flash-V1.9.1.exe` / `PonForge-Flash-V1.9.1-guide.html` / `SHA256SUMS`），不含源码**。  
> 适用平台：**Airoha AN7581 系列 XG-PON 光猫 / 网关**（`Nokia XG-040G-MD` 实机验证；支持同平台多款设备）。

---

> **PonForge Flash 当前版本：V1.9.1**（2026-12-21 · 紧急热修）
>
> **原厂 → PonForge 一步首次迁移（TTL）已提供**：选好 BL2 + FIP + OS 并勾「首次迁移」→ 按住 Reset 再上电 → 工具 XMODEM 发 BL2/FIP → 进 Web 后自动「重建 UBI → 写 BL2 → 写 FIP → 写固件 → 重启」。⚠️ 旧的「原厂无拆机（tcboot）向导」V1.9 未实机验证并发生变砖事故，**已停用**；首次迁移务必先做原厂只读备份（mtd0/mtd6/mtd7 + 整片 all_flash.bin）。
> **新增「TTL 串口救砖（X 模式 · XMODEM）」**：变砖只剩电源灯时，用 3.3V USB-TTL 自动完成：按住 Reset 再上电 → `Press x` → XMODEM 发 BL2 → 重启后发 FIP → 进 Web 恢复页。（上电后等约 0.5 秒再按 Reset 是进 U-Boot，别弄反！）
> 仅保留 运行态 SSH / Web U-Boot 两态刷写；OS 仍为 V1.9（未改动）。
---

## 一、官方三件套仓库（国际 GitHub + 国内 Gitee 直连）

| 组件 | 说明 | GitHub | Gitee 国内源 |
|---|---|---|---|
| **PonForge OS** | 主系统 OpenWrt 固件（`.itb` + 签名） | <https://github.com/keunlo/ponforge-os/releases> | <https://gitee.com/th-one/ponforge-os/releases> |
| **PonForge Boot** | 独立 Web U-Boot 救砖引导（`.fip`） | <https://github.com/keunlo/ponforge-boot/releases> | <https://gitee.com/th-one/ponforge-boot/releases> |
| **PonForge Flash** | Windows 刷机 / TTL 串口救砖与运维台（`.exe`） | <https://github.com/keunlo/ponforge-flash/releases> | <https://gitee.com/th-one/ponforge-flash/releases> |

---

## 软件界面预览

| ① 刷机 / TTL 救砖与云端拉取 | ② 光猫线路与主频迁移 |
|---|---|
| ![刷机与 TTL 救砖](docs/screenshots/01-flash.png) | ![线路配置](docs/screenshots/02-line-config.png) |

| ③ 全分区流式备份 | ④ 健康诊断与一键进 U-Boot |
|---|---|
| ![流式备份](docs/screenshots/03-backup.png) | ![健康诊断](docs/screenshots/04-diagnostics.png) |

---

## 二、核心功能介绍

1. **两态识别与安全刷写（运行态 SSH / Web U-Boot）**：
   - **运行态 PonForge / OpenWrt (SSH)**：自动探测 `board_name` 并校验双向 SHA256、`fwtool` 机型身份与 `sysupgrade -T` 兼容性；刷 `.fip` 写入 UBI `fip` 卷后自动逐字节回读核验，支持保留配置或纯净重装。
   - **Web U-Boot 恢复态 (`192.168.1.1`)**：有线接入 **1G LAN 口**，本地预验 FIT/FIP 合法性后经 `/api/upload` + `/api/task`（并兼容传统 multipart 接口）刷写并自动重启。
   - **原厂出厂固件 → PonForge（一步首次迁移，TTL）**：V1.9.1 在 TTL 对话框提供「首次迁移」选项：BL2 + FIP + OS 三样齐全时，自动完成 X 模式发送 → 重建 UBI → 写 BL2 → 写 FIP → 写固件 → 重启。**旧的「原厂无拆机（tcboot）向导」已停用**（V1.9 未实机验证并发生变砖事故）。迁移会清空原厂分区/出厂 MAC，请先备份 mtd0/mtd6(bosa)/mtd7(ri) 与整片 all_flash.bin。
   - **TTL 串口救砖（X 模式 · XMODEM）**：变砖、只剩电源灯、进不去 Web U-Boot 时使用 3.3V USB-TTL；也用于原厂一步首次迁移。**按住 Reset 不放 → 再上电** = 进 TTL 救砖（X 模式）：`Press x` → 按 `x` → `CCCC` → XMODEM 发 BL2 → 设备重启后再发 FIP → Web 恢复页。**先上电、等约 0.5 秒再按住 Reset** = 进 U-Boot 菜单 / Web 恢复页（U-Boot 还活着时用这个，不需要 TTL）。工具会自动检测 Press x / C 并发送两个文件，失败也能按说明用 TeraTerm 手动 XMODEM。详见使用说明「TTL 串口救砖」章节。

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
- 详细操作图文请参阅同目录下 `PonForge-Flash-V1.9.1-guide.html`。
- 交流反馈：QQ 群 `278338957`。

---

## 🆘 自救一条命令（系统进不去时）

**① 已刷 V1.9、还没重启、SSH 还能进** —— 在路由器 SSH（root）执行：

```sh
wget -qO- https://gitee.com/th-one/ponforge-os/raw/main/rescue/ponforge-v1.9.1-rescue.sh | sh
```
> 自动：备份到 `/tmp/pf-rescue-*` → 清启动闸门 `oc_pending` → 下载并升级 U-Boot FIP 到 V1.9.1（只写 UBI `fip` 卷、回读校验）→ 检查 BL2/UBI 卷；全过提示可 `reboot`。  
> 演练 `PF_DRY=1`、不升 FIP `PF_NO_FIP=1`、自动重启 `PF_REBOOT=1`。国际源：`raw.githubusercontent.com/keunlo/ponforge-os/main/rescue/ponforge-v1.9.1-rescue.sh`。

**② 系统进不去、但 Web U-Boot 还能进（`http://192.168.1.1`）** —— 在**电脑**上执行：

Windows（PowerShell）：
```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "iwr -UseBasicParsing 'https://gitee.com/th-one/ponforge-os/raw/main/rescue/ponforge-v1.9.1-web-rescue.ps1' -OutFile \"$env:TEMP\pf-web-rescue.ps1\"; & \"$env:TEMP\pf-web-rescue.ps1\""
```
Linux / macOS / WSL：
```sh
curl -fsSL https://gitee.com/th-one/ponforge-os/raw/main/rescue/ponforge-v1.9.1-web-rescue.sh | bash
```
> 自动：确认 MD 机型 → 下载并 SHA256 校验 BL2 + FIP(V1.9.1) + OS(V1.9) → 重建 UBI → 写 BL2 → 写 FIP → 写固件 → 重启。  
> 需要电脑网线插 1G LAN 口；`-Dry`/`PF_DRY=1` 只下载校验；⚠️ 重建 UBI 会清空配置 / ri / bosa / 出厂 MAC，先备份。  
> 国际源：把 `gitee.com/th-one/.../raw/main/` 换成 `raw.githubusercontent.com/keunlo/ponforge-os/main/`；说明见 `rescue/README.md` 与 `docs/10_救砖指南.md` §2.6 / §2.7。
