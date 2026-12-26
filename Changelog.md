# Changelog (driver)

Condensed driver-side changelog of `next` after RC1 (v2026.10.11-rc1); RC2 (v2026.10.25-rc2) and RC3 (v2026.11.07-rc3, 2026-11-07, RC3 gate green) are tagged and released; everything from 2026-10-25 to 2026-11-07 below is in RC3. The full stack log is on the [OpenIMP wiki Changelog](https://github.com/Lu-Fi/openimp/wiki/Changelog). Entries of 2026-10-24 and earlier are in the RC2 tag; the 2026-10-25 section starts with RC2 and lists what was merged around and after it (the RC2 release note says what the tag contains); the sections of 2026-11-10 and later are in `next` and **not released**; build, module-build and host tests, device tests where an entry says so, no soak yet. "Device-tested" means run on a camera on its topic branch.

## 2026-12-26: after RC3 (`next`, not released)

- T21: tests and dead-code removal of the sensor input collapse helper (openimp #539, #2250); no behaviour change. Readable-C status data refreshed.

## 2026-12-25: after RC3 (`next`, not released)

- Tests only: the specgen mutator also mutates integer literals with `U` / `L` suffixes (openimp #1922); the 20 T32 / T33 glue model proofs are their own MODEL-PROVEN class in `tests/model_proof_allow.tsv`; the T32 oracle mutation lines follow the driver text and the T32 dequeue oracle checks the beyond-vendor signal return (openimp #1804, #1805). No driver change.

- The gain blocks take the first AE gain of every stream on T21 / T23 / T31 / T41 (openimp #1462, beyond vendor; module parameter `tgain_keep=1` keeps the vendor gates; device series owed).
- T30: DIS motion vector bound, frame channel owner word; T10 / T20 stream-on under `stop_lock` (openimp #2226 to #2231, not device-tested).
- CSI activate / slake: T23 uses the stock device layout, T30 skips error clock arrays (openimp #2200, #2198, #2239, #2240); T30 ncu / ldc / mscaler hooks like stock (#2352).
- T41 GSM histogram IRQ pushes event 16 like stock, WDR IRQ record 48 bytes (openimp #2193); T40 `tx_isp_vic_activate_subdev` returns -EINVAL for a NULL subdev (openimp #1850). Host proofs only.

## 2026-12-24: after RC3 (`next`, not released)

- T32 alias table regenerated after the MDNS / YSP / DMSC / DPC rewrite (openimp #1890; host test data only).

## 2026-12-23: after RC3 (`next`, not released)

- T41: the tx-isp driver gets its stock `dev_pm_ops`, PM suspend lists like stock (openimp #1793, #1568); the T41 `tisp_suspend_all` oracle runs in the merge gate (#1815).
- T30: `tx_isp_vic_activate_subdev` returns -EINVAL for a NULL subdev like the vendor (#1856); `mscaler_frame_channel_streamoff.isra.0` is void like the OEM (#1837).
- tests: `oracle_blockcache_check` no longer reads as an oracle skip (#1838).

## 2026-12-22 (addendum)

- T41: `tisp_simple_intp` is signed with an arithmetic shift like the vendor, and the dnr/ysp/dmsc interpolators no longer refuse gains above 16.0 (openimp #1777); host unit tests and a 7-mutant guard, no device run yet.

## 2026-12-22: after RC3 (`next`, not released)

- T33 `t3x_alias` name map regenerated: the TMO error-path and de-lift renamed functions and the Plus hook rows were missing, `t3x_alias_1453_check` is green again (host test only, no driver change).

## 2026-12-21: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-20 and 2026-12-21; headline per change.

- T40 AF statistics block set up from the tuning bank at init and on every day/night switch like stock (openimp #1212, vendor 1.3.1 readable C, knob `t40_af_hw`); `SetAfAttr` / `SetAfWeight` now reach the AF registers; a lifted AF context write past the object is fixed (device proof owed)
- T40 BCSH re-init keeps the stream's EV / CT like the vendor (openimp #1462); GSM main histogram path back (#1565), `tisp_gsm_set_hist_bin` stays inside the table (#1590), VIC index calculation and device object layout like stock (#1605, #1535)
- T10 and T20 build and run on Linux 7.x from the same sources (openimp #1616, #1597, #1599, #1602); T31 takes sensors from sensor-src without a V4L2 core and uses the vendor clock names (#1589, #1600); T30 module loads again (#1601); T41 V4L2 sensor bridge get/put under a lock (#1604)
- T41 native AWB diag block is off by default like the vendor (openimp #1483); T23 `tisp_msca_para_calc` returns -1 for a NULL config (#1461, MSCA attribute guards are beyond vendor, documented)
- De-lift: T41 last lifted HI/LO functions and dead-only helpers removed (openimp #539, #1407), T23 dead `tisp_core_switch_bin` removed (#1467); oracle and guard fixes (#1491, #1564, #1573, #1591); all bit-exact or host-tested

## 2026-12-19: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-19; headline per change.

- T30 `s_ctrl` EXPR_ATTR (control 0x8000025) reads one 12-byte struct like the vendor instead of overwriting the kernel stack, flag and u16 line time like the vendor (openimp #1537); the unit != 1 rule stays beyond the vendor, see [Beyond the vendor](Beyond-the-Vendor); T30 HILIGHT_DEPRESS: wrong shadowed `s_ctrl` lift removed (openimp #1544); T20 / T10 `mem_write_u16` stores two bytes at odd addresses like the vendor (openimp #1536)
- T40 WDR fusion (`Tiziano_wdr_fusion_fpga`), WDR sort and main frame step as readable C of the vendor function, oracle-proven (openimp #1550, #1542, #1551); no T40 board of ours runs sensor WDR, so this is code equality, not a device row
- T41 vendor AE: divide by zero gives the XBurst2 `divu` result (openimp #1501); the T41 AE C oracle is green on next again and a stale base object is caught by a guard (openimp #1548)

## 2026-12-18: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-18; headline per change.

- T33 stream-off stops the defog / LCE / AF works like the vendor deinit (openimp #1512); T32 / T33 MSCA address-FIFO drain in the hard interrupt is bounded (openimp #1513); `/dev/isp-m0` has the vendor tuning state (no second opener, closed core refuses tuning ioctls) and frame channel REQBUFS / release run under the channel lock (openimp #1514); review lows: DQBUF stamp inside the lock, device registration order, MEMORY_MALLOC order check, no T33 per-frame kick from the AE interrupt (openimp #1516)
- T40 `private_schedule_hrtimeout` forwards its arguments and `isp_main_pre_frame_dequeue` uses the vendor ktime (openimp #1518); T23 `mbus_to_bayer_write` is the vendor switch instead of a broken jump-table lift (openimp #1519)
- De-lift (openimp #539): T41 +30 functions readable and bit-exact (incl. the IVDC interrupt routine; three unreachable machine-lifted tails removed), T21 +6 hard functions readable, bit-exact against the vendor module
- New beyond-vendor rows in [Beyond the vendor](Beyond-the-Vendor): ADR knot-0 clamp (T21 / T23, #1435), DQBUF -ERESTARTSYS on a pending signal (T23 #1485, reference code T32 / T33 #1490), skipped AWBG / DG list runs for unchanged values (T33 #1489), scaler level raises the list 23 dirty flag (T33 #1495), T41 AE deflicker / histogram bounds (#1502), `gpio_is_valid` before `private_gpio_free` (#1500)

## 2026-12-16: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-16; headline per change.

- T41 vendor AE: all 71 functions in readable C; defog: all 30 functions in readable C (batches D1-D3), so the whole translated T41 AE + defog chain is readable C, oracle-proven (openimp #539, #1480, #1505)
- T41 defog: `tisp_s_defog_ratio` takes the right tuning bank (openimp #1504); defog init no longer writes its PM callbacks behind `dfg_tpm_cb` (openimp #1503)
- T41 AE: deflicker search clamped to its 120-entry table and bounded, histogram threshold copy stays inside its channel (beyond vendor, user OK; openimp #1502); T32/T33 `private_gpio_free` keeps its `gpio_is_valid` check, documented (openimp #1500)
- T21 ADR / defog per-frame cost at or below the vendor: direct calls instead of the dispatch chain, one-pass histogram bin search; oracle 0 mismatches, device A/B `isp_fw_process` 4.0 -> 3.1 % CPU (openimp #1482)
- T33 `/proc/jz/isp/isp-m0` read no longer compares every register list (now only with debug parameter `list_check=1`, default 0): 20 reads 0.80 s -> 0.01 s system time, device-tested; the reported +6 CPU points vs the vendor were a sampling artefact (openimp #1322)
- T31: stale `vic_snapnv12` / `vic_saveraw` prototypes dropped, header only (openimp #539)

## 2026-12-15: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-15; headline per change.

- T32/T33 flicker plus: parameters and detector in an own unit (AE units change only at the hooks), `ACCESS_ONCE` because the 3.10 kernel has no `READ_ONCE`; no behaviour change (openimp #1341)
- T10/T20: the day/night table switch no longer allocates with `GFP_KERNEL` while interrupts are off (sinter/temper ratio re-apply now `GFP_ATOMIC` there); source guard added, device proof owed (openimp #1449)

## 2026-12-14: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-14; headline per change.

- T30 attribute-block tuning controls and one s_ctrl / g_ctrl unit, oracle-proven (openimp #539)
- T30 NCU format and stream-on events, VIC probe readable, CMOS register order, oracle specs for six live functions (openimp #539, #1444)
- T21 defog deep-oracle deviation explained: harness artefact, no lift error (openimp #1440)
- Tests: `make -C tests check-par` runs the check items in parallel (same tests and summary as `check`)

## 2026-12-13: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-13; headline per change.

- T41 dead lifted tx_isp_core_ops_g_ctrl removed (openimp #1410)
- T41 RAW row control (control 0x80000a9) served like the vendor; the stop wait is bounded by `t41_raw_disable_ms` (openimp #1385)
- T23 `t23_core_device` gap 0xd8..0xe7 like the vendor (openimp #1411)
- T40 ADR interpolation helpers and `tiziano_adr_ev_func` vendor-equal (openimp #1392)
- binary-oracle spec generator rounds: lifted PROVEN bar, weak all-fault verdicts (openimp #1291)

## 2026-12-12: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-12; headline per change (details and device numbers in the repository changelog).

- anti-flicker set before the AE runs reaches it on T33 and T23 (openimp #1357)
- T32 sensor fps word and anti-flicker like the vendor (openimp #1355)
- T23 jz_isp_ccm rewritten from the vendor function (openimp #1294, lift fix)
- t20_fw host build knows module_param_array_named (openimp #1291)
- T32 stream stop no longer deadlocks between the AE event work and the per-frame blocks (openimp #1352, release gate)
- T40 day/night bank switch refreshes the HLDC record like stock (openimp #1212)
- T30 isp/i2c bus sample callbacks are real functions (openimp #1304, lift fix)
- T32 isp-m0 prints the vendor ISP INFO block with the Ae / AWB / GIB items (openimp #1345, vendor-equal)
- T30 lifted ispmem allocator copy removed (openimp #1289, lift fix, no runtime change)
- T40 tisp_wdr_minFun / maxFun / absfun compute min / max / |a-b| (openimp #1302, lift fix)
- T40 lifted tx_isp_unlocked_ioctl sensor-subdev loops skip -ENOIOCTLCMD like the vendor (openimp #1305, lift fix)
- T23 lifted isp_info_show restores its 16 branch-likely arms (openimp #1298, lift fix)
- T41 tisp_tmo_fpga entry no longer overruns its stack frame (openimp #1268, partial)
- T41 tisp_tmo_fpga re-recovered: kernel selection + local TMO map like stock (openimp #1268, vendor-equal)

## 2026-12-11: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-11; headline per change (details and device numbers in the repository changelog).

- T32 OIMP Plus: awb_sat_weight 3 / 4 / 5, awb_sat_bin, awb_recover, AWB decision ring, ae_speed luma predictor (openimp #1341 #1348 #1350 #1351, beyond vendor, all default 0 = vendor)

## 2026-12-10: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-10.

- **De-lift batches (openimp #1288 / #539, no behaviour change):** T21 (named subdev / VIN / VIC / core / channel views, `T21_TP_*` tparams views, queue views, renamed arguments), T23 (packed tuning-block structs with offset asserts, forward-skip `goto` to `if` in 44 functions, conversion batches), T31 (`vic_framedone_irq_function`, defog/adr `push_event`, `s_ctrl` / `g_ctrl` early returns) and T41 (conversion batches) are rewritten as readable C; every commit is object-code identical to the previous build (check-soc all SAME) and the host tests stay green. No device run needed.
- **T30 `csi_reset_us` module parameter (beyond vendor, default = vendor wait):** see 2026-12-07.

Further changes of 2026-12-10 (headline per change):

- T32 AE frame as prompt as the vendor's hard-IRQ AE (openimp #1327, vendor-equal)
- T32/T33 AWB colour temperature detection: candidate refinement in MXU2 like the vendor (openimp #1342, vendor-equal)
- T32 / T33 oimp_awb_plus awb_sat_weight (openimp #1341, beyond vendor, default 0 = vendor)
- T32 gc4653 port timing as the PRJ007 module vendor ko (openimp #1336, vendor-equal)
- T32 BCSH / CLM colour space and the TMO EV update like the vendor (openimp #1331, #1332, #1321)
- T32 per-frame ISP CPU like the vendor: cached AE/AWB statistics, LCE v4 groups in MXU2 (openimp #1322)
- OIMP Plus `gamma_ev_*` on T10, T20, T30 (openimp #1337, beyond vendor, default = vendor LUT)
- T32 / T33 oimp_ae_plus `ae_speed`, default 0 = vendor (openimp #1335, beyond vendor)
- T32 AE: sensor exposure at the VIC frame start like the vendor (openimp #1327, vendor-equal)
- T32 luma denoise (YDNS) follows the gain again (openimp #1321)
- T32/T33 flip survives a streamer restart (openimp #1317)
- T32 gc4653 analog gain ceiling 32x (openimp #1321)
- T41 HV flip: LSC flip cache follows the stock tuning word +20 (openimp #1323, vendor-equal)
- T41 IVDC follow-ups of the #1261/#1262 review (openimp #1318; R1 beyond vendor, user OK 2026-12-10)

## 2026-12-09: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-09.

- **T30 / T40 de-lift (openimp #1288, no behaviour change):** T30 23 forward-skip gotos and T40 612 forward-skip gotos (107 functions) and 134 backward-goto loops are now structured `if` / `do { } while`; object compare identical to the vendor modules (T30 841 SAME). Comment and signature cleanups in the T30 lifted file (264 lifter comments dropped, host guards kept green). Host guards only, no device run needed.

## 2026-12-08: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-08.

- **T41 `awb_dim` now defaults to 1 (openimp #1303, beyond vendor, user-approved):** light-box proof (sc5336, 3000 K, gate pass): grey dE00 at 15 % light 2.87 vs 6.17 with `awb_dim=0` and 6.39 on the vendor stack; AWB gain excursion over the dimming sweep 6.1 % vs vendor 19.1 %. `awb_dim=0` restores the vendor AWB input.
- **T23 image controls vendor-equal (openimp #1294):** brightness / contrast / saturation / sharpness are accepted but not applied on YUYV sensors and BCSH hue >= 256 returns -1, as the vendor does; RAW sensors unchanged. Host-proven.
- **T21 / T23 / T31 dead code removed (openimp #1293):** unreferenced static functions of the driver files dropped (T31: 61 functions, 1306 lines); no behaviour change.
- **T30 `sharpening_update` readable (openimp #1288):** rewritten in named spelling, machine code identical (841 SAME).

## 2026-12-07: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-07.

- **T30 `csi_reset_us` module parameter (beyond vendor, opt-in, default = vendor, user-approved 2026-12-07):** the five 10 ms MIPI PHY / D-PHY / CSI2 reset waits of the T30 CSI init (vendor SDK `mdelay(10)` / `msleep(10)`) can be replaced by `usleep_range(csi_reset_us, +100)` for fast-boot cameras (`csi_reset_us=1000` saves about 45 ms); 0 = the vendor waits; the Sony settle wait is unchanged. Host build and tests only, no new device run for the port.
- **T41 `awb_dim` (oimp_awb_plus, openimp #1271, beyond vendor, default 0):** at high sensor gain each AWB zone count is scaled by a brightness ramp so zones near the noise floor no longer steer the estimate; box-dump replay moves the 15 % dim-light estimate from 3376 K to 2736 K (reference 2776 K), 100 % light byte-identical. Stays off until the light box shows it better than off and the vendor.
- Test only: the T41 #1167 anchor guard follows the de-lifted `tisp_bcsh_api_get_hue` (no driver change, no device run).

## 2026-12-06: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-05 to 2026-12-06.

- T31 / T21 tuning parameter id range checks are unsigned like the vendor module and return -1 for an invalid id (#1201, security: an id below the table base indexed the parameter tables with a negative offset from the netlink tuning path). A NULL buffer still returns -EINVAL, a guard the vendor does not have (see [Beyond the Vendor](Beyond-the-Vendor)).
- T41 IVDC direct mode driver side (`direct_mode=1`) and T23 IVDC start behaviour with the matching OpenIMP changes (#1221, #1238, #1241).
- Driver de-lift batches (#539): T23 15, T40 11, T41 19 more functions readable, all bit-exact.

## 2026-12-04: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-04.

- T23 kernel fast start (#1173, opt-in): module parameters `frame_path=1` (lifted vendor frame channel code) and `fast_start=1` (vendor Zeratul prime of frame channel 0 in a kernel thread right after the sensor module; a user open of `/dev/tx-isp` waits for the prime). Device (T23 test camera, runtime insmod): channel 0 primed 200-250 ms after load, first frame 330 ms, first application snapshot 459-470 ms vs 579-589 ms without. Bit-exact lifts of `zbuffer_user_mask` and `zeratul_ignore_first_time` against the vendor library. Default off. User page: [T23_FAST_START.md](https://github.com/Lu-Fi/open-tx-isp/blob/next/docs/T23_FAST_START.md).
- T23 channel 1 maximum size 1920x1080 like the vendor core probe (#1174).
- T41: manual exposure (`IMP_ISP_Tuning_SetAeExprInfo`) and AE compensation reach the vendor AE (#1177, #1176, #1172); `/proc/jz/sensor/sensor0` reports the loaded sensor (#1171); CCM and BCSH follow the AE EV (`t41_vae_colour_ev`, #1178); every `.data` / `.rodata` anchor access names the stock object (#1169).
- T21: `/proc/jz/isp/isp-w00` sensor register read / write handler (#1103).
- De-lift batches (#539): T23 142, T41 75, T40 53 functions readable, all bit-exact against the stock objects.

## 2026-12-02: after RC3 (`next`, not released)

Condensed from the repository CHANGELOG.md of 2026-12-02 (2026-11-29 to 2026-12-02).

- 2026-12-03: `oimp_awb_plus` (AWB study switches `awb_gw_fallback`, `awb_ev_blend`, `awb_sat_weight`, `awb_hold_last`; #1133) merged into `next`, every switch default 0 = vendor AWB; T31 light-box results pending (see [OIMP Plus](OIMP-Plus)).

- Docs round 24: codename OIMP Plus (`oimp_ae_plus` = `ae_speed`, `oimp_awb_plus` = AWB set, in progress, not merged; see [OIMP Plus](OIMP-Plus)); the `ae_speed` description starts with `oimp_ae_plus`. T23 `/proc/jz/isp/isp-fs` shows the open frame channel's own counters (#1120, display only). T41 / T40 / T30: lifted jalr sites, print tails with the stock format, per-object strings and call forms (#1131, #1137, #1138, #1139, #1144), T41 `isp-w00` / `isp-w01` / `isp-m2` / `ivdc` / `fs` procfs like stock (#1103, API/display only), T41 WDR soft-out oracle on 300 stock cases (#1109). T40 `t40_rmmod_skip_slake` defaults to 0 (since #1128). QEMU default is ingenic-0.7.37 plus the T40 ISP core-reset fix (#1134): 36 of 36 T40 module reloads without a panic.

- T31: `ae_speed` defaults to 1 (T40-equal fall step set; light-box run: AE fall 1.04 s vs vendor 3.34 s, rise 5.31 s vs 6.84 s, 0 % overshoot; beyond the vendor, user OK); `ae_speed=2` no longer flashes white on the rise (#1104, #1126). T31 AWB frame tail (zone filter, history, gain ramp, skip) like the stock driver (#1125); tuning-maths oracle blocks, BCSH hue and MJPEG bytes vendor-equal (#533).
- All SoCs: switchable faster AE fall `ae_speed` (default 0) on T21, T23, T40, T41 (#1104, beyond vendor).
- T40: `/proc/jz/isp/isp-fs` shows the open frame ring (#1119, display only, beyond vendor); `isp-w00` / `isp-w01` write handlers (#1103); rmmod core slake path fixed and `t40_rmmod_skip_slake` now defaults to 0 = stock slake on unload (#1128); lift fixes for printf arguments, slake pulse, dual-MIPI channel and the VIN state for isp-w00 (#1116, #1121, #1122).
- T23 / T21: `isp-w00` / `isp-w01` like the vendor (#1103), lifted `isp_printf` sites with the stock format and arguments (#1129), unresolved indirect calls and sensor ioctl path like the stock module (#1118, #1131).
- T41: IVDC allocation fix (#1124), probe error prints with the stock arguments (#1129), WDR statistics unpack like the stock driver (#1130, #1132), night start via the day/night switcher (#1113).
- T10 / T20: top ISR does not claim un-acked interrupts, line off while TOP_IRQ_ENABLE is 0 (#1123, QEMU only).
- T33: online LDC LUT address also in +0x1c for the vendor libimp (#935, beyond vendor).

## 2026-11-28: after RC3 (`next`, not released)

- T33 MDNS NLM LUT words at stream-on like the vendor (openimp #971): the 15 words of port 0xd2fc (list 15) are decoded before the `trig(0, 15)` that the memory configuration ends with, as the vendor does (`tisp_ysp_init` -> `tisp_mdns_decode_reg_write`); all 0x0d* register-list writes of the day, night and day-to-night QEMU runs equal the vendor word for word.

## 2026-11-27: after RC3 (`next`, not released)

Covers 2026-11-23 to 2026-11-27 (this page was last refreshed on 2026-11-22); issue numbers are Lu-Fi/openimp unless marked open-tx-isp. Full text in `CHANGELOG.md` of the repository.

- **T32 / T33 join the Release 1 gate (2026-11-25).** The T32 module runs on the PRJ007 module (gc4653) since 2026-11-24 and the T33 module on a T33L module; light box and 72 h are open.
- **T23 (open-tx-isp #4 #5 #6 #7):** read-only `/proc/jz/isp/isp-ivdc` with the vendor IVDC counter set (vendor `tx_isp_ivdc_show`, fed by the same counters as the vendor ISR); the direct-mode ISR frame-drop counter wraps only at the period (untranslated `beqzl`); `tiziano_ccm_init` / `tiziano_csccr_init` / `tisp_msca_init` write the real objects instead of stock statics through the IVDC placeholders; #7 (DDR overflow counter rises once per frame) was closed after a static check of the vendor ISR, no code change. Earlier the same week: IVDC irq 46 no longer disabled after a reload (#910), core start no longer runs channel 0 without the direct bits (#800), no write into the IVDC ring after it is freed (#914), frame time stamps from the raw monotonic clock like the vendor (#887).
- **T32 PRJ007 bring-up:** ISP core runs (IPC init, MDNS / defog DMA addresses, #850), register lists finish (#852), night mode grey (#853), per-frame defog like the vendor (#854), AE histogram (#859), sensor flip ABI with the gc4653 port flipping like the vendor (#898), no `/proc/jz/sensor` owned by sensor ports (#900), VIC error recovery like SDK 2.0 (#897) restarting only while the stream runs (#915), defog statistics buffer lives until module exit (#892), restart after a killed client proven (#830).
- **T32 / T33 (2026-11-27):** the module serves the frame-drop-once requests 0xc00454cd / 0xc00454ce with a per-output table like the vendor module (#929); online-LDC state is reset on the last close like SDK 2.1.0 (#926); rmmod waits one frame after the VIC stop before it frees the DMA buffers (#919 L6); the gc4653 sensor port follows the vendor stream-on/off lists (MIPI stops at stream-off), the vts-8 integration limit and the analog again table (#923, #924). Merged, device proof pending.
- **T33:** per-frame defog like the vendor (#878, parameter `t33_defog_pf`); the stream-on register-list wait is 1001 rounds of `msleep(5)` and the ISP is not started on timeout, like SDK 2.1.0 (#927); the cv2005 vendor sensor ko gets its again table order patched like SDK 2.1.0 (build tool, #925).
- **T10 / T20:** frame-write cancels are counted in `/proc/jz/isp/isp-frames` (#896); the module keeps the LISTEN_BUF behaviour of the vendor module (a stream-off does not complete the wait; the library ends the wait, #956).
- **T40:** private DQBUF no longer re-delivers the last frame from an empty ring (#893); frame time stamps from the raw monotonic clock, `private_getrawmonotonic` stack overwrite fixed (#886).
- **Low findings of the 2026-11-26 code check (#919):** T23 IVDC probe error path and rmmod resources, interrupt gate, core 0x1c access; the T32 VIC restart while a RAW snapshot is armed was checked and kept (vendor-equal).

## 2026-11-22: after RC3 (`next`, not released)

- **T23 IVDC direct mode (openimp #767, #787, #795, #770):** `direct_mode=1` sends frame channel 0 through the IVDC block to the encoder as the vendor module (`/dev/misc-ivdc` ioctls like the vendor, direct-mode register reference from QEMU). Device (T23N, 1080p): 10 min main + sub + JPEG, no hang, decode clean; `direct_mode=0` unchanged.
- **T23 flips (openimp #787, #795):** HV_FLIP sends the vertical flip to the sensor and keeps the mirror on the MSCA, as the vendor module; in direct mode HFLIP / VFLIP use the same split (beyond vendor, the MSCA vflip cannot feed the IVDC line ring). A second MSCA flip request while one was pending was dropped: the write now waits (at most 200 ms), so **H+V flip flips both axes** (upgrade note in the OpenIMP Release 1 draft). New read-only parameter `sensor_mount_flip`.
- **T23 parameters (openimp #770):** `direct_mode`, `ivdc_mem_line`, `ivdc_threshold_line` and `isp_memopt` have their own storage (0444); the lifted-code words are separate. The lifted accesses that were reachable through the old names now go to the module words, a lost-words guard test covers it.
- **T33 custom AE / AWB (openimp #805, beyond vendor):** the driver answers the library commands 0xc004541b..0xc0045426 with live statistics (`tx_isp_t32_calgo.c`, T33 build): a result sets the AE exposure info manual mode or the AWB manual mode, closing the file gives the automatic mode back. The vendor module forwards these commands to nothing. Parameter `t33_calgo_wait_ms`. Device (T33L module): AE luma 79.7 -> 52.6 and back, AWB phases moved and back.
- **T32 / T33 flips and IVDC (openimp #779, #780, #783):** the pending sensor flip is applied under the core lock and only while the sensor streams; IVDC `SET_MODE` is validated before it is published and returns -EBUSY while a stream runs (#783, beyond vendor). Device: 50 of 50 flip + stop cycles on the T33L module. The #783 reboots were the streamer's recovery reboot, not a kernel hang.
- **T32 / T33 IVDC reset (openimp #756, #755):** the soft-reset wait is bounded; a timeout fails the stream-on with -110 instead of falling back; MDNS list 15 and the CSCCR stream-on refresh path as the vendor.
- **T32 / T33 more:** top IPC words at GET / SET_ISP_IPC_MEM as vendor 2.2.0 (#759), AF per-frame algorithm on system IRQ 6 (#437), online LDC at ISP init (#751, QEMU).
- **T30 / T10:** init / boot trace prints go to `pr_debug` like the vendor module (#757); host test for the T10 noise-curve analog-gain pin (#713 cause recorded).

## 2026-11-21: after RC3 (`next`, not released)

- **AE back to auto on a fresh ISP start (openimp #749, beyond vendor):** T40 (`tisp_ae_main_init` and the open AE loop), T41 (`tisp_ae_init`) and T23 (the lifted AE resumed the manual words on a stream restart) clear the manual exposure state when the ISP starts again. T40 and T23 checked on the device (manual, restart, the exposure moves again, 0 oops); T41 build only. T31 already clears its AE controls at init; T20 already resets.
- **T20 (openimp #744):** `GetExpr` and `SetExpr(UNIT_US)` use one integer line time; light box 5000 K: picture Y open = vendor at gain 1/2/4/8, sensor registers identical.
- **T33 (openimp #589, #658, #659, #625):** `/proc/tisp` debug view like the vendor (levels 0-4); the isp-m0 node prints the vendor ISP INFO block; the MSCA channel path publishes the attribute block under a lock, gates stream-off and waits for a snapshot stop; `srbc_debug` adds CPM diagnostics around the ISP reset (cause of the missing SRBC stop ack is narrowed, #625 stays open).
- **T32 / T33 LSC (openimp #728, beyond vendor):** mirror / flip follows the sensor orientation (only the change is exchanged; ring-format bins mirror the optical centre too).
- **T32 / T33 IVDC (openimp #509):** the IVDC core init (soft reset + mode word) runs before the sensor stream-on, as the vendor does at AddSensor; before, the reset never completed on the T33L and `direct_mode=1` hung. Device: `direct_mode=1` streams 4/4 runs and 3/3 restarts, 1080p clean.
- **T31 AE (openimp #748):**
  - `ae0_weight_mean2` is vendor-equal. It uses 32-bit accumulators, which wrap in bright scenes like the vendor's, and the `AePweightCalculate` zone correction.
  - New binary-oracle block `wmean2`: 2000 cases, 0 mismatches. `run.sh EXTRACT` now tests functions that live in a .c file.
  - This is the suspected cause of the T31 day EV gap (#553); a day check is pending.
- **T31 (openimp #733):** `ispcore_sync_sensor_attr` writes the derived line time back like the vendor.
- **T33 (openimp #692, #536, #727, #725):**
  - SET_TIZIANO_PAR runs the vendor VIC hold flow.
  - CSCCR always writes the fixed `csccr_cp`.
  - The LSC mesh follows sensor mirror / flip.
  - SetSensorFPS runs `tisp_set_fps`.
  - The bin-switch night list residuals (#507) are open.
- **T32 (openimp #711, #716, #717, #721, #722, #724, #730, #534):**
  - The sharpness, BCSH and fps setters and the tunctl glue are wired (no longer stubs).
  - AutoZoom applies the MSCA crop, and the MSCA channel start uses the vendor `chx_cfg_load`.
  - The LSC mesh follows mirror / flip, and SYNC_SENSOR_ATTR re-syncs the AE sensor block.
  - The day/night bin switch while streaming has step 2a (MDNS refresh on the live context); the rest is open.

- **T31 ADR (openimp #563):** `Tiziano_adr_fpga` has a binary-oracle block, and three deviations from the vendor are fixed: signed `>> 10` of the rounded products, no clamp in the per-block knee path, and signed `subsection_up` / `subsection_light`. Host oracle 0 mismatches; not device-tested.
- **T31 fixed point (openimp #710):** `fix_point_mult2_32` / `mult3_32` / `div_32` and `tisp_math_exp2` are bit-exact to the vendor over the full input range (binary oracle). The shared helpers of the other SoCs are unchanged.
- **T30 AWB (openimp #620):** with `simple_3a=0` the vendor AWB graph runs (`awb_read_statistics` + event 4). Host oracle + QEMU; the default `simple_3a=1` is unchanged.
- **T32 (openimp #686, #687, #689, #694):** SetFaceAe runs the vendor face AE. Also: top 0x100 direct-mode rule, sensor mirror / flip, MEMORY_MALLOC freed at the last close. Binary oracles + QEMU.
- **T32 / T33 (openimp #707, #709):** Get/SetSensorRegister reach the sensor like the vendor VIN, and T33 SetSharpness runs the vendor `tisp_set_sharpness`. Device-checked on the T33L.

## 2026-11-20: after RC3 (`next`, not released)

- **T30 core crop (openimp #695):** `image_resize_width/height` and `image_crop_xoffset` are stored at the vendor byte offsets, so the FR crop width / height / x offset reach the hardware; the stream-on top-control restore keeps the crop / scaler bypass bits of configured channels; new QEMU regression `tests/t30_qemu/fs_crop.c` with the four stock core crop parameters.
- **vdiff (openimp #664):** the T10/T20 vdiff pairs the frame-end flip countdown with the vendor value (host).

## 2026-11-18: after RC3 (`next`, not released)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues.

- **T33 sensor mirror / flip applied (#669; `next` `7c5a54588`):** control 0x73 queued the sensor flip but nothing applied it (and used the T32 core offsets). It now runs the vendor `tx_isp_core_shvflip` flow: VIC control 0x4444, sensor flip ioctl, VIC frame-start countdown, 0x4440 back. Binary oracle block `hvflip` (2000 cases equal, 8 mutations caught); T33L module: mirrored 8 of 8 within 1-2 s, 0 oops; T32 module bit-identical.
- **T33 IVDC direct mode and ISP OSD (#680; `next` `52ad22893`):** top 0x100 follows the vendor `tisp_top_init` rule for the direct-mode byte and channel 0 uses the vendor stride, so both MSCA channels start on the vendor list path and an ISP OSD region no longer stops channel 1 (binary oracle i9D / mscacur; QEMU extra flow 0/5 -> 5/5; T33L module 5/5 in buffered and direct mode, region visible in buffered mode).
- **T33 IQ-bin memory (#684, #690; `next` `137b76539`):** the IQ bin is kept in a vmalloc copy and every MEMORY_MALLOC buffer is freed at the last close as the vendor; no order-6 block is lost per streamer start any more (T33L: 30 of 30 restarts and 3 module reloads, free memory flat; installed ko ran into ENOMEM after about 12 restarts).

## 2026-11-17: after RC3 (`next`, not released)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues.

- **T10 / T20 exposure runs the vendor AE graph by default (#609, #657; `next` `5fa382aef`):** `t20_simple_ae` defaults to 0 (load-time parameter): AE statistics event -> `ae_calculate_exposure` -> exposure event -> CMOS allocators -> sensor writes at frame start, as the vendor firmware; the firmware thread never parks. `t20_simple_ae=1` at module load restores the compact histogram AE. The compact AWB stays on (`t20_simple_awb=1`): it starts without the compact-AE gate (#609 part 2) and updates the colour matrix from the AWB interrupt only while the firmware thread is parked, otherwise the vendor colour-matrix FSM is the only writer (#657, found by a harness that counts colour-matrix writes by context: 399 / 735 / 978 interrupt-context writes on the old code, 0 now). T10 light box 3000 K and 5000 K 2026-11-17: 37 pass / 0 fail each, host gates 623 / 0, vdiff 0 / 0 / 0; T20 build and host tests only. The full vendor AWB as default needs its own light-box run (#665).
- **T33 (in development; T33L module on the bench):** first device API test of the library against the module with the installed `tx_isp_t33` (`next` `f96210bc`): PASS 476 / FAIL 11, 0 oops; 10 of 10 planned reload cycles (sensor module and ISP module unloaded and loaded with the streamer stopped first) without oops. Driver-side findings: #673 (the gamma curve written back after a user curve does not restore the picture), #672 (`GetAEFlickerFlag` answers longer than the T33 2.0.2.1 struct), #675 (snapshot 14 s after a reload black); the image has no audio driver (#674).

## 2026-11-16: after RC3 (`next`, not released)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues.

- **T33 (in development; device-checked on the T33L module, QEMU = vendor lists):** wiring groups 14-17 run the proven vendor ports on vendor-layout state: the noise-reduction blocks (YDNS / SDNS / CDNS / DMSC / RDNS / YSP / MDNS, the MDNS parameter refresh hand-ported and oracle-proven, #641), DPC, BCSH, CCM / CSC (a manual CCM matrix is no longer replaced by the tuned one, #635), anti-flicker and face AE (the face ROI reaches the AE mean, #637), the TOP bayer remap (#638), AWB / defog init, TMO, the MSCA done FIFO (#639), channel enable / start / stop and auto zoom (#648, #650: the stream-off waits for the vendor work state). Seven device checks: mirror / flip, mask, gamma, brightness / contrast / saturation / hue, CCM, CSC, auto zoom and face AE act on the picture and restore; 10 of 10 warm reboots stream on every build, rmmod / insmod 0 oops. Open: one garbage frame after a fast size-changing channel restart (#651).
- **T33 proof counts (#643):** the audit of all oracle blocks (`tests/t33_binoracle`, new guard `proof_audit.py` in the runner) counts a function as proven only with a real ported body compared against the vendor function: T33-only proven 283 of 409 (was 308 before the audit), 62 unreachable; T32-namesake functions proven against the T33 binary 314 after port-loop rounds 8-13.
- **T10 / T20:** `register_address` / `register_source` clear their result on every path (#621); the `awb_roi` ROI keeps its last column inside as the vendor (#624); `t20_simple_ae`, `t20_simple_awb` and `t20_park_fw_after_first_pass` are load-time only (0444, #627). New per-function binary oracle `tests/t10_binoracle` (11 firmware functions proven against the vendor module, mutations caught; findings #631 #632); the vdiff extra scenarios (night, day-night, WDR, anti-flicker, tuning API with the sensor calibration) lift the T10 vendor-proven count to 377 of 1205 (T20 369 of 1048; readable C 1088 / 1205 and 947 / 1048, de-lift paused). The three divide-by-zero guards (#598-#600) stay as beyond vendor ([Beyond the Vendor](Beyond-the-Vendor)).

## 2026-11-15: after RC3 (`next`, not released)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues.

- **T33 (in development, host and QEMU; wired 208 of 308 proven, 62 unreachable, 50 shared with T32):** wiring groups 4-13 run the proven vendor entry points on vendor-layout state: AE (#507, #570, #572, #574), AWB, LSC, CCM / CSC, DPC / CTR / CAC, TMO, MDNS, LDC parameter getter and gamma on the vendor `gamma_para` block with irq 46 (#608: `SetGammaAttr` applies the curve). The ISP mirror / flip reaches the MSCA list (#575); mirror / flip, OSD, mask and draw windows are reset at the last ISP close like the vendor (#577); one mutex for the MSCA attribute block and a locked IQ bin list walk (#578, #579); LDC interrupt re-arm like the vendor (#590). ISP stop without acknowledge: soft reset pulse and a second stop request before the core reset (#544, beyond vendor; T33L module 20 of 20 planned reboots stream, 0 oops).
- **T40 (#576):** `GetAwbAttr` returns the live AWB colour temperature like the vendor; host test, device read-back planned.
- **T31 (host, device checks planned):** ADR map rebuilt every frame and an EV-interpolation guard for two equal nodes (#563, beyond vendor), SetSensorFPS and anti-flicker (#559), AE stable band (#553), BCSH LUT clip, Cslope2, HLSP (#550).
- **T10 / T20 / T30 firmware (host vdiff with a MIPS trap model; T10 camera for the first batch):** lifted Apical functions fixed from the vendor code: DIS family, sharpening, `register_value`, AE exposure target / ratio, histogram reader, sensor bus helpers, crop / scaler update (#561-#569, #582-#586, #594, #595, #601, #602); T30 `apical_sbus_write_u16` and `sharpening_update` (#596, #597). The divide-by-zero guards in `iridix_control_strength_calculate`, `validate_complexity_test` and `awb_range_low` are kept as beyond vendor, the vendor traps there (#598-#600, [Beyond the Vendor](Beyond-the-Vendor)). Readable-C card T10 1052 of 1202, T20 913 of 1047 functions with identical machine code; the de-lift is paused by the user.
- **Kernel 7 (T20 / T41):** the T20 / T41 kernel 7.x fixes moved in from the firmware patches (#607); T41 CGU divider CE / busy bits and the ISP mscaler clock (#587), userspace floating point (#588), the raw-inject allocation panic (#547).

## 2026-11-13 to 2026-11-14: after RC3 (OpenIMP and open-tx-isp `next`, not released)

- **T40 AE (#82, #474, #462, #483, #492, #412, #410, #424):** the AE histogram interrupt pushes event 1 and the tisp event thread runs the AE pass on the hardware statistics like the vendor (one step per interrupt, also without a frame consumer); the loop delay is 3 AE frames like the vendor (was 4); the analog gain is continuous (the sensor's own allocator instead of a 26-step ladder that swapped about 17 % between analog and ISP gain, which caused single-frame jumps); the ISP digital-gain ceiling comes from the live tuning bank (sc830ai: day 5x, night 4x; `t40_ae_isp_dgain_max_bin`); manual exposure read-back like the OEM; the AE integration floor comes from the sensor. Light box on the T40XP: 3000 K re-run 74 pass / 5 fail (before 59 / 15), AE overshoot 12.5 -> 3.5 %, settle 3.65 -> 1.55 s. New parameters: [Module Parameters](Module-Parameters).
- **T40 colour (#332, #432):** AWB1 (TOP bit 6) follows the night bank like the vendor (`t40_dn_keep_awb1` is now 0, the new TOP word is written before the block refresh, `t40_dn_top_first`); defog bright-cell transmission from the day bank (`t40_defog_trans_day`); the HLDC set path is a port of the vendor code (registers of the whole `SetHLDCAttr` sequence identical to the vendor module on the camera). The antiflicker ladder keeps mains-locked 10 ms rungs from the running mode (the vendor uses a stale 15 fps; documented in [Beyond the Vendor](Beyond-the-Vendor)).
- **T30 (T30X lab camera, runs b74 to b89):** the compact AE runs out of the hard IRQ like the OEM (#451); status bit 13 and the IRQ thread wake like the OEM; the recovery AWB writes the gains through the OEM chain (#459); the lift's pointer-scale class (typed-pointer arithmetic that wrote words where bytes were meant, `sensor_fsm_clear` hit the AE histogram) fixed (#463); Get of brightness / contrast / saturation / sharpness before any Set, manual WB colour temperature and CCM bank (#449, #450); YUV matrix checked against the vendor and the CSC getter fixed (#477, #478); debug proc nodes `isp-w00/w01/w02/m3/fs` readable and `isp-m0` correct while streaming (#464); Iridix exposure input through the vendor hysteresis (#428, host-tested); **the module builds at `-Os` by default** (`TX_ISP_T30_OS=y`, #274, #487): 342928 bytes loaded instead of 627952, 35 min soak; **the sensor module is pinned while the ISP holds it** so `rmmod sensor_*` during a stream is refused instead of freeing the subdev under the ISP (#497, beyond vendor); `VIDIOC_DQBUF` on a pending signal returns instead of spinning (#365, beyond vendor).
- **T10/T20 (#467, #470):** frame-channel buffers are unlinked from the core FIFO on cleanup (a reset 3-4 s after a streamer start that followed a test run; 35/35 restart cycles on a T10, 30/30 on a T20); the stream-off and T20 VIC-start register polls are bounded to 500 ms (beyond vendor).
- **T31 on kernel 7 (#264, #460):** `t31_ipu` OSD clip like the vendor, wedge retry reprograms, clock and remove fixes (device-tested on a T31X, kernel 7.3.3); kernel-7 patches 0045 to 0049 adopted; `build_local.sh` defaults to a short build id and passes the firmware package's XBurst `EXTRA_CFLAGS`, so a local module has the firmware layout (#461, #465).
- **T33 on silicon (T33L module, #393, #508):** first frames after the vendor's reset waits, ISP soft reset, DMA cache write-back, T33 D-PHY values, IPC after the reset, INT2 ack and the masked MSCA done address; MIPI D-PHY words after stream-on equal the vendor module's (10/10 boots), clock parents, `tisp_all_reset` and the deinit set as the vendor, `/proc/jz/sensor` filled while the sensor module is loaded (#513), AE exposure info as the vendor (#527). Open: stop-ack timeout on some first loads (#514), frames after alternate restarts (#544).
- **T33 binary oracle and port loop (#99, #501, #507, #504, #500, #537):** `tests/t33_binoracle` runs vendor `tx-isp-t33.ko` functions in Unicorn next to our C (random + edge inputs, every mutation must be caught); 194 of 409 T33-only functions are proven this way: LCE / LSF, BCSH, CT updates behind the vendor's top bypass gates, day / night IQ bin switch, TMO, register-list core, MSCA / TOP refresh, module control, LDC and bin-path ioctls, LSC table after the bin switch, video link destroy.
- **Cross-SoC review of the T33 findings:** T32 MSCA done address masked like the vendor (#529), remaining zeroed DMA pages written back from the cache (#530); T31 got its own binary oracle against the vendor `tx-isp-t31.ko` (`tests/t31_binoracle`): CT / EV fan-out gates and BCSH triggers vendor-equal (#532, gates device-checked on a T31L), `tisp_simple_intp` signed rounding, CCM CT zone bounds, DMSC curves and `tiziano_bcsh_update` (#533, device check pending).
- **T10 / T20:** firmware de-lift batches 1-4: the lifted Apical firmware on named structs (SDK `system_tab`, FSM headers, the whole ISP context) with identical machine code (#539; DIS vector offset fixed, #541); a streamer restart no longer panics in the Apical event queue (#540).
- **T41 on kernel 7 (#547):** `/proc` nodes through `struct proc_ops`, no panic at module load or on a `/proc` read (QEMU, 4.4 unchanged).
- **T32 and T33 (in development, not a release gate):** the driver port is merged into `next` (host-proven; the reference-C oracles stay on a branch until the upstream pull request lands); T32/T33 RAW snapshot (`0xc004548e`/`f`), the online LDC requests (`0xc00454b9..bb`, switched on at ISP init like the vendor, recorded in `/proc/jz/isp/isp-m0`) and `/dev/offline_ldc` (#491); the T32 module builds on the 3.10.14 vendor tree; T33 OSD / mask / AF input checks (#436, #437, #441, #442).
- Low findings of the fleet review (#347): T40 `IMP_ISP_WDR_OPEN` refuses a sensor number outside the three slots with -EINVAL.

## 2026-11-12: after RC3 (OpenIMP and open-tx-isp `next`, not released)

- **T10/T20 stream-off (#406):** the frame channel stream-off now empties the buffer FIFO also when the channel is already stopped. A QBUF that arrived while a streamer was tearing down left stale entries; the next stream's STREAMON queued behind them and the frame interrupt popped a freed buffer (oops, reset about 2 s after the stream-on). Device: 50/50 restart cycles without reset on a T10.
- **T23/T31 custom AE/AWB library (#401):** the AE/AWB library ioctls are handled (T31 AE apply through the sensor allocators and ISP digital gain, AWB ioctls 0xc00456e1..e4; T23 open/set/close). T23 parameter `algo_get_wait` (default 1) waits up to 2 s for the next AE/AWB run instead of the stock immediate empty answer (beyond vendor, user-approved, `0` = stock).
- **T40 defog (#332):** the air light curve and output range come from the day bank in both modes (parameter `t40_defog_air_day`, default 1, `0` = bank of the running mode); the vendor keeps its day-bank curve for values seen before the night switch, so night shadows were too bright. The defog soft step is equal to the vendor in an emulator test.
- **T30:** LDC/NCU frame-end watchdog and done count (graph 2 delivers frames, QEMU, #377); NCU QUEUE_BUFFER argument and LDC preempt count (#365); control ids 0x8000020 / 0x800002c (#379); frame ioctl dispatch (#381); lift defects found by -Os warnings and typed-pointer arithmetic (#369, #371, #375); GetEVAttr follows the exposure (#273). Host oracle and QEMU only, not on a camera.
- **Other:** `t31_ipu` builds only on mainline-based kernels (#264); T10/T20 AWB with no zone counted takes the OEM point (#358); `tests/t20_fw` builds again (#373).

## 2026-11-10 to 2026-11-11: after RC3 (OpenIMP and open-tx-isp `next`, not released)

- **2026-11-11 (late), T20/T10 (#353):** the AWB (`tx_isp_t20_simple_awb_update`) required the calibrated light-source table to have exactly two rows and did nothing otherwise, so it never ran with the jxf22 (4 rows), sc2235 and ps5250 (3 rows) IQ bins; jxf23, jxh42 and jxh62 (2 rows) were unaffected, as are the T21, T23 and T30 drivers. Now any number of rows is accepted like the OEM. QEMU T20X jxf22 warm-to-cool scene: red gain 289 -> 401, blue 225 -> 174 (Q8), 5586 -> 8771 K; device check pending.
- **2026-11-11 (late), T31 (#251 L5, kernel 7, cross-build only):** a flip request to a sensor driver with neither a hflip nor a vflip control returns -ENOTSUPP and the flip stays in the ISP (MSCA mask and LSC mesh) instead of dropping the vertical flip while the call reported success. Beyond vendor (user decision). T41 RAW ring (#345): teardown drains the RAW sleepers before `rpars` is freed and the disable waits at most 1 s for a frame (merged, device-tested on T41 gc5603).
- **2026-11-11 (night), T41 (#103):** new module parameter `mdns_ref_hold` (0644, default 0): bit 0 keeps the MDNS reference gate, weight limits, age weights and ramps at their maximum so a picture an application wrote into the reference stays visible (OpenIMP test pattern mode 5). Device (T41, gc5603, night): luma SSIM 0.92, 3 on/off cycles, 0 oops.
- **2026-11-11 (night), T30 (#338, #344):** the OEM AE init is vendor-equal: `AE_fsm_clear` writes what the OEM writes, `cmos_fsm_clear` is written out from the OEM (the ISP digital-gain term of the exposure limit is `log2(4095)` plus 0x40000, the lift left stale registers there), `adjust_exposure` no longer writes through NULL and covers all 8 exposure sets. Unicorn host test 202/202 equal to the vendor module, cross-build; not on a camera, the default AE (`simple_3a=1`) does not use this path.
- **2026-11-11 (evening), T40 (OpenIMP #239, #322, #324, #335, #337):** the frame AE converges on its aim at the integration ceiling like the OEM (new parameter `t40_ae_fine_trim`, default 1, 0 = old behaviour; luma 70 vs target 71 instead of 66-68 vs 70 at comp 170/171, Eufy T40XP); ioctl 0xc0045430 (`IMP_ISP_SetPreDqtime`) no longer oopses (frame source in graph slot 4) and ioctl 0xc0045432 (`IMP_ISP_WDR_OPEN`, LINEAR) stores the WDR byte and returns 0 like the vendor, with the stream still running at 21 fps where the vendor delivers no frames (beyond vendor, user decision 2026-11-11). The module builds again (lifted `Tiziano_adr_fpga` corrected) and `tisp_lsc_real_write_lut` takes its table base from the LSC writer context (build and host tests only).
- **2026-11-11 (evening), T41 (#320):** the RAW ring works: the lifted RAW DMA frame-done handlers (irq slots 68/69) completed past their state block and reset the board; both are now written out from the OEM and `t41_raw_ring` defaults to 1. Device (gc5603): RAW8 x1 ring 2880x1620 at 12.7/s, read-back proof, 5/5 enable/disable cycles, kill -9 stops the ring on fd release, 0 oops.
- **2026-11-11 (evening), T23 / T31 (#103, #340, #341):** T23 `mdns_ref_hold` bit 0 writes `0xffffffff` (b_min 1.0) and bits 1/2 hold the chroma fake/mv and r words; OpenIMP test pattern mode 5 sets 7 (U/V SSIM 0.97/0.98 in night). T31 IPU: ahb1 `clk_put` under the same `#ifdef` as its `clk_get`, raw sensor `s_register` documented (cross-build only).
- **2026-11-11 (evening), T30 (#283):** the OEM AE target, exposure, exposure-ratio and histogram-read functions are written out from the SDK object (400 + 64 Unicorn cases equal the vendor module); the default compact AE does not use them, host test and QEMU only.
- **2026-11-11 (afternoon), driver:** T23 AWB on every AWB interrupt like stock (#233, `source_awb_hlil_interval`, 4 -> 1); T41 VIC frame-done ioctls and RAW ring controls (#320; ring off by default at that time, `t41_raw_ring=0`, default 1 since the evening pass; a ring left enabled is stopped on release of the tuning fd, beyond the vendor); T31 temper tables follow the day/night bank and Get(Temper|Sinter)Strength return the live ratio (#323, #331); T10/T20 manual analog gain as the OEM (#285) and the reserve before the caps (#284); T30 AE state machine reaches `ae_calculate_exposure` (#283, host test only); T20/T30 kernel review lows (#251, cross-build and host tests).
- **2026-11-11, T30 module size (#274):** `tx-isp-t30.ko` builds with per-function sections and `--gc-sections` like the other SoCs; 11673 dead lines of recovered code removed; text 662551 -> 565047 bytes (vendor 257384). Cross-build and host tests only, not on a camera.
- **2026-11-11, T10/T20 AE (OpenIMP #284):** the 1/16-stop analog reserve is taken before the sensor and `SetMaxAgain` caps like the OEM, so at the cap the analog gain is no longer one table step below the vendor; the isp-m0 readout no longer applies the reserve. Build and host tests only, device check pending.
- **T20/T10 AE (open-tx-isp, #267):** the compact AE keeps the sensor analog gain like the OEM (hysteresis, ISP digital gain carries the rest); picture brightness hunting on the T10 light box fell from ~1.3 to 0.65 Y (frame p-p), analog gain changes 98 -> 0. New module parameter `t20_ae_flip_guard` (default 1, beyond the vendor; 0 = vendor behaviour): holds a one-step flip of the IQ AE-correction curve until the exposure moved 1/16 stop (0.28 Y p-p, no exposure change). The default-on build is host-tested only.
- **T20/T10 colour (open-tx-isp, #262):** with a manual or preset white balance the colour matrix follows the colour temperature of the gains like the OEM; picture saturation for presets 2/3/7 now 45.5 / 73.7 / 85.0 against vendor 44.5 / 71.7 / 83.2 (was 66.9 / 95.3 / 101.8). T10 shares the code, not device-tested there.
- **T30:** `IMP_ISP_Tuning_SetDPStrength` works (calibration table 0x53 like the vendor, #269); `GetWDRAttr` is served by the driver (#270); many T30 matrix cells moved on the T30X lab camera (batches b53/b54: anti-flicker, DPC, crop/scaler, rate-control modes, OSD, privacy cover, libimp size, CPU load); AE/AWB in the lab scene vendor-equal. Open: #273 (`GetEVAttr` exposure), #274 (module size 747 KB vs 348 KB), #275 (CCM registers).
- **T31 on kernel 7:** ALSA PCM backend for `IMP_AI`/`IMP_AO` when `/dev/dsp` is absent (#258, OpenIMP); sensor register access for mainline sensors in the V4L2 bridge, so the sensor test pattern works (#263); `t31_ipu` probe error path, IRQ check and register size (#261, #264).
- **Audio (#266, OpenIMP):** the OSS2 capture driver of T10/T20/T21/T30/T31 no longer hands out 0.95 s of stale silence; the capture thread drops the run of cleared fragments (beyond the vendor library, 6.4 in [Beyond the Vendor](Beyond-the-Vendor)). Device-tested on T20 only.
- **Matrix and status:** T32 and T33 now shown in the RC3 progress table; new section for the kernel driver port from the recovered vendor code (T32 525 of 1591 functions proven bit-exact on the host, not device-tested). Light-box reports for the T10 and T20 cameras (2026-11-10) are on the website.

## 2026-11-05 to 2026-11-07: T40 vendor-equal AE/AWB, T30 bypass graph and AE/Iridix fixes, T10/T20/T21/T23/T31 reviews, reset issues closed (`next`, released in RC3)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues.

- **T40 (Eufy T40 camera, light box, fair pass; #84, #225, #232, #213, #204, #219 closed):** AE target and metering like the OEM (`t40_ae_target_oem`), exposure split IT-first / analog before ISP dgain (`t40_ae_split_legacy=0`), frame AE meters the hardware AE zone statistics and RAW histogram (`t40_ae_stats_src`), AeTargetComp like the OEM (comp 40..200: frame Y 94.0..137.4, vendor 92.2..141.9; before 39.8..239.7), rung trade in the gain the sensor applies (`t40_ae_trade_sensor_gain`), night antiflicker from the night bank (`t40_ae_af_night_bin`; night IT 215 / Y 78.8 vs vendor 173 / 72.0). AWB thresholds follow the total gain and the bank is refreshed on day/night (bit-exact thresholds, gains within 1 %); chroma NR repack threshold 256 like the OEM, chroma noise vendor-equal; gamma EV follow-up a no-op on sc830ai (`t40_gamma_ev`). Day IT 2241 / Y 104.4 vs vendor 2241 / 108.0. Module build fails on a libgcc helper the kernel does not export.
- **T30 (T30X lab camera):** ISP bypass graph served end to end: direct raw writer in the ISP interrupt for a non-LFB channel link (RAW 2048x1536 10/10 frames, 35 banks filled, 0 without a bank; #218); Iridix strength clamp, exposure history ring, collection correction (OEM `math_exp2` shift); GetEVAttr publishes item 16 as the vendor; AWB_CWF_SHIFT can be set (#177).
- **Reviews (#220-#223, #231):** T10/T20: IQ bin checked in a scratch buffer before it replaces the tables (extra), firmware semaphore re-initialised instead of freed, loader double close and short reads fixed, CSI clock/attr guards, IRQ enable/mask under the lock, large tables from vmalloc, bring-up trace parameters only with `TX_ISP_TRACE=y` (module about -20 KB); T21: high-order allocations gone, VIC error IRQ no longer writes the NULL page, netlink/deinit serialised, `warn_stack` (default off, extra); T23: no idle IRQ threads, dead ISR chain unlinked, AWB statistics only when used, AWB luminance threshold rewritten per AWB interrupt like stock (`source_awb_lum_th`); T31: module RAM -16 KB, no idle IRQ threads, "ch0 done" counted once, `isp-w00/w01/fs` show the VIC frame count, CSI shared-line handler acknowledges via its device. Device-proven by runtime module swap (and full OTA on T31). Since 2026-11-11 the T23 AWB runs on every AWB interrupt like stock (#233).
- **Resets:** #94 (T31L) and #108 (T23) closed after 3 h of stress with a debug kernel (stack-overflow and IRQ preempt/stack-end checks) and a day/night toggle every 10 s, no reset, no oops (user rule 2026-11-07; a recurrence re-opens them). #229 (T23 reset) came from a user-space MXU2 test on a T23N without MXU2, not a driver defect.

## 2026-11-04: T40 CDNS day mode, T30 RawDRC / gamma / antifog / WB factors, T31 defog tables from the tuning bin (`next`, released in RC3)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues.

- **T40 CDNS (chroma denoise) like the vendor (issue 203, closed, Eufy T40 camera):** `enable_cdns` follows the tuning bank flag (TOP bit 19) in day and night as the vendor module does; `t40_force_active` / `t40_force_bypass` bit 19 override. The day/night refresh reloads the section and repacks at the remembered gain. Day TOP word equals the vendor day value, 6 reload cycles without oops.
- **T30 (T30X lab camera and QEMU):** RawDRC mode (0x8000168) and attribute (0x80000a0) reach the ISP; a calibration table SET re-applies it (gamma registers follow, steep/linear gamma read back the vendor values); antifog control 0x8000163 is served; the status argument of `apical_api_calibration` is restored at four call sites (it hung the camera in the gamma test); the calibrated AWB publishes its red/blue factors so `GetWB` no longer reports the 50/50 initial values. A host check fails when another call argument is dropped. Issue 202 stays open (AE/AWB algorithms still differ from the vendor).
- **T31 defog tables from the active tuning bin (device-proven on the T31X light-box camera):** the 29 defog tables and, with `rgbra_list` 1, the weight LUTs come from the day/night bank like the vendor; the built-in values remain the fallback. Takes effect only with a firmware image built after the change; the fleet image flashed on 2026-11-04 still has the old tables.
- **T40 subdev-op call sites (issue 199, closed):** 7 lifted call sites call the real op, 2 stay a no-op on purpose; issue 204 part 1 removed the lifted init/refresh twin source.

## 2026-11-03: T41 custom AE/AWB libraries, T30 format form, T32 stage S4, T40 module diet (`next`, released in RC3)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues.

- **T41 custom AWB library path (issue 195, closed, camera-tested):** ioctls 0xc0045423..26 on `/dev/tx-isp` (statistics of the native AWB, wake-up once per processed AWB frame, results as manual hardware gains 0x200..0x1800 with 1024 = 1.0, the application's white balance back at the close, a killed client and `DisableSensor`). The stock T41 module has no AWB library path. Locking as the T40 review fix: a get without a library answers EINVAL, the close wakes the waiters, the info block is freed once; the release of the registering file unregisters the library. Host test with 11 detected mutations, device client with close races and killed clients, 6 of 6 reload cycles, 0 oopses.
- **T41 custom AE library released with its client (issue 197, closed, camera-tested, extra beyond the vendor):** `tx_isp_release` unregisters the library of the file that registered it (same steps as the close); the stock module keeps it registered after a killed client and answers EBUSY until a reload. One protocol block for the AE ioctls: a get without a library answers EINVAL at once (the stock module oopses), the unregister wakes every waiter, the info block is freed once. Host test with 15 mutations, device client for kill and race cases; camera: 100 close races, 50 re-opens, 6 of 6 reload cycles, 0 oopses.
- **T41 LDC / GPIO ISP-device ioctls (issues 75, 171, closed):** answer 0 without effect like the OEM module (they returned ENOTTY); `StartNightMode` and `WDR_OPEN` behave as the stock handlers (frame counter word 10, WDR mode byte; mode 0 refused with EFAULT). QEMU T41 and a T41 test camera: apitest case `t41isp` PASS 43 / FAIL 0, 6 reload cycles, 0 oopses.
- **T30 frame channel format ioctl (issue 178, closed on QEMU evidence):** `tx-isp-t30` accepts the vendor 0x5c-byte form (`0xc05c56c3` / `0x405c56c4`, a 48-byte `v4l2_pix_format`) next to the 0x4c form; `GET_FORMAT` clears the object first. QEMU (debug kernel, `slub_debug=FZPU`, one CPU): 6 reload cycles clean. Issues 174 to 176 are closed on the same evidence; no T30 camera yet.
- **T40 module diet (issue 85, open):** YSP, YDNS, DMSC, MDNS, CCM chains as plain C with host oracles against the OEM module; the CLM chain, the ISR literal and their parameters (`enable_clm`, `clm_*`, `enable_oem_isr_lit`, `oem_isr_lit_cut`) and the `t40_vawb` / `t40_vendor_awb_process` switches are removed (see [Module Parameters](Module-Parameters)); `.bss` 82 KB smaller. Also: the tisp event re-init keeps the wait queue of the running thread (list corruption after a restart), custom AE/AWB get lock, NULL and close race, interrupted wait (issue 65 review). Camera apitest 398 / 0, 6 of 6 reloads.
- **T40 CLM and one EV source (issue 85, closed; issue 204 part 1):** CLM (colour LUT mapping) is plain C with an oracle against the vendor module and follows the colour temperature (`t40_clm=0` bypasses it); one exposure-value source fans out to AWB, CCM, ADR, defog and BCSH; the translated CT/EV chain and ~2.2k lines of unused lifted source are removed (stripped module 35 KB smaller); seven lifted subdev-op call sites call the real op (issue 199).
- **T30 (T30X lab camera, issue 202, open):** the tuning bin's customer initialisation is applied (gain ceilings 130 / 125 as the vendor), system table items sit at their OEM offsets, AE publishes its integration time and leaves the minimum exposure on a black frame.
- **T32 (issue 97, QEMU):** ISP, IVDC and CSI clocks enabled like the vendor module; BCSH block from the IQ bin.
- **T23 pass 5 (issue 189):** `frame_chan_event` rewritten from the OEM body, `ispcore_core_ops_init` register locals retyped.
- **T32 stage S4 (issue 97, host and QEMU, no camera):** the IQ section walk counts the look-up table payloads (sections 8 and up were at wrong offsets); front end (CSC, CSCCR, ISP top), DMSC, gamma, CDNS, YDNS, SDNS, YSP, CLM, MDNS, DPC, GIB, CCM and LCE are written at stream-on, each block identical write for write to the vendor flow in the local comparison (3298 of about 5555 core writes). Not built: tmo (vendor tables), defog, AF, RDNS, BCSH. QEMU: 5 load/run/unload cycles, no oopses; the model does not execute the pipeline, no picture claim.

## 2026-11-02: custom AE/AWB library paths, T40 module diet, T23 pass 5 (`next`, released in RC3)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues.

- **T40 custom AE/AWB results (issue 65, closed, camera-tested):** the worker wake-ups, the AE open before the first stream, the close ioctls (freed the info block twice), the custom-AWB result (oops in `tisp_awb_set_frz`) and the AE result (went to stub sensor slots) are fixed; the exposure and white balance now follow the library (luma 88 to 36 for a short exposure, 133 with 4x gain, chroma follows red and blue gains), the normal controllers come back at the close. apitest all areas PASS 398 / FAIL 0, 6 of 6 reloads, 0 oopses.
- **T41 custom AE library path (issue 76, closed, QEMU and camera-tested):** user-space AE library commands 0xc004541b..e on top of the translated `tisp_ae_algo_init/handle/deinit`; the stock T41 module has no AWB library path, so the AWB commands keep answering -ENOTTY (vendor-equal). apitest areas sys,fs,enc,osd,ivs,isp,su PASS 266 / FAIL 3 (known AF / LDC no-handler), 6 of 6 reloads, 0 oopses.
- **T31 optional ISP bypass graph (issue 129, T31L camera-tested, default off):** module parameter `isp_bypass_graph=1` makes link config 1 feed frame channel 0 from the VIC MDMA (raw), as the vendor module does for the bypass sequence; 10 of 10 raw frames on the camera, vendor-equal behaviour after `ENABLE`.
- **T31 rmmod leak (issue 190):** the frame channel open wrote the misc minor of its FS node into a registered miscdev, so `rmmod` left `framechan0/1` behind and the next load failed with -EEXIST; fixed, 6 unload/reload cycles clean.
- **T40 module size (issue 85, open, further steps):** CCM leaf converters and the whole AWB init / EV / per-frame chain are plain C (unicorn-checked against the vendor module), the `t40_vawb=0` fallback is removed.
- **T40 module size (issue 85, earlier steps):** opt-in colour chains and 49 bring-up parameters out of the default build (1,221,560 to 1,075,212 bytes stripped), then the AWB gain / threshold chain and statistics unpack as C (about -51 KB `.text`, host bit-exact over about 700,000 compared calls, camera apitest 398 / 0, 6 of 6 reloads).
- **T23 pass 5 (issue 189, open):** lifted entries triaged against the vendor module (3 fixed, 19 dead); `ispcore_core_ops_ioctl` is a hand-written event walk. Camera: default image apitest 420 / 11 against 399 / 32 before, 6 of 6 reloads, 0 oopses; the bring-up parameter `source_core_start=0` resets the camera on this tree and on its parent alike (unexplained), so two fixes have no verified effect.

## 2026-11-01: state of `next` (released in RC3)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues.

- **Closed with camera proof:** driver hardening (issues 158, 160, 161, 164, 165, 166); the `/dev/tisp` parameter node exists only with `TX_ISP_T40_TISP_PAR=y`. T40 image agg63: apitest all areas PASS 279, 6 of 6 reload cycles of our module clean, dark IR scene stable. T23 PASS 68, T41 PASS 44 / FAIL 0 (17 N/A), T10/T20/T21 127/0, 127/0, 133/0. Issue 104: the T31L boots Linux 7.2.11 with the IRQ balance fix. Issue 2 (AE limit cycle) closed. Issue 182 closed: the T40 WDR-enable (DMSC, YDNS, YSP) and LCE tgain readers and writers use the same OEM arrays (camera: 6 of 6 reload cycles, 0 oopses). Issue 183 closed: `IMP_ISP_GetDrawAttr` on T40 read the draw state through a NULL pointer (oops in `tisp_g_draw_attr`, one module reference left behind); camera (image agg65c): apitest all areas PASS 398 / FAIL 0, the draw-attribute area runs through, module use count unchanged, 6 of 6 reload cycles, 0 oopses. Issue 173 closed: the T40 AWB algorithm close indexed an absolute address instead of the AWB enable array (kernel oops at `DisableSensor`); camera proof: apitest PASS 285 / FAIL 0 with the algorithm callbacks on, 6 of 6 reload cycles, 0 oopses.
- **Closed with camera proof, T40 (Eufy test camera, 6 reload cycles per image, 0 oopses, apitest all areas PASS 398 / FAIL 0):** issue 150 (the pipeline-top block is zeroed at ISP open like the vendor), issue 152 (ISP/CSI clock teardown at rmmod: enables are counted and gated after the last child removal, `div_isp`, `gate_isp`, `gate_csi` read 0 after every unload; QEMU 22 load/unload cycles), issue 173 (AWB close with the algorithm callbacks on), issue 183 (`tisp_g_draw_attr` NULL dereference). Issue 163 (host evidence): the bit-exact chains, the ADR alignment trap and the AWB replay now run in `make check` on generated inputs; the replay found and fixed a C bug in the special-light cluster test. Camera A/B of that fix: no regression (apitest all areas PASS 398 / FAIL 0, 6 reload cycles, 0 oopses), but the camera scene never reached the changed branch, so the fix itself is proven by the host replay only (issue 163 closed).
- **Closed with camera proof, T40, later on 2026-11-01:** issue 186 (ISP privacy mask on the scaled channel 1) and issue 187 (ISP draw window / line). The lifted code stepped typed pointers four times too far (the mask stored only unit 0 of output 0 and wrote past its buffer on read-back; the draw code used doubled state offsets and an unbounded loop); both were rewritten from the OEM code with a host test. Camera: mask region luma 160 -> 255 in the 1280x720 output and back, draw window edge pixels read the exact colour set, apitest all areas PASS 398 / FAIL 0, 6 reload cycles clean, 0 oopses. Issue 188 was not a driver fault: the draw alpha range is 0..4 as in the vendor (4 opaque), the test used 7.
- **Typed-pointer audit (issue 189, open):** a scanner for lifted code that steps typed pointers runs in `make check`; 12 of the 13 fixed T40 functions were reached on the camera (11 FrameSource cycles, 6 reload cycles, 0 oopses). Not reached: the 21-count wait loop of `__frame_channel_vb2_streamoff` and the DVP leg of `tx_isp_vic_start` (no DVP camera). A second defect class, MIPS delay-slot statements that ended up behind the `return` of 25 lifted functions (T40, T41, T30), is restored and vendor-compared; scanner class `postret`. Camera passes ("reached" = the code path ran clean, the functions are not instrumented, no register or picture effect measured): T40 image agg65m apitest all areas PASS 398 / FAIL 0, area t40dev 82 / 0, 6 reload cycles, 0 oopses. T41 image agg5y (21 retyped functions plus the 5 `postret` fixes): apitest PASS 266 / FAIL 3 (AF statistics, AF metrics and LDC answer "no handler": AF off by default, no LDC), 13 FrameSource cycles, 7 reload cycles, 0 oopses. Not exercised on a camera: the DVP leg of `tx_isp_vic_start`, suspend/resume functions, T41 `api_ae_set_exprinfo_attr` and `tisp_msca_ch_curve_write`, T30 `mem_write_u32`.
- **T41 (camera .34):** the module serves the newly exported ISP controls (issue 171; `SetTmoFaceae` 180, `GetInternalChnAttr` 181 with the set side QEMU-tested). `GetAfStatistics` / `GetAFMetricesInfo` (issue 179) work only with the module parameter `t41_af=1` (30 min, 180/180 reads, 6 reload cycles); the default is 0 and both calls answer EPERM as before.
- **T30 (QEMU only, no camera):** issue 174 (`GetSensorRegister` oops), issue 175 (oops at the start of a second FrameSource channel; the multi-scaler push FIFO is cleared at stream-off like the vendor) and issue 176 (ISP init interrupt window gated) are fixed; the issues stay open until a T30 camera confirms them.
- **Open:** issue 189 (typed-pointer audit: the paths listed above not reached on a camera, untriaged T40/T41 classes); issue 181 is closed (`Get/SetInternalChnAttr` round trip on the T41 camera; types 3 to 5 stay refused because the open VIC path has no internal inputs, LDC has no OEM handler); issue 65 (T40 custom AE/AWB algorithm callbacks stay off by default until the test case runs on a camera); issues 84, 94, 108 (RC3 blockers: 84 waits for the light box, board status Waiting; 94 and 108 are unexplained resets under diagnostics, board status Monitoring); issue 82 (T40 AE/AWB from the hardware statistics: analysis done, waits for a light box A/B); issue 85 (T40 module size: stepwise plan, open `.text` 765,612 against 510,672 bytes). A fleet image needs the next modules (T23 ISP OSD pictures).
- **Reset diagnostics:** summary on the OpenIMP wiki page [Reset Diagnostics](https://github.com/Lu-Fi/openimp/wiki/Reset-Diagnostics) (RTC record on the T31, reset-PC sled on the T23, SD ring log).

## 2026-10-31, late evening: T40 CPU vendor-like, lost-argument sites done (`next`, released in RC3)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues. Device proof: T40XP test camera, image agg60: apitest all areas plus 28 cases PASS 270 / FAIL 0, 0 oopses, 0 `unresolved jalr`; the call counters of the former lost-argument sites stay 0; raw ioctl probe ok.

- **Lost arguments (issue 140):** all batches are in, including 19 sensor/WDR ioctl sites and 2 AE sites; clean on the camera.
- **CPU (issues 133, 149):** the ISP is vendor-like on the T40 (busy 1.6 % against 1.4 %); `t40_dqbuf_wait_ms` stays at its default 0.
- **T31X (issues 92, 93):** `isp_memopt=1` (the driver default) ran 5 days plus a 10 min check without errors; the AE-zone stack fix has its long-term evidence.
- **Resets (issues 94, 108, open):** the last panic record is kept in the RTC scratch register, which survives a reset (proven on the T31L and the T31X); the T23 has no store that survives a reset; DRAM pstore does not work; the kernel symbol table must match the module ABI. SD-card autoupdate recovery of a boot-looping camera is proven. Issue 88 (not reproducible) and issue 96 (full tmpfs of a test tool) are closed.

## 2026-10-31, evening: T40 bundle verified on the camera (`next`, released in RC3)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues. Device proof: T40XP test camera, module 176f0f5b, apitest all areas plus 28 cases PASS 270 / FAIL 0, 0 oopses, 0 `unresolved jalr` (previous image: 268 / 2).

- **Stale frame after a pause (issue 168):** STREAMOFF now runs `__vb2_queue_cancel`, FREE_BUFFER and clears the MSCA FIFO. A/B with the old user-space library: previous bundle fails 6/6, this one passes 49/0.
- **User gamma curve (issue 167):** camera-proven: the soft-writer set path changes the picture (luma 156 against 64 at 250 ms).
- **Clean on the camera, effect not measured:** `/dev/tisp` parameter handlers (issue 139), anchor sweep and jalr batches 1 and 2 (issue 140: 7 class-A sites fixed, 58 left and classified), `t40_dqbuf_wait_ms` (issue 149, default 0), the CPU branch of issue 133 (merged, CPU effect not measured yet).
- **rmmod (QEMU only, 10 of 10 reload cycles):** fix for two work items. Unloading only the stock module is dangerous; the open module reloads cleanly since 2026-10-24.
- **Reboot diagnostics (issues 94, 108):** DRAM pstore proved useless on a T31L (the pattern is lost on reset); the diagnostic uses RTCSAR, which survives a reset (proven on the T31L); the second variant is pending on the T31L and a T23.

## 2026-10-31: T40 bundle (`next`, released in RC3)

Issue numbers refer to https://github.com/Lu-Fi/openimp/issues. Device proof: T40XP test camera, test module swapped in at run time, apitest all areas plus 28 cases PASS 262 / FAIL 8, 0 oopses, real sensor frames. Items marked QEMU were not run on a camera.

- **Core in slot 0:** the channel slot loops treat slot 0 as the core (the oops at AddSensor/MDNS of the previous bundle is gone); frame-channel mapping from `slot+112` instead of the OEM pipeline word.
- **Ioctl dispatch (issue 145):** scaled request constants, link setup, tuning ioctl and the frame-channel QUERYBUF/QBUF/SET_BANKS handlers re-translated from the OEM. **GetSensorAttr (issue 147):** fps and size from the core copy of the sensor video block (3840x2160, fps 20).
- **SDNS/DPC refresh and `SetModule_Ratio(sinter)` (issue 154), `SetAwbAttr` (issue 156):** OEM offsets; the kernel hang is fixed.
- **`/dev/tisp` (issues 155, 157, QEMU):** one parameter block per open file, ioctls serialised, format strings with their arguments; only the reviewed setters (BLC, GIB) write parameters (issue 139, not behaviour-checked on a camera).
- **Anchor sweep (issue 140):** DMSC/MDNS/YDNS/YSP/SDNS, LCE/WDR/ADR/AF, BCSH/CCM refresh and the VIC snapshot buffer use the OEM objects instead of `&sclk_name` offsets (device run clean, effects not measured separately).
- **Parameter `t40_dqbuf_wait_ms` (issue 149 part 2):** optional blocking frame-channel DQBUF, default 0 (off); not measured on a camera.
- **T41 (issue 134, QEMU):** sensor register access from user space under the quiesce mutex.
- **Open on the T40 at that point, closed in the evening bundle above:** `SetGammaAttr` without picture effect (issue 167), stale frame after a pause (issue 168), `SetScalerLv` channel 1 (issue 169, test fix).

## 2026-10-27: RC3 issue fixes (`next`, released in RC3)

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

## 2026-10-26: T40 AE API and release-gate oopses, T41 ISP OSD, plain-C T40 chains, T32 (`next`, released in RC3)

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

## History: work in progress on branches in October 2026 (merged since; released in RC2/RC3)

The branches named in this section were merged into `next` and deleted; the open T40 driver is released since RC2.

**2026-10-17, branches `claude/t41-boot-oops`, `claude/t41-ae-perframe`, `fable/t40-3a-perframe` (device-tested, no soak):**

- **T41 boot oops fixed (`claude/t41-boot-oops`):** a failed first `IMP_ISP_AddSensor` closes the device right after `ispcore_core_ops_init(enable=1)` started the firmware worker `isp_fw_process`; `kthread_stop` then returned -EINTR (worker had not run), the driver took that for a failure and left the pointer in the core, and the retry stopped an already freed `task_struct` (`exit_creds` NULL oops about 22 s after boot, seen twice). New helper `t41_stop_isp_fw_thread`: the pointer is cleared first (xchg), -EINTR is a normal early stop (warning "firmware thread stopped before first run"), other exit codes are only logged; the AE and frame-sync worker pointers are cleared the same way. Verified with a diagnostic parameter that stops the worker before its first run on every close: fixed driver 3/3 cycles without oops, the old logic reproduced the double stop; 12 boots clean, 40 start/kill cycles clean (that window is too small to hit the race). Open: why the first `AddSensor` fails at boot (`tisp_top_init` -16 on retries).
- **T41 AE regulates (`claude/t41-ae-perframe`):** (1) the sc5336 target table has two knots with the same EV; the knot validator rejected it, metering returned -1 on every frame and the update was skipped, so IT/gain stayed at the init values 1792/1x and the picture stayed black. Non-decreasing knots are accepted (a zero-width interval returns its left target, like the OEM routine), and any metering failure falls back to the histogram mean with a fixed target and one log line. (2) gc5603: the requested +11 % gain rounded back to the same LUT code while the deflicker lattice pinned IT, the update was dropped as "no change"; now IT is trimmed off the lattice first, the neighbouring gain code only if IT cannot move. (3) At the gain limit the lattice snap and the trim alternated every update; a plan that does not move the exposure toward the target counts as no change. (4) The sc5336 module rewrites its register table, including the frame length, at stream-on and undid the 25 fps set before; the frame rate is re-sent after the deferred sensor start (frame length 1800 with max IT 2152 gave black frames). Results: dark room reaches IT 2152 / 32x within 4 s, light on returns to IT 1620 / 2.9x (zone mean 62, target 63) within about 4 s, a 2x target step settles in under 1 s, gc5603 holds zone mean 71/70; 0 oops on both boards. Diagnostics `t41_ae_meter_stage` (read-only) and one-shot AEMETER/AEKNOT dumps are in and to be thinned before merge. Open: IT-max node above the lattice, ISP digital gain for the LUT remainder, the lifted vendor AE (`t41_safe_ae_controller=0`) is not repaired.
- **T40 vendor AE per frame (`fable/t40-3a-perframe`, devtest on the T40 board, sc830ai):** repaired lift defects in sequence: the tune divisor was shifted twice (steps 1024x too small), the anti-flicker IT ladder was built from a zero frame-rate rational (IT stuck at one node, now filled from the sensor fps: ladder 469/938/1406/1875 at 25 fps), pointer-scaling and ioctl stack-frame classes in the CCM/BCSH/LSC init structures. AE converges 2-3 frames after the first allocation, zone mean 44 = target 44, IT 1875, gain about 6x, stable, no oops. The vendor stack on the same board runs the same IT regime with gain 1.1-1.3x, so the open gain is still 4-5x too high (stats scaling or pipeline state of the devtest; open). Per-frame diagnostics via `t40_ae_diag` (level).
- **T40 anti-flicker:** `t40_allow_antiflick` defaults to 1, `t40_antiflick_hz` selects 50/60 Hz, Set/Get fixed (the earlier runtime switch oopsed on the Get after a Set; with the switch off the request was ignored).

In progress on the branch (default off, `t40_module_ctx_inits` bitmask): the lifted module inits for gamma, LSC, CCM, BCSH, CLM. Gamma and LSC are clean, CCM is clean without its refresh, the BCSH/CCM refresh loops still hang (same defect class as the AE lift: zero-base pointers, wrong loop starts). `t40_ev_updates` stays 0.

- The open T40 kernel driver on the T40XP board with the sc830ai sensor delivered real frames; at that time it was not released and not part of any aggregate (released since RC2).
- **T40 integration branch `claude/t40-integration-1015` (2026-10-15, device-tested on the T40XP/sc830ai board):** further lift defect classes fixed (OEM stack frames, relocations, pointer-typed declarations, ISR loop stride); test application 24/0 and 10 minutes of streaming without an oops. Colour cast solved with `t40_gates_oem_offset=1 t40_gates_day_blc=1` (bin bypass flags read at the OEM offset, BLC kept active in day mode because GIB removes the black level behind the white-balance gains): colour-saturation index about 8 instead of 20. CDNS (`enable_cdns`), YSP (`t40_ysp_on`, with an init guard that removes the old YSP panic) and ADR (`t40_adr_on`) run as opt-in translations of the vendor code. Not in `next`, not released.
