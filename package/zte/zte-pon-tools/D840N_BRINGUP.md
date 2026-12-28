# SK-D840N OpenONU bring-up notes

Sanitized notes from bringing up OpenONU on a Skyworth SK-D840N EPON
gateway (ZX279133; 512 MiB RAM; 256 MiB SPI-NAND; UX3361 optics) against
a live China Telecom OLT. Device serial numbers, MAC addresses, subscriber
identifiers, credentials and private network addresses are intentionally
omitted. This is a record of one early-production board and one OLT, not
a general flashing guide.

## Boot and installation

- The stock U-Boot on the tested board selected the kernel0 slot through
  its `zxboot` path. OpenONU was installed in kernel1, so a persistent
  `bootcmd` had to be saved explicitly to read kernel1 and boot its FIT.
  For the image used in this test the command was:

  ```text
  nand read 0x88000000 0x2200000 0x1f80000; bootm 0x880001e0#conf@133
  ```

  The kernel1 slot begins with the ZTE 480-byte slot header, hence the
  FIT starts at slot+0x1e0 and `conf@133` was the matching configuration.
  Verify offsets and FIT configuration for each image; do not copy these
  values blindly to another build.
- Obtain and verify a complete NAND backup, including both firmware
  slots and factory data, before writing flash. During early bring-up an
  automated write after an unchecked `nand read` overwrote the start of
  the `others` partition on the test unit; the original first 128 KiB
  could not be recovered. U-Boot on this board had no `tftpput`, so the
  partitions were read from Linux after boot.
- The initramfs shipped with the tested image copied the whole rootfs
  into a second tmpfs. On the 512 MiB board that copy was OOM-killed and
  `switch_root` continued with a partial rootfs. A rebuilt initramfs that
  runs init directly from the real rootfs avoided the copy; the
  NAND-installed system does not use that initramfs and boots normally.
- A RAM-only custom init path needed early watchdog feeding. The
  NAND-installed system with normal `procd` did not reproduce the reset.
  Treat that as a RAM-initramfs workaround, not a production fix.
- On one warm reboot into the vendor system the RTL8221B LAN PHY reported
  link/duplex errors and did not carry traffic; a full power cycle
  restored it. TFTP on this loader was more reliable with blocksize 1468
  and windowsize 16. These are observations for this board.

### Verified installation route (2024 board)

The 2024-05-25 board reached a stable NAND-installed system through this
route:

1. Break into the stock U-Boot over UART and TFTP-boot an initramfs into
   RAM. The commands used were:

   ```text
   tftpboot 0x88000000 <initramfs.itb>
   fdt addr 0x88000000
   fdt print /configurations/conf@133
   bootm 0x88000000#conf@133
   ```

2. Back up all NAND partitions from the RAM system and verify the copies
   before any flash write. The tested loader has no `tftpput`, so the
   backup used `cat /dev/mtdN` over SSH. On this board mtd9 `ubi` was an
   overlapping view of mtd1+mtd8 and was not backed up separately.
3. Return to U-Boot, save the kernel1 `bootcmd` shown above with
   `saveenv`, then TFTP-boot the initramfs again. Linux in this image has
   no `fw_setenv`. Do this after the backup because `saveenv` writes the
   U-Boot environment to flash.
4. Put the tested D840N `squashfs-sysupgrade.bin` in `/tmp`, verify its
   size and SHA-256, then run `sysupgrade -T` and `sysupgrade`. The
   tested install kept configuration (no `-n`). SSH can report
   `ubus call system sysupgrade ... (Connection failed)` while stage2
   closes it; the serial console printed `sysupgrade successful` and the
   board rebooted into the NAND system.
5. After reboot U-Boot read kernel1 from `0x2200000` and booted the FIT
   at `0x880001e0#conf@133`; the installed system booted from UBI.

The sysupgrade image used for the NAND install was
`openonu-snapshot-r0-6dc3938-zte-zx279133-skyworth_sk-d840n-squashfs-sysupgrade.bin`
(58,409,224 bytes, SHA-256
`d8e06cc54f16ff4388477236685f0d087f71e0984525570badd5f2f60b9acd06`).

The stock initramfs of the tested build (`r0-6dc3938`) could not finish
a RAM boot on this 512 MiB board: its `/init` copied the whole ~189 MiB
rootfs into a second tmpfs, and `cp` was OOM-killed. The working RAM
image was repacked so `/init` ran `/sbin/init` directly and fed the
watchdog before starting procd. Its `/init` body was:

```sh
#!/bin/sh
export INITRAMFS=1
(
  while true; do
    if { exec 3>/dev/watchdog; } 2>/dev/null; then
      while true; do printf 'X' >&3; sleep 5; done
    fi
    sleep 1
  done
) &
exec /sbin/init
```

The repacked cpio also contained static `/dev/null` (1,3),
`/dev/console` (5,1) and `/dev/watchdog` (10,130) nodes. The initrd data
and the crc32/sha1 hash nodes in the FIT were then updated and the FIT
was rebuilt. The lab RAM initramfs also contained an authorized SSH key;
it is not included here. The NAND-installed system boots from UBI and
does not use this `/init`, so it is unaffected by the OOM issue. The
U-Boot prompt could reset after an idle period; network setup, TFTP, FDT
checks and `bootm` were sent as one `run` command.

