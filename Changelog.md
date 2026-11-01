# Changelog (driver)

Condensed driver-side changelog of `next` after RC1 (v2026.10.11-rc1); RC2 (v2026.10.25-rc2) is tagged, RC3 is in progress. The full stack log is on the [OpenIMP wiki Changelog](https://github.com/Lu-Fi/openimp/wiki/Changelog). Entries of 2026-10-24 and earlier are in the RC2 tag; the 2026-10-25 section starts with RC2 and lists what was merged around and after it (the RC2 release note says what the tag contains); sections of 2026-10-26 and later are in `next` and **not released**; build, module-build and host tests only, no soak yet. "Device-tested" means run on a camera on its topic branch.

## 2026-11-01: state of `next` (not released)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues.

- **Closed with camera proof:** driver hardening (issues 158, 160, 161, 164, 165, 166); the `/dev/tisp` parameter node exists only with `TX_ISP_T40_TISP_PAR=y`. T40 image agg63: apitest all areas PASS 279, 6 of 6 reload cycles of our module clean, dark IR scene stable. T23 PASS 68, T41 PASS 44 / FAIL 0 (17 N/A), T10/T20/T21 127/0, 127/0, 133/0. Issue 104: the T31L boots Linux 7.2.11 with the IRQ balance fix. Issue 2 (AE limit cycle) closed. Issue 173 closed: the T40 AWB algorithm close indexed an absolute address instead of the AWB enable array (kernel oops at `DisableSensor`); camera proof: apitest PASS 285 / FAIL 0 with the algorithm callbacks on, 6 of 6 reload cycles, 0 oopses.
- **Open:** issue 171 (T41 module routes for ISP controls, branch not merged); issue 65 (T40 custom AE/AWB algorithm callbacks stay off by default until the test case runs on a camera); issues 84, 94, 108 (RC3 blockers: light box, unexplained resets). A fleet image needs the next modules (T23 ISP OSD pictures).
- **Reset diagnostics:** summary on the OpenIMP wiki page [Reset Diagnostics](https://github.com/Lu-Fi/openimp/wiki/Reset-Diagnostics) (RTC record on the T31, reset-PC sled on the T23, SD ring log).

## 2026-10-31, late evening: T40 CPU vendor-like, lost-argument sites done (`next`, not released)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues. Device proof: T40XP test camera, image agg60: apitest all areas plus 28 cases PASS 270 / FAIL 0, 0 oopses, 0 `unresolved jalr`; the call counters of the former lost-argument sites stay 0; raw ioctl probe ok.

- **Lost arguments (issue 140):** all batches are in, including 19 sensor/WDR ioctl sites and 2 AE sites; clean on the camera.
- **CPU (issues 133, 149):** the ISP is vendor-like on the T40 (busy 1.6 % against 1.4 %); `t40_dqbuf_wait_ms` stays at its default 0.
- **T31X (issues 92, 93):** `isp_memopt=1` (the driver default) ran 5 days plus a 10 min check without errors; the AE-zone stack fix has its long-term evidence.
- **Resets (issues 94, 108, open):** the last panic record is kept in the RTC scratch register, which survives a reset (proven on the T31L and the T31X); the T23 has no store that survives a reset; DRAM pstore does not work; the kernel symbol table must match the module ABI. SD-card autoupdate recovery of a boot-looping camera is proven. Issue 88 (not reproducible) and issue 96 (full tmpfs of a test tool) are closed.

## 2026-10-31, evening: T40 bundle verified on the camera (`next`, not released)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues. Device proof: T40XP test camera, module 176f0f5b, apitest all areas plus 28 cases PASS 270 / FAIL 0, 0 oopses, 0 `unresolved jalr` (previous image: 268 / 2).

- **Stale frame after a pause (issue 168):** STREAMOFF now runs `__vb2_queue_cancel`, FREE_BUFFER and clears the MSCA FIFO. A/B with the old user-space library: previous bundle fails 6/6, this one passes 49/0.
- **User gamma curve (issue 167):** camera-proven: the soft-writer set path changes the picture (luma 156 against 64 at 250 ms).
- **Clean on the camera, effect not measured:** `/dev/tisp` parameter handlers (issue 139), anchor sweep and jalr batches 1 and 2 (issue 140: 7 class-A sites fixed, 58 left and classified), `t40_dqbuf_wait_ms` (issue 149, default 0), the CPU branch of issue 133 (merged, CPU effect not measured yet).
- **rmmod (QEMU only, 10 of 10 reload cycles):** fix for two work items. Unloading only the stock module is dangerous; the open module reloads cleanly since 2026-10-24.
- **Reboot diagnostics (issues 94, 108):** DRAM pstore proved useless on a T31L (the pattern is lost on reset); the diagnostic uses RTCSAR, which survives a reset (proven on the T31L); the second variant is pending on the T31L and a T23.

## 2026-10-31: T40 bundle (`next`, not released)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues. Device proof: T40XP test camera, test module swapped in at run time, apitest all areas plus 28 cases PASS 262 / FAIL 8, 0 oopses, real sensor frames. Items marked QEMU were not run on a camera.

- **Core in slot 0:** the channel slot loops treat slot 0 as the core (the oops at AddSensor/MDNS of the previous bundle is gone); frame-channel mapping from `slot+112` instead of the OEM pipeline word.
- **Ioctl dispatch (issue 145):** scaled request constants, link setup, tuning ioctl and the frame-channel QUERYBUF/QBUF/SET_BANKS handlers re-translated from the OEM. **GetSensorAttr (issue 147):** fps and size from the core copy of the sensor video block (3840x2160, fps 20).
- **SDNS/DPC refresh and `SetModule_Ratio(sinter)` (issue 154), `SetAwbAttr` (issue 156):** OEM offsets; the kernel hang is fixed.
- **`/dev/tisp` (issues 155, 157, QEMU):** one parameter block per open file, ioctls serialised, format strings with their arguments; only the reviewed setters (BLC, GIB) write parameters (issue 139, not behaviour-checked on a camera).
- **Anchor sweep (issue 140):** DMSC/MDNS/YDNS/YSP/SDNS, LCE/WDR/ADR/AF, BCSH/CCM refresh and the VIC snapshot buffer use the OEM objects instead of `&sclk_name` offsets (device run clean, effects not measured separately).
- **Parameter `t40_dqbuf_wait_ms` (issue 149 part 2):** optional blocking frame-channel DQBUF, default 0 (off); not measured on a camera.
- **T41 (issue 134, QEMU):** sensor register access from user space under the quiesce mutex.
- **Open on the T40 at that point, closed in the evening bundle above:** `SetGammaAttr` without picture effect (issue 167), stale frame after a pause (issue 168), `SetScalerLv` channel 1 (issue 169, test fix).

## 2026-10-27: RC3 issue fixes (`next`, not released)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues. Each fix was run in QEMU of its SoC and on a camera of that SoC with the test module swapped in at run time (stock module restored).

- **T41 AE tuning API (issue 90):** `GetAeStatistics` answers from what the vendor AE computed for the last frame (256-bin histogram, 5-bin histogram over the histThresh limits, 15x15 zone Y); `SetStatisConfig` histThresh sets the vendor AE limits; `Set/GetFaceAe` (24 bytes) and `Set/GetAeExpList` (324 bytes) store and read back; the face AE meters the ROI-window statistics, copied per frame (parameter `t41_ae_roi_stats`, default 1). Needs `t41_vendor_ae=1` (default). Beyond stock: invalid enable/mode values and an enabled empty face window are refused; GET returns the last accepted request.
- **T23 ISP-drawn OSD (issue 127):** the stored OSD pictures are now written into the MSCA at the frame-done interrupt, so `SetOsdRgnAttr`/`ShowOsdRgn` appear in the picture. Hidden pictures really go off (stock keeps their enable bit). Parameter `isp_osd` (default 1), counters `osd_commits`, `osd_busy_skips`.
- **T23 ISP-drawn OSD, odd width (beyond stock):** `SetOSDBlock` (0x08000182) with enable = 1 and an odd picture width returns `-EINVAL` before anything is stored; the stock handler takes it, and an odd width written into the MSCA stops the T23 ISP (frames stop in the QEMU model). With the guard the call fails, the block stays disabled and the frames keep flowing.
- **T40 BCSH user tables (issue 83):** CSC gamut 4 (user tables) and the user CCM copy the whole tables into both WDR halves; the stock module copies only the first word of each, so the rest stayed from the previous gamut or the bank. Parameter `bcsh_user_full` (default 1, `0` = stock behaviour). Host-tested, not yet on a camera.
- **T40 ISP event thread** sleeps until an event is queued (issue 81): 50 -> 1 wake-ups per second in the QEMU model, no more D state in the load average. The remaining `.bss`-offset inline assembly of the lifted T40 code now addresses the objects the stock module uses (issue 86; host tests identical).
- **T23 AutoZoom:** `GetAutoZoom` is served (was -EINVAL); crop off now shows the whole sensor picture instead of its top-left corner.
- **T20 manual integration time (issue 128):** `SetIntegrationTime(MANUAL)` and `SetExpr(MANUAL)` now take effect (the compact AE takes the table time while the manual flag is set and only allocates the gain). **T20 `GetGamma` (issue 121)** reports the linear gamma calibration table in use instead of 129 zeros.
- **T31/T23 custom mode (issues 117, 122):** `SetISPCustomMode(DISABLE)` without a custom bin is a no-op returning 0 (ENABLE without a bank still fails); T23 `GetISPCustomMode` reports 0 instead of 0xffffffff.
- **T31 WDR output mode getter (issue 118):** returns the default mode 0 on a linear sensor (stock only logs). **T31 sensor register access (issue 113):** `Get/SetSensorRegister` now reach the sensor (the chip id read 0x0404 instead of 0xcb3a before).
- **T21 integration time and WaitFrame (issue 110):** `GetIntegrationTime` reports mode, current time and ceiling; `SetIntegrationTime(MANUAL/AUTO)` fix the exposure (works with the stock library as well); `WaitFrame` waits for the next frame and returns the 64-bit frame count (control 0x08000162).
- **T41 (issues 114, 115, 116):** a fixed or user gamma curve now reaches the gamma LUT; `SetISPBypass` ioctl is served (value 0 is a no-op, bypass 1 before `AddSensor` returns 0 but does not change the picture yet: open gap); `SetDefaultBinPath` ioctl is served (the given file is loaded instead of `/etc/sensor/<sensor>-t41.bin`).
- **T40 BCSH day/night host test** builds again against the C chain (issue 87).

## 2026-10-26: T40 AE API and release-gate oopses, T41 ISP OSD, plain-C T40 chains, T32 (`next`, not released)

- **T40 AE tuning API on the frame AE:** `GetAeStatistics` with the OEM arithmetic (256 bins, 5-bin histogram, 15x15 zones; before a single count), `AeTargetComp` with the OEM factor and enable semantics, `GetAeExprInfo` in the 220-byte layout (the old 232-byte reply overran the caller), `SetAeExprInfo` freeze/manual/minimum gain, `AeWeight`, HLC/BLC, `FaceAe`, `AeSpeed`, and antiflicker reaching the AE (integration time in whole half mains periods; `t40_ae_af_enable=0` switches it off). Diagnostic parameter `t40_ae_api` (read-only).
- **T40 release-gate oopses fixed:** `Awb_Get/SetRgbCoefft`, `GetAfStatistics` and `GetAFMetricesInfo` (AF block and DMA ring now run, clean C in `tx_isp_t40_af.h`); `SetSensorFPS` with the current rate returns 0.
- **T41 ISP-drawn OSD:** OSD attribute and block controls (0x080000a1/a2) in clean C; pinum checked, out-of-range pictures refused with -ERANGE, hidden pictures cleared; drawn into output 0 only (as the vendor).
- **T40 plain C instead of the literal mips2c chains:** defog (three flaws of the OEM fixed behind the parameters `t40_defog_dn_cache_reset`, `t40_defog_trans_reset_all`, `t40_defog_motion_var`, default 1, 0 = OEM-exact), ADR (`adr_forced_blocked`, diagnostic), CDNS, BCSH; two lifted functions no longer write fixed `.bss` offsets (saturation stayed low for 20-60 s after a load). Verified bit-exact against the literal chains on the host (31 real plus random tuning bins), QEMU reload x5 and a T40 camera (picture equal).
- **T40 unused lifted OEM AE removed** (it only ran with `t40_oem_ae=1` and oopsed): module 1375932 to 1312024 bytes; `t40_oem_ae` is gone. **T40 exit hardening:** `rmmod` stops the ISP statistics DMA before freeing its buffers (beyond the OEM).
- **T40 defog better than the OEM:** caches follow day/night and strength, motion weighting from the real window variance.
- **T32 (new driver, QEMU only, no camera):** skeleton, frame path, VIC and MIPI CSI values from the sensor attributes, sensor frame rate, frame channels 1 and 2, stream-on register list.

## 2026-10-25: RC2 (`v2026.10.25-rc2`, open-tx-isp `e4c2b1da`) and post-RC2 changes

- **RC2** (code `1bf4549d` plus documentation, 636 commits since RC1; fleet of 19 cameras, overnight T40/T41 soak clean). Changed defaults and known limitations: see [Home](Home) and the [OpenIMP wiki Release Scheme](https://github.com/Lu-Fi/openimp/wiki/Release-Scheme).
- **T40 colour after night to day:** the sc830ai night bank bypasses AWB1; re-enabling it left the day picture nearly grey in about half of the switches. `t40_dn_keep_awb1` (default 1) keeps AWB1 at the day state.
- **T40 DMSC:** `t40_dmsc_day_follow` defaults to 1 (the DMSC chain runs in day as on the vendor stack, edge energy +17 %); 8-bit table interpolation rounds like the OEM (all lifted callers were one step low); `SetISPRunningMode` returns 0 after a successful switch (a false "failed rc=1" was logged); AE/AWB keep running with a sub-stream-only consumer.
- **T40 DPC, LCE, SDNS** in plain C (844137 register writes compared, 0 differences).
- **T23/T31 unused ISP interrupt sources masked:** `t23_isr_enable` (default masks sources 12, 13, 16; 78 to 45 IRQ/s at 15 fps), `t31_isr_enable` (masks source 16; 105.6 to 90.6 IRQ/s at 30 fps). `0xffffffff` restores the stock value; writable at run time.
- **T23 `mdns_ref_hold`** (0644, default 0): holds the 3D-denoise reference weights at maximum while a user of the reference plane draws into it (used by OpenIMP test pattern mode 5).
- **T31 `isp_memopt` defaults to 1** (smaller ISP memory layout, fits `rmem=22M`); `isp_memopt=0` loads the larger OEM layout.
- **T21 IRQ quiesce also parks the VIC** (reload after streaming no longer livelocks; QEMU-tested, not yet on a camera).
- **T30 in QEMU:** six oops/lockup fixes (`isp-m0` proc read, sensor module export, calibration control, sensor `rmmod`, first reload, unknown-sensor release); no T30 camera, so QEMU-tested only.
- **Linux 7.x:** T31 builds again (`cpu_has_mxu_v2` fallback), proc re-publish warning fixed (device-tested on T31), unpaired `s_stream` tracking for kernels >= 5.0 (untested on 7.2).

## 2026-10-24 evening: T40 reload, picture and tuning controls; T31 front crop; QEMU findings (`next` e5030fd4)

- **T40 reload and restart:** first `rmmod` oops fixed (lifted `wake_up_all(NULL)` in the frame-channel removal; the vendor module oopses there too), unload order and frees corrected, sensor I2C client and `/proc/jz/isp` released, per-session `vmalloc` leak closed (about 344 KB per streamer restart). 30/30 cycles (reloads, `kill -9`, restarts) with 0 oops and flat memory on the Eufy T40XP.
- **T40 dead client:** the frame channel of a client that died while streaming is stopped and freed on release (later STREAMON no longer fails with `-EBUSY`).
- **T40 tuning controls:** oopses in `SetModuleControl`, `SetMask`/`GetMask`, `SetWdrOutputMode`, `SetScalerLv` fixed; `Get/SetCCMAttr`, `Get/SetISPCSCAttr` (64-byte block, gamut to the BCSH) and `GetGammaAttr` implemented; sensor flip off by default (`t40_c2_flip=0`, like the vendor).
- **T40 picture:** AE EV fan-out to defog/ADR/CCM/BCSH, user AE caps and `AeTargetComp` reach the frame AE, DRC/Sinter/Temper ratios act, GIB black level follows the total gain, DMSC follows the night bank (dark+IR p50 8 against vendor 11, before 25). Module size 1557 -> 1445 KB (xz 404 against vendor 230 KB).
- **T31 front crop:** `fcrop_upscale_pct` default 100 (enlarge up to 2.0x like the vendor, larger refused instead of hanging); the AWB statistics IRQ no longer uses a 900-byte stack buffer.
- **QEMU findings:** T40 ISR frame-slot index fixed (`idx % 3`, `idx / 3`, clamped pipeline index); T31/T23/T21 mask and acknowledge the VIC/ISP interrupt status before `request_irq` and on remove (QEMU-tested, not yet on a camera).
- **T41 module size:** 885 -> 836 KB (xz 297 KB). Colour check: CCM, AWB, BCSH registers and chart colours equal the vendor within noise.
- **Open:** T40 desaturated day picture after day -> night -> day until reboot; T40 sharpness; the unexplained T31 reboot of 2026-10-17 (mitigation merged, unproven).

## 2026-10-24 (7): T41 defog root cause fixed and defog on by default; T41 size switches (device-tested on two T41 cameras)

- **T41 defog: diamond lattice fixed, default ON (`t41_defog=1`).** Root cause: the translated defog chain read its constant tables from `vae_rodata`, the rodata image of the vendor-AE translation (15760 B), but the chain was translated from a module whose `.rodata` is 14784 B; the defog tables sit 1056 bytes apart in the two images, so `defog_count_weight35abc` scaled garbage into the curve registers (0xc020..0xc08c) and the five weight tables (0xc098..0xc12c, which saturated into a 0x01/0x13/0x1F plateau instead of 0..0x0d). The saturated-weight zone drew a bright diamond (+11..+18 grey levels) at every block corner. Fix (`cfdd1420`): `driver/t41/tx_isp_t41_dfg_rodata.inc` (the 14784-byte image) and `tx_isp_t41_dfg_gen.inc` using it; `tools/t41_vae/gen_defog.sh` regenerates both. Result on a gc5603 camera (2880x1620, blocks 160x162, bright light): defog registers 0xc000..0xc28c identical to the vendor dump (0 differences, before 64), diamond metric -0.7 with defog on / -0.9 off (before +8..+18), mean luma 138.2 vs 138.8, contrast std +7.5 %, Laplacian +10 %, `defog_irqs == frames`, no oops. The default is switched on in `091e1fa2` (supersedes "Defog off by default" of 2026-10-24 below). The diagnostic hooks used for the search were reverted. This also removes the night softness against the vendor (the lifted blacks without defog); noise reduction was not the cause. Not tested: the strength sweep through `Module_Ratio` index 4 on a haze scene.
- **T41 module size (`2b4740a6`):** the new switch `TX_ISP_T41_TMO_SELFTEST` (builds the `t41_tmo_map_selftest` parameter) and the existing `TX_ISP_T41_BRINGUP_PARAMS` both default to `n` (the module-reload heap overwrite they were kept for has not reappeared in 70+ load/unload cycles). Stripped module 885 -> 836 KB (vendor 778 KB), xz 314 -> 297 KB (vendor 226 KB), RAM -34 KB. Device (T41, sc5336): 5 reload cycles, 0 oops/warn, AE identical to the previous module. Scripts that read the bring-up parameters (`tools/rawchart/t41_isr_stages.sh`) need a build with `TX_ISP_T41_BRINGUP_PARAMS=y`; the self-test needs `TX_ISP_T41_TMO_SELFTEST=y`. The remaining gap to the vendor module is function the vendor module does not have (native AWB/ADR/LCE/TMO/mdns, translated AE and defog).
- Also in `next` since the second pass: `t41_msca_live_max` default 1920x1080 (entry 5), T40 picture (entry 6), T31 AWB MXU2 default after a load-time selftest (entry 4).
- **Open (T41):** two reboots of one camera and one of another while streaming 1080p + 360p at 25 fps 8000 kbit/s on the open stack (cause not found, not related to stream buffer sharing; the investigation is running).

## 2026-10-19 (in `next`)

- **T41 module size:** `tx-isp-t41.ko` 1029 -> 798 KB (vendor 779 KB) with identical behaviour (generated vendor-AE code without needless stack-slot guards; host A/B harness identical over 300 seeds).
- **Picture quality pages:** vendor vs open stack per SoC/sensor, see [Picture quality](Picture-Quality).

The repository `CHANGELOG.md` is the complete list including the 2026-10-18 T40 items (restart, stop path, GIB, sub-stream, AutoZoom) and the kernel 5.15 / 7.x compatibility for T31; this page carries the newest entries.

- **T41 defaults changed:** `t41_vendor_ae=1`, `t41_clm=1` (OEM CLM LUT by colour temperature) and `t41_tone_trigger=1` are on by default; `=0` restores the previous behaviour. Device-tested: 16.6 h overnight run on a gc5603 T41 with exactly these settings, no reboot, 0 BUG/oops, day/night switching normal.
- **T40 oops in `GetAwbStatistics` fixed (device-tested on a T40XP):** control `0x8000011` called `tisp_g_awb_statis_attr()` without arguments and `tisp_awb_get_zone` copied into an uninitialised pointer. The oopsed thread died holding the library's tuning lock, so all later tuning calls (for example `SetAutoZoom`) blocked and the 3A thread was dead. Now OEM semantics (main/sec AWB tables, 3 x 900 bytes, plane zero before the first AWB frame) and a kernel-allocated block copied to user space. Proof: AutoZoom on/off idle and live in 10-30 ms, 10 min with two clients and 0 oops. Results taken with an older T40 driver while a user-space day/night thread was running are suspect.
- **T40 AE maximum integration like the OEM (device-tested on a T40XP):** the AE ctrls-update functions compared against an unrelated stack local; the AE control objects were 4 bytes instead of 0xa4 and overflowed into neighbouring statics; the sensor-trigger flag was set and tested on the wrong objects. All three rewritten from the OEM disassembly. A frame-rate request before the first delivered frame is held and sent with the first exposure update (a stale sensor attribute, integration limit 4657 at a 2250-line frame, had caused 11.6 fps). Result: AE maximum 2241 = sensor limit, 12/12 samples 19.9-20.4 fps, 0 oops. Caveats: the order of stream-on and the frame-rate request is racy (the pending path was reviewed, not hit in the final run); low-light behaviour (gain instead of exposure at the cap) not yet shown. New read-only parameter `t40_ae_limits`.

## agg-38 (2026-10-12)

- **AWB statistics only from a current frame:** T23/T31 `GetAwbZone` (vendor 675-byte block, stock scaling: truncated zone means) and T41 `GetAwbStatistics` (three 15x15 planes, 2700 bytes) answer `-EAGAIN` unless the data comes from a statistics frame of the running stream within the last second. Device-tested on a T31, a T23 and a T41.
- **`fcrop_upscale_pct` capped at 100 (T23, T31):** a T31 with main 1920x1080 plus sub 640x360 ran clean through 10..100 % (windows down to 960x540); 150 % (2.5x) hard-hung the SoC until the hardware watchdog reset it. The default stays 0.
- **T31 sharpness:** the demosaic strength mapping is re-applied on a bank refresh like the stock driver (host test and module build only).
- **T41 reload fixes:** VIN index bounded in the CSI init (heap overwrite on reload), module pinned while frame-channel files are open, IRQs freed with their dev_id, `WaitFrameDone` woken from the frame-done event. 50 load/unload cycles clean on a T41. Known: `WaitFrameDone` still reports a constant frame counter.
- **T41 tuning controls** (stock 1.2.6 semantics, size-checked user copies): AWB converge step, AWB CT trend offset, TMO curve, EV/AT list, AE converge step (stored), statistics configuration (AWB grid change while streaming gives `-EBUSY`), `WaitFrameDone`. Seven of them device-tested on a T41; the TMO curve had no visible effect in that configuration (TMO map not running).
- **Vendor-compatible `/proc/jz/sensor`** file layout, all SoCs (host test only).
- **Build fix:** the T23 crop cap used `READ_ONCE`, which the 3.10 kernel does not have; it reads through `TX_ISP_READ_ONCE`.

## agg-37 (2026-10-11)

- **Smaller modules:** T31 exports only the symbols other modules import (about -46 KB); T10/T20 per-function sections and `--gc-sections` (about -20 KB each).
- **T23 `SwitchBin` reworked:** new banks built in a private validated buffer pair and published by pointer; a failing select leaves everything untouched.
- **T23/T31 `msca_flip_state`** (read-only): bit mask of who flips each axis.
- **T10/T20:** anti-fog preset that cannot hang (the stock preset pair raced the frame path), lens-shading scale control (`SetMeshShadingScale`); scaler capability no longer shrinks after `SET_SCALER`.
- **T40 and T23 kernel log quiet** in normal operation (about 180 T40 lines became info notes; `t40_runtime_trace=1` / `t23_runtime_trace=1` bring them back).
- **T41 stability (host build only at the time):** `/dev/isp-m0` handles counted (closing a second handle freed the tuning attributes under the running application; verified on a T41 in the agg-38 session), real DMA buffer for IVDC, IVDC and mode events delivered, out-of-object accesses of the recovered core removed, unrecovered WDR fusion body refused unless `t41_wdr_fusion_unsafe=1`, 55 progress lines quieted (`t41_runtime_trace=1`), `/proc/jz/isp` watcher (report only). `t41_msca_enable_at_frame` diagnostic (default 0).

## agg-36 (2026-10-11)

- T41 `SwitchBin`, `AutoZoom`, mask block and scaler level controls (host tests and module build only). T41 `SwitchBin` swaps in a fully validated bin without tearing and no longer holds the tuning mutex while waiting for the ISP thread.

## In progress, not in `next`

**2026-10-17, branches `claude/t41-boot-oops`, `claude/t41-ae-perframe`, `fable/t40-3a-perframe` (device-tested, no soak):**

- **T41 boot oops fixed (`claude/t41-boot-oops`):** a failed first `IMP_ISP_AddSensor` closes the device right after `ispcore_core_ops_init(enable=1)` started the firmware worker `isp_fw_process`; `kthread_stop` then returned -EINTR (worker had not run), the driver took that for a failure and left the pointer in the core, and the retry stopped an already freed `task_struct` (`exit_creds` NULL oops about 22 s after boot, seen twice). New helper `t41_stop_isp_fw_thread`: the pointer is cleared first (xchg), -EINTR is a normal early stop (warning "firmware thread stopped before first run"), other exit codes are only logged; the AE and frame-sync worker pointers are cleared the same way. Verified with a diagnostic parameter that stops the worker before its first run on every close: fixed driver 3/3 cycles without oops, the old logic reproduced the double stop; 12 boots clean, 40 start/kill cycles clean (that window is too small to hit the race). Open: why the first `AddSensor` fails at boot (`tisp_top_init` -16 on retries).
- **T41 AE regulates (`claude/t41-ae-perframe`):** (1) the sc5336 target table has two knots with the same EV; the knot validator rejected it, metering returned -1 on every frame and the update was skipped, so IT/gain stayed at the init values 1792/1x and the picture stayed black. Non-decreasing knots are accepted (a zero-width interval returns its left target, like the OEM routine), and any metering failure falls back to the histogram mean with a fixed target and one log line. (2) gc5603: the requested +11 % gain rounded back to the same LUT code while the deflicker lattice pinned IT, the update was dropped as "no change"; now IT is trimmed off the lattice first, the neighbouring gain code only if IT cannot move. (3) At the gain limit the lattice snap and the trim alternated every update; a plan that does not move the exposure toward the target counts as no change. (4) The sc5336 module rewrites its register table, including the frame length, at stream-on and undid the 25 fps set before; the frame rate is re-sent after the deferred sensor start (frame length 1800 with max IT 2152 gave black frames). Results: dark room reaches IT 2152 / 32x within 4 s, light on returns to IT 1620 / 2.9x (zone mean 62, target 63) within about 4 s, a 2x target step settles in under 1 s, gc5603 holds zone mean 71/70; 0 oops on both boards. Diagnostics `t41_ae_meter_stage` (read-only) and one-shot AEMETER/AEKNOT dumps are in and to be thinned before merge. Open: IT-max node above the lattice, ISP digital gain for the LUT remainder, the lifted vendor AE (`t41_safe_ae_controller=0`) is not repaired.
- **T40 vendor AE per frame (`fable/t40-3a-perframe`, devtest on the T40 board, sc830ai):** repaired lift defects in sequence: the tune divisor was shifted twice (steps 1024x too small), the anti-flicker IT ladder was built from a zero frame-rate rational (IT stuck at one node, now filled from the sensor fps: ladder 469/938/1406/1875 at 25 fps), pointer-scaling and ioctl stack-frame classes in the CCM/BCSH/LSC init structures. AE converges 2-3 frames after the first allocation, zone mean 44 = target 44, IT 1875, gain about 6x, stable, no oops. The vendor stack on the same board runs the same IT regime with gain 1.1-1.3x, so the open gain is still 4-5x too high (stats scaling or pipeline state of the devtest; open). Per-frame diagnostics via `t40_ae_diag` (level).
- **T40 anti-flicker:** `t40_allow_antiflick` defaults to 1, `t40_antiflick_hz` selects 50/60 Hz, Set/Get fixed (the earlier runtime switch oopsed on the Get after a Set; with the switch off the request was ignored).

In progress on the branch (default off, `t40_module_ctx_inits` bitmask): the lifted module inits for gamma, LSC, CCM, BCSH, CLM. Gamma and LSC are clean, CCM is clean without its refresh, the BCSH/CCM refresh loops still hang (same defect class as the AE lift: zero-base pointers, wrong loop starts). `t40_ev_updates` stays 0.

- The open T40 kernel driver on the T40XP board with the sc830ai sensor delivers real frames. It is not released and not part of any aggregate.
- **T40 integration branch `claude/t40-integration-1015` (2026-10-15, device-tested on the T40XP/sc830ai board):** further lift defect classes fixed (OEM stack frames, relocations, pointer-typed declarations, ISR loop stride); test application 24/0 and 10 minutes of streaming without an oops. Colour cast solved with `t40_gates_oem_offset=1 t40_gates_day_blc=1` (bin bypass flags read at the OEM offset, BLC kept active in day mode because GIB removes the black level behind the white-balance gains): colour-saturation index about 8 instead of 20. CDNS (`enable_cdns`), YSP (`t40_ysp_on`, with an init guard that removes the old YSP panic) and ADR (`t40_adr_on`) run as opt-in translations of the vendor code. Not in `next`, not released.
