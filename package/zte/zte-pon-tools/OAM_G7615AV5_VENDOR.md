# G7615AV5 CTC OAM vendor-firmware notes

Sanitized firmware-analysis notes used to derive the clean-room CTC OAM
version-offer support described in [OAM_G7615AV5.md](OAM_G7615AV5.md).
They record only what is needed to understand and reproduce the EPON
OAM path. Vendor kernel modules, rootfs images and full firmware dumps
are not included. No subscriber identifiers or credentials are present.

## Source firmware

- Target: ZTE ZXHN G7615AV5, China Telecom UNI V3.0.0P1N2, slot 1.
- Encrypted rootfs: `mtd10_kernel2`, offset 0x5a0000, length 0x2a60000
  (44,433,408 bytes), AES-128-ECB.
- Runtime seed found in the U-Boot dump: `G7615AV5V9.020240310`
  (file offset 0x88943, virtual address 0x9f725943). The key is
  `SHA256(seed)[8:24]` = `70962bb4ba6a305c4af92e1e0d76343e`.
  Taking the first 16 bytes instead of bytes 8..23 yields the wrong key.
- The decrypted JFFS2 is 44,433,408 bytes (SHA-256
  `be3fcb264fbbafc620494e919818e7a1881df011e8d3daf3569cb38216095a64`).
  Unpacking gives 1,683 files. `kmodule/kmodule.img` is a 3,637,248-byte
  SquashFS (SHA-256
  `c3cc95bd1c1add3820bab0b804eb330edf4a98382f1269947f9aa25253671930`)
  containing 44 kernel modules.

## EPON OAM startup

- On the EPON branch, `/etc/rcS.d/S99modules` loads
  `/kmodule/epondrv.ko`, then `/kmodule/oamkernel.ko`, and runs
  `ifconfig oam up`.
- The GPON branch that loads `zte_xgpon.ko`, `zte_gpon.ko`,
  `gpondrv.ko` and runs OMCI is a separate path and is not part of this
  OAM work.
- The vendor modules target the vendor's older kernel and cannot be
  loaded by OpenONU's Linux 7.4. This is why `src/epon_oam.c` implements
  the chain in userspace over `/dev/zte-pon`.

## Relevant modules and tools

| Component | Size | Role/evidence |
|---|---:|---|
| `kmodule_squashfs/oamkernel.ko` | 35,504 B | Main OAM kernel module. Exports the state machine, PDU send/receive and response helpers, local/remote discovery TLVs, OAM PDU header/padding helpers, and CTC extension/churning entry points. Registers `/dev/oamkernel_m` and creates `/proc/oam`. |
| `kmodule_squashfs/epondrv.ko` | 52,584 B | EPON driver; includes `epondrvGetOamStatAdapter` and imports `zte_api_ep_get_oamstat`. |
| `kmodule_squashfs/netdriver.ko` | 38,960 B | Exports `oam_receive`, the receive hook imported by `oamkernel.ko`. |
| `kmodule_squashfs/plat_132.ko` | 633,344 B | Exports `oam_tx` and `g_pon_work_mode`. |
| `kmodule_squashfs/zte_xeaspon.ko` | 165,248 B | Exports `zte_api_ep_get_mac` and `zte_api_ep_set_churning_key` for the `ponmode=128` branch. |
| `kmodule_squashfs/zte_xespon.ko` | 167,344 B | Same interfaces for the `ponmode=256` branch. |
| `rootfs_jffs2/bin/oamtest` | 5,056 B | Userspace OAM test tool using AppComm events (`EV_EPONOAM_*`, including DIYFRAME, SETOUI, SETRES, SET_QOS). |
| `rootfs_jffs2/bin/exoam_knl_v1` | 373,168 B | Extended OAM tool with many `OAM_*_Get/Set/Exec` commands (FastLeave, QoS, multicast, SN, capabilities, etc.). |

`oamkernel.ko` SHA-256:
`f50e93e5e08907f3df54a733cd40e1e1dab5d77bda599013969d8246cd577dc4`.

Key exported symbols found in `oamkernel.ko` include:

```text
oam_state_machine, oam_pdu_process, oam_pdu_receive, oam_receive_hook
OAMKernel_Send_Msg, OAMKernel_Get_LLIDMac, oam_fault_state
oam_local_info_tlv, oam_remote_info_tlv
OamPduHdrEncodeKnl, OamPduPaddingKnl, oamknl_pdu_response
epon_ctc_header, OAM_Kernel_Config_ChurningKey
epon_req_new_key, epon_ctc_churning, epon_exoam_verion
```

## OAM offer-version logic

The vendor `oamkernel.ko` selects one of its CTC version-offer lists in
`set_exoam_version()` using `g_VerCtrl`; default 0 advertises the full
`AA 30 21 20 13 01` list. The clean-room change in this branch adds those
tables and exposes the subset through UCI. See
[OAM_G7615AV5.md](OAM_G7615AV5.md) for the complete table, TLV layout
and code-change list.

## Bring-up caveats worth remembering

- Starting `zte-pond` is not proof that OAM works. With no live PON
  signal, `channel_available` and `oam_discovery_complete` remain false
  and the OAM message counters stay at zero.
- An empty LOID can still let CTC extended discovery complete; the next
  stage fails with `loid_not_found`. Use the subscriber's real LOID and
  password from authorized records, never a factory candidate.
- Do not assume that every board reset is caused by the OAM daemon. On
  the G7615AV5 test rootfs, a complete rootfs without `zte-pond` running
  also reset silently after several minutes; that reset was not resolved
  before the test unit was lost.
- One G7615AV5 test unit was rendered unrecoverable by erasing its
  bootloader region before a verified external recovery path was
  available. Make and verify a full backup first.
- Keep this branch OAM-only. GPON/OMCI, DSA, Wi-Fi and NPU-offload
  changes are separate work and were not part of this change.

## Not included

Vendor binaries, firmware images, decrypted rootfs trees, full lab logs
and subscriber configuration dumps are intentionally not stored here.
This note only keeps the minimal analysis needed to reproduce and
understand the clean-room OAM implementation.

## See also

- [OAM_G7615AV5.md](OAM_G7615AV5.md) — implemented CTC offer changes.
- [D840N_BRINGUP.md](D840N_BRINGUP.md) — later live EPON OAM and
  VLAN/PPPoE bring-up on a different ZX279133 board.
