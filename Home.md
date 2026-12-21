# open-tx-isp

Open reimplementation of Ingenic's closed TX-ISP kernel driver (`tx-isp-<soc>.ko`) for T10, T20, T21, T23, T30, T31, T40 and T41: same ioctl and `libimp` ABI and register sequencing as the vendor driver, with checked inputs, clean unload/reload and smaller modules. It works with the vendor `libimp.so` and with [OpenIMP](https://github.com/Lu-Fi/openimp); open stack = open-tx-isp + OpenIMP.

The documentation for the whole stack lives in the **[OpenIMP wiki](https://github.com/Lu-Fi/openimp/wiki)**; this wiki is the driver entry point.

**Website: https://lu-fi.github.io/openimp/**: status per SoC, the feature matrix, and the light-box protocols (open stack vs vendor stack per camera, with the trend over time).

## Status: RC3 released (2026-11-07)

- **RC3 `v2026.11.07-rc3`** (paired with the OpenIMP tag of the same name): RC3 gate green on T10, T20, T21, T23, T30, T31, T40, T41 (T32/T33 joined the Release 1 gate on 2026-11-25). Release note: [GitHub release](https://github.com/Lu-Fi/openimp/releases/tag/v2026.11.07-rc3); driver changes in the [Changelog](Changelog).
- Driver highlights since RC2: T30 on the lab camera (bypass graph RAW writer, tuning fixes); T40 AE target/metering from the hardware statistics, night antiflicker per bank, AWB bank refresh on day/night, sensor-gain trade; T23 per-interrupt AWB luminance threshold; T10/T20/T21/T31 reviews (smaller modules, no idle IRQ threads, safer bin reload).
- **After RC3 (`next`, 2026-12-21, not released):** T40 AF statistics block set up from the tuning bank like stock (#1212), T40 BCSH re-init and GSM / VIC fixes (#1462, #1565, #1605), T10 / T20 / T31 build and run on Linux 7.x (#1616, #1589), T41 AWB diag off by default (#1483), T20 / T23 / T40 / T41 vendor-equal fixes and dead-code removal (#539). Details: [Changelog](Changelog).
- **After RC3 (`next`, 2026-12-13, not released):** T41 RAW row control (`IMP_ISP_RAW_RowControl`, control 0x80000a9, #1385) with a bounded stop wait, T41 dead lifted g_ctrl removed (#1410), T23 core device gap like the vendor (#1411), T40 ADR helpers vendor-equal (#1392), driver de-lift batches. Details: [Changelog](Changelog).
- **After RC3 (`next`, 2026-12-06, not released):** T31 / T21 tuning parameter id range checks are unsigned like the vendor module (security fix, #1201), T41 / T23 IVDC direct mode follow-ups with the matching OpenIMP changes, driver de-lift batches for T23, T40 and T41 (bit-exact). Details: [Changelog](Changelog).
- **After RC3 (`next`, 2026-11-27, not released):** T32 / T33 in the Release 1 gate (PRJ007 and T33L modules run the open stack), T23 `/proc/jz/isp/isp-ivdc` and IVDC fixes, T32 / T33 SDK 2.1.0 alignments (online-LDC reset, stream-on wait, gc4653 sensor port), frame-drop-once requests; see [Changelog](Changelog).
- **After RC3 (`next`, 2026-11-22, not released):** T23 IVDC direct mode (`direct_mode=1`) and the H+V flip fix, T33 custom AE / AWB libraries (beyond vendor), T32 / T33 flip and IVDC locking; see [Changelog](Changelog).
- **Earlier after RC3 (`next`, 2026-11-21):** T31 `Tiziano_adr_fpga` and the fixed-point helpers bit-exact to the vendor (binary oracles, #563 #710), T30 `simple_3a=0` runs the vendor AWB graph (#620, QEMU), T32 SetFaceAe / mirror-flip / top-control fixes (QEMU), T32 / T33 sensor registers and T33 sharpness device-checked on the T33L (#707 #709), T30 core crop (#695); see the [Changelog](Changelog). Earlier (2026-11-16): T33 wiring groups 14-17 device-checked on the T33L module, proof counts corrected by the audit (#643), T10 / T20 firmware fixes (#621 #624 #627) and the per-function T10 oracle; see the [Changelog](Changelog). Earlier (2026-11-15): T30 fixes from the T30X lab runs (compact AE out of the hard IRQ, recovery AWB, lifted-code pointer scaling, debug proc nodes, the module at `-Os`: about 343 KB loaded instead of about 628 KB, a sensor module that is in use is pinned), T40 AE on the statistics interrupt with the vendor loop delay and continuous analog gain, T10/T20 stream-off and buffer-list fixes, the T32/T33 driver port merged and the first T33 frames on silicon (T33L module; 308 of 409 T33-only functions proven by the binary oracle against the vendor module; in development, not a gate), a binary oracle for the hand-written T31 tuning code (#532, #533), the T10/T20 firmware de-lift with identical machine code (#539; paused 2026-11-15 at T10 1052 of 1202 functions), T33 wiring on the vendor state (208 of 308 proven functions wired, 62 unreachable) and the T33 ISP stop retry, T40 `GetAwbAttr` colour temperature. See the [Changelog](Changelog) and [Beyond the Vendor](Beyond-the-Vendor).
- **RC2 `v2026.10.25-rc2`** (previous): T41 complete against the feature matrix, T40 usable end to end on the open driver, T31 MXU2 AWB statistics.
- Device status per SoC: [Per-SoC Status](https://github.com/Lu-Fi/openimp/wiki/Per-SoC-Status).

## Status of RC1 (v2026.10.11-rc1, 2026-10-11; history)

This section and the next three are the state at RC1 and are kept for history; RC2 and RC3 above supersede them (T30, T40 and T41 are gate SoCs of RC3).

Release candidate 1: open-tx-isp `6e464ac7` (tag commit `191be6c5`, driver plus RC1 documentation), paired with OpenIMP agg-35 `687a68e4`. Release page: [v2026.10.11-rc1](https://github.com/Lu-Fi/open-tx-isp/releases/tag/v2026.10.11-rc1).

Soak evidence: the agg-35 pair ran on 10 cameras from 2026-10-10 18:04 to 2026-10-11 08:00 (about 14 h) with 0 kernel oopses, 0 unexplained reboots and 0 application restarts.

| SoC | RC1 status of the driver |
|---|---|
| T10 | **Release.** Fully open; day/night, reload and boot guard verified. `isp-m0` reports the gain step the AE really reaches (142 instead of 144 on the tested sensor). Front-crop window kept until a downscaled channel opens. |
| T20 | **Release.** Fully open; 10x stop/start and module reload without an oops, `rmmod` during streaming refused. `isp-m0` reports the reachable analog gain cap (day/night needs it). Same front-crop behaviour as T10. |
| T21 | **Release.** Fully open; AE/ADR/defog/AWB lifted from the vendor module; brightness acts and sepia works (beyond vendor). |
| T23 | **Release.** Fully open (native Helix encoder in OpenIMP). Front-crop hang fixed, AF statistics on by default, MSCA scratch buffer, vendor AE default; rare Helix errno 5 provisionally closed (0 errors in 6 days). No real WDR. |
| T30 | **Experimental.** Builds against a real T30 kernel; no T30 camera in the lab (host/build evidence only). |
| T31 | **Release**, reference SoC. Front crop effective and guarded; WDR statistics ring fix. |
| T40 | **Experimental.** First device run on 2026-10-10 (vendor kernel driver side by side with OpenIMP); see the OpenIMP wiki. |
| T41 | **Experimental.** Fully open from a flashed image; driver controls frame drop, sensor register, WDR enable and AF weight device-tested; MSCA channel-1 latch is opt-in. |

## What RC1 changes in the driver

- **Front crop** (`IMP_ISP_Tuning_SetFrontCrop`): T31 refuses a window smaller than a running channel's scaler output with -EINVAL (the MSCA cannot upscale; such a window used to stall every output and reboot the camera), drops a crop that a larger main stream cannot fit, and the crop is now effective on both streams (device-tested in daylight). T23: crop off restores the full sensor window and the pipeline no longer hangs after a crop change. T20/T10: a window is kept while no downscaled channel is open and applied at stream on. The window is released with the ISP session. Module parameter `fcrop_upscale_pct` (T23, T31, default 0); its existence under `/sys/module/tx_isp_t23|t31/parameters/` tells an application that the safe path is present.
- **T31 WDR statistics ring:** persistent across STREAMOFF, its DMA engine is disabled before the free and the IRQ window is closed (100 stop/start cycles and 20 module reloads without anomaly).
- **T20/T10 gain cap:** `/proc/jz/isp/isp-m0` "MAX SENSOR analog gain" reports the value the AE reaches (smaller of sensor maximum and the `SetMaxAgain` ceiling, rounded to the sensor's gain step), so a day/night rule that waits for the cap works.
- **T41 opt-ins (experimental):** `t41_msca_cfg_update=2` together with `t41_msca_stop_disable=1` latches the MSCA output geometry correctly for a channel 1 up to 768x432; larger sub-streams started mid-stream can hang the SoC, so they stay opt-in and off. See [Module Parameters](Module-Parameters).
- **Robustness:** reload/stop cycles without an oops on all release SoCs, checked inputs, sensor module pinned while the ISP is open, QBUF buffers outside the rmem window rejected.

## After RC1 (history; released in RC2)

At that time `next` had moved past RC1 (agg-36 to agg-38): AWB statistics with a freshness check (T23/T31/T41), T41 ISP tuning controls and reload fixes, a crop-upscale cap for T23/T31, smaller modules and quieter kernel logs. Build and host tests only, no soak yet; device results are marked in the [Changelog](Changelog). Then still in progress and not in `next`: the open T40 driver on the T40XP/sc830ai board (released since RC2).

## Known issues (RC1; history)

State at RC1. Since then T40 has H.265 and a working CBR, and T41 is a gate SoC (RC3); current limitations: [RC3 release note](https://github.com/Lu-Fi/openimp/blob/next/docs/releases/RC3.md).

- T41 channel 1 (sub-stream) colour at night differed from channel 0; T41 was experimental then.
- T31: one black picture of about 80 s seen once during a day/night probe; not understood yet.
- T23: day/night flapping at dusk; the day/night decision is made by the application, the driver reports sensor values. The same holds for day/night in a poorly lit location.
- T40: CBR delivered only about 20 % of the target rate and H.265 was not supported yet (OpenIMP side; both fixed since RC2).

## Links

- [OpenIMP wiki](https://github.com/Lu-Fi/openimp/wiki): [Home](https://github.com/Lu-Fi/openimp/wiki), [Per-SoC Status](https://github.com/Lu-Fi/openimp/wiki/Per-SoC-Status), [Feature Matrix](https://github.com/Lu-Fi/openimp/wiki/Feature-Matrix), [Changelog](https://github.com/Lu-Fi/openimp/wiki/Changelog), [Release Scheme](https://github.com/Lu-Fi/openimp/wiki/Release-Scheme)
- Also: [Supported SoCs and sensors](https://github.com/Lu-Fi/openimp/wiki/Supported-SoCs-and-Sensors), [Architecture](https://github.com/Lu-Fi/openimp/wiki/Architecture), [Memory (rmem / ispmem)](https://github.com/Lu-Fi/openimp/wiki/Memory), [Troubleshooting](https://github.com/Lu-Fi/openimp/wiki/Troubleshooting)
- Release notes of the driver: [CHANGELOG.md at the RC3 tag](https://github.com/Lu-Fi/open-tx-isp/blob/v2026.11.07-rc3/CHANGELOG.md), RC3 release note [docs/releases/RC3.md](https://github.com/Lu-Fi/openimp/blob/next/docs/releases/RC3.md); feature matrix: https://lu-fi.github.io/openimp/feature-matrix.html (source [FEATURE_MATRIX.md on next](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md)); RC1 state: [CHANGELOG.md at the RC1 tag](https://github.com/Lu-Fi/open-tx-isp/blob/v2026.10.11-rc1/CHANGELOG.md)

Report driver problems at https://github.com/Lu-Fi/open-tx-isp/issues (what to include: [Troubleshooting](https://github.com/Lu-Fi/openimp/wiki/Troubleshooting#reporting-a-problem)).

## Testing

- **QEMU first:** every driver change and every new device test case runs in QEMU of its SoC before it goes to a camera; QEMU proves loading, reload, oops freedom and that frames keep flowing, the camera proves the picture. Test module swaps on a camera use `insmod` of the test module at run time with the stock module restored afterwards (no flash).
- **Device test app:** one app per SoC (`openimp-apitest`, `--list`, `--json FILE`) exercises every vendor API function against the driver; usage and evidence levels: [OpenIMP wiki Testing](https://github.com/Lu-Fi/openimp/wiki/Testing).

## Testing without a camera

The `ingenic-txx` branch of [gtxaspec/qemu](https://github.com/gtxaspec/qemu) boots the camera images of T10 to T41 (`-M ingenic-<soc>`); modules load and reload, the streamer starts, the AVPU encoder runs on the host CPU. The ISP is a register-file model with synthetic frames, so it is a crash bench (oops, hang, reload), not a picture bench. It found the T40 `rmmod` oops, the T40 ISR slot-index crash and the pending-interrupt storm on reload. See `docs/QEMU_TESTING.md` in the repository.

[OIMP Plus](OIMP-Plus) names the beyond-vendor 3A switches (`oimp_ae_plus`, `oimp_awb_plus`).