## CTC OAM

- The working PON mode was `10gepon_asym`. The deployment used
  `pon.main.enabled=1`, `pon.main.mode=10gepon_asym`,
  `pon.main.oam_operator=auto`, `pon.main.epon_auth_mode=auto`, and the
  subscriber's LOID and LOID password. `oam_operator=auto` was set
  explicitly because the installed binary's default profile need not be
  `auto`.
- With an empty LOID, CTC extended discovery could still complete
  (`CTC Ext OAM discovery complete (ver=0x30)`) and then fail with
  `CTC LOID auth FAILURE (reason=1: loid_not_found)`. The real LOID and
  LOID password from the subscriber's existing ONU or the ISP record are
  required before a live OLT will authenticate the ONU.
- With the correct credentials, the logs showed:

  ```text
  EPON MPCP link up (llid_idx=0), awaiting OAM discovery
  CTC Ext OAM discovery complete (ver=0x30)
  CTC LOID auth response sent (loid=<redacted>)
  CTC LOID auth SUCCESS
  ```

- `zte-pondctl status --json` then reported `authentication_status=1`
  (`authenticated`), `channel_available=true`,
  `oam_discovery_complete=true`, `oam_ctc_supported=true` and
  `oam_ctc_version="0x30"`. The driver reported `onu_state=EPON_LINK_UP`,
  `registered=true`, an assigned LLID and `service_ready=1`.
- The tested OLT did not activate Triple Churning or enhanced security:
  `oam_churning_cnt=0`, `enhanced_security_state=0`, `msk_active=false`.
  Those paths were not exercised by this test.

## Internet WAN data path

- After OAM authentication the flow table in the tested build contained
  only the default VLAN 1 base rule. The OLT did not push an Internet
  VLAN rule. The kernel's EPON fallback in
  `target/linux/zte/patches-7.4/420-net-zx279133-pon.patch` supports
  user-configured `pon.<vid>` subinterfaces on the primary LLID, so no
  OAM-flow injection was needed.
- Creating an 802.1q subinterface for the subscriber's Internet VLAN and
  running PPPoE on it worked. One UCI shape follows; all identifiers and
  the VLAN are placeholders to be replaced with the subscriber's values:

  ```text
  config device
      option name 'pon.<vid>'
      option type '8021q'
      option ifname 'pon'
      option vid '<vid>'

  config interface 'wan'
      option device 'pon.<vid>'
      option proto 'pppoe'
      option username '<pppoe-user>'
      option password '<pppoe-password>'
      option mtu '1492'
      option keepalive '10 5'
      option ipv6 '0'
      option auto '1'
  ```

- Commit the network config and reload the network (or reboot). The
  standard `wan` firewall zone must have masquerading enabled and LAN-to-
  WAN forwarding present; the default OpenWrt zone configuration already
  did in this test. `ifup wan` then starts `pppd`.
- Initial dials can fail with a provider "duplicate dialing" message
  while an old PPPoE session for the same subscriber is still active.
  After that session cleared, `pppd` retried and authenticated with CHAP.
  The first dial failure alone is not evidence of a VLAN or OAM problem.
- After a subsequent reboot, OAM authentication and PPPoE came up
  automatically, and the router had a working default route, DNS and
  Internet connectivity. Only the Internet service was tested.

## Debugging notes

- `zte-pond --help` does not show help. In the tested build it ignored
  unknown options and left a daemon running; use `--version` under a
  timeout and inspect `ps` after exploratory commands.
- A running `zte-pond` process is not proof that OAM is working. With
  no PON signal, `channel_available` and `oam_discovery_complete` stay
  false and the OAM message counters remain at zero.
- `pon.main.enabled` is off on a freshly installed image. Enable it,
  commit and reboot before expecting the daemon or the `pon` interface.
- Useful checks over SSH:

  ```text
  ip -d link show pon
  zte-ponctl status --json
  zte-pondctl status --json
  logread | grep -i oam | tail -50
  ifstatus wan
  logread | grep -i pppd | tail -50
  ```

## Not covered

- Only one board, one OLT and one Internet service were tested.
- TR-069, IPTV/other VLANs, voice, IPv6 (disabled on the tested WAN),
  Triple Churning, enhanced security and full OAM MIB/TLV exposure were
  not configured or validated.
- The live test used the full six-entry CTC offer build. The optional UCI
  `oam_ver_ctrl` subset control added by this branch was not separately
  re-validated on this board.

## Keeping notes public

Do not commit subscriber or administrator credentials, LOID or LOID
passwords, PPPoE account/password pairs, device MAC addresses or serial
numbers, SSH keys, full NAND backups or provider configuration dumps.
Use placeholders and search the staged diff before every commit.

## References

- `OAM_G7615AV5.md` — CTC OAM discovery/auth implementation notes.
- `OAM_G7615AV5_VENDOR.md` — vendor-firmware extraction and OAM module map.
- `src/epon_oam.c`, `src/uci_cfg.c`, `files/pon.config` — OAM configuration.
- `target/linux/zte/patches-7.4/420-net-zx279133-pon.patch` — EPON data path
  and user-configured per-VLAN fallback.
