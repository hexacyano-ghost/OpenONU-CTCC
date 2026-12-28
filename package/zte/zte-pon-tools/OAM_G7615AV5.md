# G7615AV5 telecom OAM port notes

Branch: `g7615av5-telecom-oam` (originally based on main e885d84; reapplied to main 7e9b2b3 on 2026-12-25; merged upstream main 233d68ff on 2026-12-29).

This branch is intentionally OAM-only.  It does not touch GPON/OMCI, DSA,
Wi-Fi, NPU offload, or the generic zte-pond datapath.

## Source

- Device: ZTE ZXHN G7615AV5, China Telecom UNI V3.0.0P1N2 (slot 1).
- Decrypted rootfs: `mtd10_kernel2` offset 0x5a0000, AES-128-ECB with
  `key = SHA256("G7615AV5V9.020240310")[8:24]`
  (`70962bb4ba6a305c4af92e1e0d76343e`).
- `kmoduletmp/kmodule.img` (SquashFS) contains the kernel OAM modules;
  `etc/rcS.d/S99modules` loads `epondrv.ko`, `oamkernel.ko` and runs
  `ifconfig oam up` in the EPON branch.
- `oamkernel.ko` has `oam_state_machine`, `oam_pdu_process`, `oam_pdu_receive`,
  `oam_local_info_tlv`, `oam_remote_info_tlv`, `epon_ctc_churning`,
  `epon_exoam_verion` and `set_exoam_version`.

## What was already in main

`package/zte/zte-pon-tools/src/epon_oam.c` is the clean-room userspace
implementation of the OEM OAM chain over `/dev/zte-pon` (the vendor 5.4.196
module cannot be loaded by OpenONU's 7.4 kernel). It already covers IEEE
802.3ah discovery/keepalive, CTC Ext OAM discovery, LOID auth, Triple
Churning and the 2.x/3.0 Get/Set TLVs.

## Gap found against the G7615AV5 UNI dump

`oamkernel.ko`'s `set_exoam_version()` selects one of eight CTC-version
advertisement lists with `g_VerCtrl`. Its factory default is 0, whose
`Send To Olt Version` list is:

```text
0xAA, 0x30, 0x21, 0x20, 0x13, 0x01
```

The baseline advertised only `0x30, 0x21, 0x20`, which drops the mandatory
0x20/0x13/0x01 legacy entries and the 0xAA/0x30/0x21 controlled entries.
The OEM tables for `g_VerCtrl` 0..5 are (0x20/0x13/0x01 are always kept):

```text
0: AA 30 21 20 13 01
1:    30 21 20 13 01
2: AA    21 20 13 01
3:       21 20 13 01
4: AA       20 13 01
5:          20 13 01
```

OEM values 6/7 use C2/C1 (a non-CTC Unicom advertisement); this CTC branch
deliberately does not expose them.

## Changes

- `src/epon_oam.c`: add the OEM CTC version-offer table (sets 0..5) and emit
  the selected list in the 0xfe Ext-OAM discovery offer TLV.  The TLV length
  is now computed (7 + 4*nver), so at default it is 31 (six versions) rather
  than 19 (three versions).
- `src/zte_pond.h`: add `uint8_t oam_ver_ctrl` to `struct zte_uci_cfg`.
- `src/uci_cfg.c`: parse `oam_ver_ctrl` / `g_VerCtrl` / `ver_ctrl` (0..5),
  default 0.  Other values are ignored rather than silently enabling an
  unsupported advertisement set.
- `files/pon.config`: document the default `option oam_ver_ctrl '0'`.

## Check

- `git diff --check` clean.
- `epon_oam.c` and `uci_cfg.c` compile to AArch64 objects with Zig's
  `aarch64-linux-musl` target (temporary linux/zte_pon.h reconstructed from
  the in-tree 420-net-zx279133-pon.patch UAPI hunk).
- No hardware flash test is performed by this branch change.


## China Telecom default link selection

The default EPON OAM profile is now `auto` (`uci_cfg.c` default and `files/pon.config`).  During CTC extended discovery the OLT sends the 0xfe offer carrying the CTC OUI.  `epon_oam.c` replies with the full OEM offer list (AA 30 21 20 13 01 at `oam_ver_ctrl=0`), records the confirmed CTC version (`oam_ctc_supported` / `oam_ctc_version`) and continues the LOID/churning/Get/Set chain.  If no CTC offer arrives, the existing 3 s `ieee_fallback` path completes plain IEEE 802.3ah discovery, so non-CTC IEEE OLTs still work.  `ctc` remains selectable explicitly; `cmcc`/`cucc` are UI values only and currently share this non-IEEE path.

The kernel side of the chain is the ZX279133 PON driver (`/dev/zte-pon`): OAM 0x8809 frames are trapped to the PFD and sent on the dedicated Q8 queue; churning is programmed via `ZTE_PON_IOC_SET_EPON_CHURNING` and MPCP registration state comes from `ZTE_PON_IOC_GET_EPON_INFO`.  The user-space engine is `epon_oam.c`; `main.c` feeds it from the /dev/zte-pon poll loop for EPON/10G-EPON modes; `uci_cfg.c`, `zte_pond.h` and `files/pon.config` expose the operator settings; `omci_flow.c` exports the OAM status JSON used by the LuCI page.

## Related notes

- [OAM_G7615AV5_VENDOR.md](OAM_G7615AV5_VENDOR.md) — vendor firmware extraction, OAM module map and bring-up caveats.
- [D840N_BRINGUP.md](D840N_BRINGUP.md) — live SK-D840N CTC OAM and EPON VLAN/PPPoE bring-up.
