<div align="center">

<img src="package/luci-theme-openonu/htdocs/luci-static/openonu/logo_1024.png" width="88" height="88" alt="OpenONU-CTCC" />

# OpenONU-CTCC

**面向 ZTE ZX279133 平台的中国电信 CTC EPON OAM 移植**

面向 ZTE ZXHN G7615AV5、创维 SK-D840N 及同平台相近设备

[![Base](https://img.shields.io/badge/Base-OpenONU%20main-394eff?style=flat-square)](https://github.com/OpenONU/OpenONU)
[![Branch](https://img.shields.io/badge/Branch-g7615av5--telecom--oam-0f6bd0?style=flat-square)](https://github.com/hexacyano-ghost/OpenONU-CTCC/tree/g7615av5-telecom-oam)
[![License](https://img.shields.io/badge/License-GPL--2.0-404042?style=flat-square)](COPYING)

</div>

---

**OpenONU-CTCC** 是 [OpenONU](https://github.com/OpenONU/OpenONU) 的分支，面向中兴 **ZX279133** 平台上的中国电信光猫（ZTE ZXHN **G7615AV5**、创维 **SK-D840N** 及同平台相近设备），专门移植并完善中国电信 **CTC EPON OAM** 链路。

OpenONU 主线已经提供基于 `/dev/zte-pon` 的净室（clean-room）用户态 OAM 实现，覆盖 IEEE 802.3ah 发现/保活、CTC 扩展 OAM 发现、LOID 认证、Triple Churning 和 2.x/3.0 Get/Set TLV；但其 CTC 扩展 OAM 版本宣告和默认 profile 与 G7615AV5 中国电信原厂固件不一致，难以在一些中国电信 OLT 上正确完成 CTC OAM 协商，进而影响注册、认证和宽带业务建立。本仓库补齐这条链路，并保留脱敏后的逆向分析与实机调试记录，方便后来者复现。

当前工作分支为 **`g7615av5-telecom-oam`**。本分支有意限定在 OAM 范围：不修改 GPON/OMCI、DSA、Wi-Fi、NPU 卸载和通用 `zte-pond` 数据面。

> [!CAUTION]
> 刷机前务必完整备份 NAND，尤其是光模块校准、设备身份和工厂参数分区。不要跨平台、跨板型或跨分区布局混刷固件与 U-Boot。本仓库不保存设备备份、用户凭据或订户参数。

## 本分支的改动

- **补齐 CTC Ext-OAM 版本宣告**：G7615AV5 电信版原厂 `oamkernel.ko` 在默认 `g_VerCtrl=0` 时宣告六项 `0xAA, 0x30, 0x21, 0x20, 0x13, 0x01`；OpenONU 基线只宣告 `0x30, 0x21, 0x20`。本分支在 `0xFE` 扩展发现 TLV 中按原厂表宣告完整列表。
- **支持选择原厂 CTC 宣告子集**：新增 UCI 选项 `pon.main.oam_ver_ctrl`（也接受 `g_VerCtrl` / `ver_ctrl`），取值 `0..5`，默认 `0`。原厂的 `6/7` 属于非 CTC 宣告，不在此分支暴露。
- **默认 profile 改为 `auto`**：OLT 提供 CTC 扩展 OAM 时走 CTC 发现、LOID 认证和后续流程；未收到 CTC offer 时，3 秒后回退到纯 IEEE 802.3ah 发现。仍可显式选择 `ctc`。
- **实机验证与文档**：在 SK-D840N 上跑通 CTC OAM 至 PPPoE 上网的完整路径，并记录刷机、OAM 调试与逆向分析资料。

## 已验证的范围

测试日期：**2026-12-28**。设备：创维 **SK-D840N**（2024-05-25 批次，ZX279133，EPON），中国电信实网 OLT。

| 项目 | 结果 |
|---|---|
| CTC 扩展 OAM 发现（版本 `0x30`） | 通过 |
| LOID 认证（使用自己的授权 LOID / 密码） | `CTC LOID auth SUCCESS` |
| OAM / PON 状态 | `zte-pondctl`: `authenticated`；`zte-ponctl`: `registered=true`、`service_ready=1` |
| `pon.<vid>` 802.1Q 子接口 + PPPoE | IPv4 上网成功，重启后自动恢复 |
| G7615AV5 | 仅做了原厂固件逆向与代码移植，本分支未在其实机上验证 |

实机测试运行的是包含六项 offer 的构建，并显式设置了 `oam_operator=auto`；当前 HEAD 中的 `oam_ver_ctrl` 子集控制，以及“新装即默认 auto”的设置，尚未在实机上分别复测。

未验证：GPON/OMCI、TR-069、IPTV/语音、IPv6、Triple Churning、增强安全、完整 OAM MIB/TLV，以及其它板型和 OLT。GPON/OMCI 是另一条协议栈，不在本分支范围内。

## SK-D840N 已验证刷机流程

以下流程在这台 2024-05-25 老批次 SK-D840N（ZX279133，512 MiB RAM，256 MiB SPI-NAND，原厂 U-Boot 2021.01-svn295200）上实际走通到 NAND 稳定启动。老机的启动槽处理与部分资料中的新批次不同；换批次或换镜像前先核对分区布局、启动槽和 FIT 配置，不要照搬。

1. **准备并进入 U-Boot**：接串口 115200 8N1，上电时打断 autoboot。PC 与设备直连并运行 TFTP；在 U-Boot 设置 `serverip`、`ipaddr`、`tftpblocksize 1468`、`tftpwindowsize 16`（`windowsize` 拼写如此）。
2. **TFTP 启动 RAM initramfs**（只驻留内存，不写 NAND）：

   ```text
   tftpboot 0x88000000 <d840n-initramfs.itb>
   fdt addr 0x88000000
   fdt print /configurations/conf@133
   bootm 0x88000000#conf@133
   ```

   注意：测试的 512 MiB 老机运行该版本（r0-6dc3938）的官方 initramfs 时，`/init` 会把约 189 MiB 的 rootfs 再复制到 tmpfs，导致 OOM，`switch_root` 随后进入半成品根文件系统。我们使用重新打包的 initramfs（不复制 rootfs，并提前喂看门狗）才稳定进入 RAM 系统；NAND 安装版不使用这个 `/init`，不受影响。细节见 [D840N_BRINGUP.md](https://github.com/hexacyano-ghost/OpenONU-CTCC/blob/g7615av5-telecom-oam/package/zte/zte-pon-tools/D840N_BRINGUP.md)。
3. **完整备份 NAND**：从 RAM 系统读回并校验所有分区（`/proc/mtd` 显示的全部 mtd；这台 256 MiB 机器含 `boot`、两个 kernel 槽、`others`、`parameter tags`、`wlan`、`usercfg` 等）。备份必须早于任何写入闪存的操作，包括 `saveenv`。该 U-Boot 没有 `tftpput`，备份通过 SSH 读取 `/dev/mtdN` 完成。
4. **保存持久启动命令**：回到 U-Boot，执行：

   ```text
   setenv bootcmd 'nand read 0x88000000 0x2200000 0x1f80000; bootm 0x880001e0#conf@133'
   saveenv
   printenv bootcmd
   ```

   这台老机的 `bootcmd=zxboot` 默认读 kernel0，而 OpenONU 安装在 kernel1。kernel1 槽的 480 字节 ZTE 槽头之后才是 FIT（`0x880001e0`，配置 `conf@133`）。Linux 中没有 `fw_setenv`，必须在 U-Boot 阶段保存。保存后再次按第 2 步 TFTP 启动 initramfs。
5. **写入 NAND**：在 RAM 系统中把 `skyworth_sk-d840n-squashfs-sysupgrade.bin` 上传到 `/tmp`，核对大小和 SHA256，然后执行：

   ```text
   sysupgrade -T /tmp/<image>.bin
   sysupgrade /tmp/<image>.bin
   ```

   本次升级未加 `-n`，保留了配置和 SSH 公钥；如需干净安装可加 `-n`，之后要重新设置 root 密码并重新注入公钥。正式升级时 SSH 可能断开并打印 `ubus call system sysupgrade ... (Connection failed)`；以串口出现 `sysupgrade successful`、设备重启并从 NAND 启动为准。
6. **确认**：U-Boot 重启后应读取 kernel1，OpenONU 从 UBI 启动。之后按下一节启用 PON。

> 这台 U-Boot 的提示符空闲时可能复位；把网络设置、TFTP、FDT 检查和 `bootm` 串成一个 `run` 命令可减少中途超时。热重启后若 U-Boot 的 TFTP 链路异常，真正断电再上电可恢复。

## 安装后的 PON / OAM 配置

PON 默认关闭。将下面占位符换成自己的**授权** LOID 和密码后再执行；不要把真实凭据写入仓库。

```text
uci set pon.main.enabled='1'
uci set pon.main.mode='10gepon_asym'
uci set pon.main.oam_operator='auto'
uci set pon.main.epon_auth_mode='auto'
uci set pon.main.loid='<your-loid>'
uci set pon.main.loid_password='<your-loid-password>'
uci commit pon
reboot
```

本测试的线路模式为 `10gepon_asym`，其它线路请按实际 OLT 模式设置。LOID 为空时，发现可能完成，但认证会报 `loid_not_found`。OAM 认证成功后，还需按运营商互联网 VLAN 创建 `pon.<vid>` 802.1Q 设备，并在其上配置 PPPoE；完整的 UCI 示例、状态检查命令和排错见 [D840N_BRINGUP.md](https://github.com/hexacyano-ghost/OpenONU-CTCC/blob/g7615av5-telecom-oam/package/zte/zte-pon-tools/D840N_BRINGUP.md)。

常用检查：

```text
zte-ponctl status --json
zte-pondctl status --json
ifstatus wan
```

## 文档

以下文档位于工作分支 `g7615av5-telecom-oam`。

- [OAM_G7615AV5.md](https://github.com/hexacyano-ghost/OpenONU-CTCC/blob/g7615av5-telecom-oam/package/zte/zte-pon-tools/OAM_G7615AV5.md) — CTC Ext-OAM 版本 offer 的实现差异、`g_VerCtrl` 表与 UCI 选项。
- [OAM_G7615AV5_VENDOR.md](https://github.com/hexacyano-ghost/OpenONU-CTCC/blob/g7615av5-telecom-oam/package/zte/zte-pon-tools/OAM_G7615AV5_VENDOR.md) — G7615AV5 原厂固件提取、OAM 模块/符号与调试警示。
- [D840N_BRINGUP.md](https://github.com/hexacyano-ghost/OpenONU-CTCC/blob/g7615av5-telecom-oam/package/zte/zte-pon-tools/D840N_BRINGUP.md) — SK-D840N 的刷机、CTC LOID 认证、`pon.<vid>` + PPPoE、调试和未验证范围。

这些文档均已脱敏：不包含真实密码、LOID、宽带账号、设备 MAC/序列号、私钥或完整备份。

## 上游与许可

- 基于 [OpenONU](https://github.com/OpenONU/OpenONU)，沿用其对 OpenWrt、[fxfall/ZWRT](https://github.com/fxfall/ZWRT) 等项目的致谢；完整上游功能与机型清单见 [OpenONU README](https://github.com/OpenONU/OpenONU/blob/main/README.md) / [中文版](https://github.com/OpenONU/OpenONU/blob/main/README.zh-CN.md)。本仓库的 `README.zh-CN.md` 保留上游完整中文说明。
- 本分支已同步到 OpenONU 上游 main `233d68ff`（2026-12-28），构建沿用 OpenONU 的源码构建流程与 GitHub Actions。
- 许可：GPL-2.0；LuCI 等组件按其各自许可，详见 [COPYING](COPYING)、`LICENSES/` 与源文件。

---

## English

**OpenONU-CTCC** is a fork of [OpenONU](https://github.com/OpenONU/OpenONU) that ports and completes the China Telecom **CTC EPON OAM** path for ZTE **ZX279133**-based ONUs, including the ZTE ZXHN G7615AV5, Skyworth SK-D840N and similar devices.

OpenONU mainline already includes a clean-room userspace OAM implementation over `/dev/zte-pon`, covering IEEE 802.3ah discovery/keepalive, CTC Ext-OAM, LOID authentication, Triple Churning and the 2.x/3.0 Get/Set TLVs. However, its CTC version offer and default profile differ from the G7615AV5 China Telecom vendor firmware, which can prevent correct CTC OAM negotiation on some China Telecom OLTs and affect registration, authentication and service establishment. This fork aligns the offer with the vendor tables and adds supporting notes.

Changes on branch `g7615av5-telecom-oam`:

- Advertise the six vendor default CTC Ext-OAM entries (`0xAA, 0x30, 0x21, 0x20, 0x13, 0x01`) instead of only `0x30, 0x21, 0x20`. Optional subsets are selectable with UCI `pon.main.oam_ver_ctrl` (`0..5`, default `0`); vendor values 6/7 are non-CTC and are not exposed.
- Default the OAM profile to `auto`: use CTC when the OLT offers it; otherwise fall back to plain IEEE 802.3ah after 3 seconds.
- Keep the work OAM-only: no GPON/OMCI, DSA, Wi-Fi, NPU-offload or generic datapath changes.

Verified on a Skyworth SK-D840N (2024 board, ZX279133, EPON) against a live China Telecom OLT: CTC Ext-OAM discovery, LOID authentication, `registered=true`/`service_ready=1`, and Internet access through a `pon.<vid>` 802.1Q subinterface with PPPoE, surviving a reboot. The tested binary carried the full six-entry offer and `oam_operator=auto` was set explicitly; the UCI subset control and the new HEAD defaults were not separately re-tested. The G7615AV5 was analysed at the firmware level only, not tested on hardware. Not verified: GPON/OMCI, TR-069, IPTV/voice, IPv6, Triple Churning, enhanced security, other boards/OLTs.

For the verified SK-D840N flash route, see the Chinese section above and [D840N_BRINGUP.md](https://github.com/hexacyano-ghost/OpenONU-CTCC/blob/g7615av5-telecom-oam/package/zte/zte-pon-tools/D840N_BRINGUP.md). In short: back up all NAND, save a persistent U-Boot `bootcmd` for the kernel1 slot, TFTP-boot an initramfs, then run `sysupgrade` and wait for `sysupgrade successful` on the serial console. On the tested 512 MiB board the stock initramfs of that build was OOM-killed because it copied the whole rootfs; the working RAM boot used a repacked initramfs, while the NAND-installed system boots normally.

Full upstream features and device support are documented in the [OpenONU README](https://github.com/OpenONU/OpenONU/blob/main/README.md) and its [Chinese version](https://github.com/OpenONU/OpenONU/blob/main/README.zh-CN.md). Licensed under GPL-2.0; see [COPYING](COPYING).
