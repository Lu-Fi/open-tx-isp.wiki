# Module parameters (RC1 highlights)

The complete list per SoC, with types, permissions and defaults, is in the [OpenIMP wiki: Module Parameters](https://github.com/Lu-Fi/openimp/wiki/Module-Parameters) and, generated from the sources, in [Module Parameters: complete list](https://github.com/Lu-Fi/openimp/wiki/Module-Parameters-All). Defaults on this page were checked by script against `next` on 2026-11-14. This page keeps the parameters that matter for RC1. Parameters are set on the module load line (thingino: `/etc/modules.d/*`) or, where the permission is `0644`, at run time under `/sys/module/<module>/parameters/` (module directory `tx_isp_<soc>`). Do not change bring-up and debug parameters in production.

| Parameter | SoC | Default | Meaning |
|---|---|---|---|
| `fcrop_upscale_pct` | T23, T31 (0644) | 100 on T31 since 2026-10-24 (0 before) | Percentage by which the front-crop geometry check tolerates an MSCA upscale; 0 = none, a too-small window is refused with -EINVAL. T23: upscaling up to 2.0 works, at 2.2 the MSCA stalled briefly and the crop was dropped without a reboot. The file exists only in drivers with the safe front-crop path, so an application can use it as a runtime marker. |
| `isp_bypass_graph` | T31 | 0 | 1 enables the vendor ISP bypass graph for the bypass sequence (link config 1, frame channel 0 fed raw from the VIC MDMA); default off. |
| `msca_scratch` | T23 (0644) | 1 | Park a kept MSCA output on a scratch area at STREAMOFF so the hardware never writes into freed buffers; 0 = off (first thing to try if a stop/start hangs). |
| `msca_keep_enabled`, `chan_stop_keep_input`, `msca_restart_skip`, `msca_session_release`, `msca_flip_skip_noop`, `chan_stop_drain`, `qbuf_cache_inv` | T23 | 2, 1, 1, 1, 1, 21, 1 | Stock-like stop/start behaviour of the MSCA and frame channels (the set that ran overnight with many application restarts). |
| `source_af` | T23 (0444) | 1 | AF statistics chain as in the stock module; 0 = off. No measurable CPU or interrupt cost. |
| `source_ae_oem` | T23 (0444) | 1 | AE lifted from the OEM module. |
| `t20_simple_ae` | T10, T20 (0444, load-time) | **0** since 2026-11-17 (1 before) | 0 runs the recovered vendor AE graph (the firmware thread never parks); 1 = bounded histogram AE (compact AE). `t20_simple_awb` (default 1) stays the compact AWB. |
| `isp_mmap_pool_kb` | T10, T20 (0444) | 0 | Optional V4L2-MMAP frame pool in KiB; OpenIMP uses USERPTR buffers from rmem and does not need it. |
| `qbuf_guard` | T20, T21, T23, T31, T41 (0644) | 1 | Reject QBUF buffers outside the rmem window. |
| `t41_af` | T41 (0444) | 0 | **Opt-in.** 1 turns the AF statistics block on (zone grid, AF interrupt, the two AF queries); 0 keeps it off and both queries answer EPERM. Counters `af_live`, `af_irqs`, `af_runs`, `af_bad_index`. Device-tested 2026-11-01 (30 min, 180/180 reads, 6 reload cycles, 0 oopses); default stays 0 until a longer soak. |
| `t41_msca_cfg_update` | T41 (0644) | **2** since 2026-10-13 | 2 (default) latches the MSCA output geometry with the output off (pairs with `t41_msca_stop_disable=1`), correct pictures, channel 1 up to 1920x1080 (the `SET_FMT` gate `t41_msca_ch1_max_w/h`); 1 latches after enable (the output-restart hang returns after a few cycles); 0 never latches (reset geometry, the earlier behaviour). |
| `t41_msca_stop_disable` | T41 (0644) | **1** since 2026-10-13 | 1 switches a stopped MSCA output off and waits for its frame (stock behaviour); 0 hangs within a few restart cycles once the geometry latches. |
| `t41_msca_ch1_max_w`, `t41_msca_ch1_max_h`, `t41_msca_live_max_w`, `t41_msca_live_max_h` | T41 (0644) | 1920, 1080 | Largest channel 1 size `SET_FMT` accepts (0 = no limit) and the largest output that AutoZoom / mask / scaler level reprogram while streaming. |
| `t41_msca_latch_timeout_ms` | T41 (0644) | 300 | Wait for the geometry latch; counters `msca_latch_timeouts` etc. are read-only. |

T10/T20: there is no parameter for the `isp-m0` gain cap; `/proc/jz/isp/isp-m0` ("MAX SENSOR analog gain") reports the value the AE really reaches.

## Added after RC1 (released in RC2/RC3)

| Parameter | SoC | Default | Meaning |
|---|---|---|---|
| `fcrop_upscale_pct` | T23, T31 | 100 (T31) | Clamped to 100 (2.0x): 150 % hard-hung a T31. Default 100 since 2026-10-24 so the front crop enlarges up to 2.0x like the vendor. |
| `t40_dmsc_follow` | T40 | 1 | Demosaic block follows the night bank and total gain. |
| `bcsh_user_full` | T40 | 1 | CSC gamut 4 (user tables) and the BCSH user CCM copy the whole tables into both WDR halves (stock: only the first word of each). `0` = stock behaviour. Host-tested, not yet run on a camera. |
| `t40_ev_follow` | T40 | 1 | AE exposure value fanned out to defog/ADR/CCM/BCSH; 0 = frozen (A/B). |
| `t40_clm` | T40 | 1 | CLM colour LUT (TOP bit 16) from the bank flag with the vendor colour-temperature follow-up; 0 = CLM bypassed. |
| `t40_force_bypass`, `t40_force_active` | T40 | 0 (0644) | Bit masks over the TOP word (bit 19 = CDNS, 17 = YSP, ...): force a unit off / on against the tuning bank flag. Since 2026-11-04 CDNS follows the bank flag like the vendor (no `enable_cdns` opt-in needed); bit 19 of these two overrides it. |
| `t40_c2_flip` | T40 | 0 | Sensor flip via the register profile; off like the vendor. |
| `t40_csc_unsafe` | T40 | 0 | Re-enables the lifted 92-byte CSC path (do not use). |
| `t40_adr_ev_shift` | T40 | 0 | EV scale fed to the ADR chain (diagnosis). |
| `t40_dqbuf_wait_ms` | T40 | 0 | Blocking wait (ms) of the frame-channel DQBUF; 0 = poll like before (off). |

| `msca_flip_state` | T23, T31 (0444) | - | Read-only bit mask of who flips each axis (1 sensor_h, 2 sensor_v, 4 isp_h, 8 isp_v). |
| `t23_runtime_trace`, `t40_runtime_trace`, `t41_runtime_trace` | T23, T40, T41 | 0 | 1 logs the bring-up and progress notes that are silent by default (non-zero `ret=`/`fail=` notes are always logged). The T40 one is writable at run time. |
| `t41_wdr_fusion_unsafe` | T41 | 0 | The unrecovered WDR fusion body is refused unless set to 1 (it writes past the module data). |
| `t41_defog` | T41 | 1 | Translated defog chain; on by default since 2026-10-24 (its tables were wrong before, which drew a diamond lattice). 0 disables it. |
| `t41_proc_watch` | T41 | 1 | Report-only watcher for the `/proc/jz/isp` entries; counters `proc_watch_hits` / `proc_watch_rb_hits`. |
| `t41_msca_enable_at_frame` | T41 | 0 | Diagnostic with `t41_msca_cfg_update=2`: enable a latched output at the next ch0 frame-done instead of mid-frame. |

## Added or changed after RC2 (`next`, verified against the sources)

Full list per SoC: [OpenIMP wiki: Module Parameters](https://github.com/Lu-Fi/openimp/wiki/Module-Parameters).

| Parameter | SoC | Default / perm | Meaning |
|---|---|---|---|
| `isp_memopt` | T31 | **1** since 2026-10-25 (0444) | Smaller ISP memory layout (MDNS allocation 0x2f8740, fits `rmem=22M`); `0` loads the larger OEM layout. The common table above still lists the other SoCs (T41 1, T23 and T40 0; permission 0, not in sysfs). T32: MDNS memory ratio in 1/1000. |
| `t23_isr_enable` | T23 | masks sources 12, 13, 16 (0644) | ISP core interrupt enable word (core register 0xb0). Default drops three sources that raised an interrupt of their own once per frame and were only acknowledged (78 to 45 IRQ/s at 15 fps). `0xffffffff` = stock; takes effect at once while streaming. |
| `t31_isr_enable` | T31 | masks source 16 (0644) | Same for T31 (105.6 to 90.6 IRQ/s at 30 fps); `0xffffffff` = stock. |
| `t41_isr_enable` | T41 | array of 4 words (0644) | ISP IRQ enable words 0x40020, 0x40060, 0x400a0, 0x400b0; default: all but AF bit 6, all, LSC/BCSH frame-down bits 4+20, 0x3f (stock: all, all, all, 0x3f). |
| `isp_osd` | T23 | 1 (0644) | Write the ISP-drawn OSD pictures into the MSCA every frame; `0` only stores the requests (switch the hardware drawing off). Read-only counters `osd_commits`, `osd_busy_skips`. |
| `mdns_ref_hold` | T23, T41 | 0 (0644) | Bit mask holding the 3D-denoise reference weights at maximum: bit 0 weights 0x799c/0x7a6c, bit 1 fake/mv weights, bit 2 ratio words. For a user of the reference plane (OpenIMP test pattern mode 5 on T23 sets 7 = bits 0 to 2, #340; on T41 only bit 0 exists: it keeps the channel-0 reference gate, weight limits, age weights and ramps at 0xff while the register writer programs them, #103). 0 = unchanged behaviour, no cost. |
| `ae_speed` | T21, T23, T31, T40, T41 (runtime, sysfs) | 0; **T31: 1** since 2026-12-02 (#1104) | **oimp_ae_plus** (see [OIMP Plus](OIMP-Plus)): faster AE fall after a brightness rise (beyond the vendor, documented in Beyond-the-Vendor): 0 = bin values, 1 = T40-equal fall step set (T31 light-box run: fall 1.04 s vs vendor 3.34 s, 0 % overshoot), 2 = fast (on T31 without the rise flash, #1126), 3 = custom `ae_speed_dn/_dnk/_min/_boost/_hist`, 4 = latency-compensated law (T31; elsewhere = 1, #1158). Sets 1 / 2 / 4 clamp the step factor to 0.5..1.5 and set the rise words (#1155); T31 hunting guard (#1156). |
| `ae_speed_trips` | T31 (read only) | 0 | **oimp_ae_plus**: how often the hunting guard put sets 1 / 2 / 4 back to the vendor words (#1156). |
| `ae_flicker_detect` | T21, T23, T31 (runtime, sysfs) | 0 | **oimp_flicker_plus** (see [OIMP Plus](OIMP-Plus)): 1 = run the T41 vendor mains-flicker detector on the AE zone means (observer only, #1161). |
| `antiflicker_auto` | T21, T23, T31 (runtime, sysfs) | 0 | **oimp_flicker_plus**: 1 = antiflicker AUTO: with antiflicker 50 / 60 Hz on, the integration time may go below one flicker period while no flicker is detected (runs the detector). |
| `ae_flicker_thr` / `ae_flicker_tol` / `ae_flicker_n` / `ae_flicker_hist` | T21, T23, T31 | 20 / 30 / 14 / 5 | **oimp_flicker_plus** detector tuning (T41 vendor values; n 1..15, hist 2..10). |
| `antiflicker_auto_hold` | T21, T23, T31 | 1500 | **oimp_flicker_plus**: AE runs AUTO stays on the flicker grid after a detection. |
| `ae_flicker_state` / `ae_flicker_figure` / `ae_flicker_raised` | T21, T23, T31 (read only) | - | **oimp_flicker_plus**: flag (1 = flicker), last detector figure, times the flag rose. |
| `gamma_ev_knot` / `gamma_ev_str` | T21, T23, T31 (runtime, sysfs) | 50 .. 81940 / all 255 | **oimp_gamma_plus** (see [OIMP Plus](OIMP-Plus)): ten EV knots (integration lines x gain) and gamma strengths 0..255 (T41 vendor law, #1163); all 255 = vendor LUT. |
| `gamma_ev_fixed` | T21, T23, T31 | 0 | **oimp_gamma_plus**: 1 = a user gamma curve stopped the EV law; write 0 to resume. |
| `gamma_ev_strength` / `gamma_ev_now` / `gamma_ev_updates` | T21, T23, T31 (read only) | - | **oimp_gamma_plus**: strength in the registers, last EV, LUT rewrites. |
| `dn_vis` | T31 (runtime, sysfs) | 0 | **oimp_dn_plus** (see [OIMP Plus](OIMP-Plus)): 1 = compute the IR-corrected visible-light figure from the AWB zones (#1162; observer, decides nothing). Tuning `dn_vis_min_g` (4), `dn_vis_sat_g` (250), `dn_vis_ir_rg` / `dn_vis_ir_bg` (IR point, Q10, 0 = unset). |
| `dn_vis_figure` / `_spread` / `_offset` / `_rg` / `_bg` / `_zones` / `_frames` | T31 (read only) | - | **oimp_dn_plus**: figure = max(spread, offset), Q10; under IR alone near 0, visible light raises it. |
| `awb_gw_fallback` | T31 (runtime, sysfs) | 0 | **oimp_awb_plus** (see [OIMP Plus](OIMP-Plus)): on a failed CT detection 1 = gray world, 2 = hold last, 3 = both; 0 = vendor static point (#1133, beyond vendor, merged 2026-12-03; T31 box results on [OIMP Plus](OIMP-Plus)). |
| `awb_ev_blend` | T31, T21, T23 (runtime, sysfs) | 0 | **oimp_awb_plus**: CT tables / CT prior blended over the EV like the T23 vendor (T23: mesh blend only); 0 = vendor hard switch. |
| `awb_sat_weight` | T31, T21, T23 (runtime, sysfs) | 0 | **oimp_awb_plus**: saturated zones weighed down, 1 = min/max, 2 = min/mean; 0 = vendor. |
| `awb_hold_last` | T10, T20, T30 (runtime, sysfs) | 0 | **oimp_awb_plus**: hold the last good point when no zone has mesh weight; 0 = vendor calibrated fallback point. |
| `t40_rmmod_skip_slake` | T40 | 0 (since 2026-12-02, #1128) | 0 = the stock slake runs on rmmod; 1 skips it (old behaviour). |
| `t41_vendor_ae` | T41 | 1 (0444) | Run the translated vendor AE per frame; `0` = safe AE controller (then `GetAeStatistics` keeps the raw-histogram reply). In a bring-up build (`TX_ISP_T41_BRINGUP_PARAMS=y`), `0` together with `t41_safe_ae_controller=0` used to select the lifted AE chain; that chain was removed as dead code (openimp #1114), so this pair now runs the translated vendor AE (load-time message, `t41_vendor_ae` reads 1). |
| `t41_ae_roi_stats` | T41 | 1 (0644) | Copy the ROI-window AE statistics per frame; the face AE (`SetFaceAe`) meters them. `0` = the face AE has nothing to meter. |
| `t41_proc_watch` | T41 | 1 (0444) | Report-only watcher for `/proc/jz/isp` entries. |
| `t40_ae_af_enable` | T40 | 1 (0644) | Antiflicker (`SetAntiFlickerAttr`) reaches the frame AE: integration time in whole half mains periods. `0` = off. |
| `t40_ae_api` | T40 | read-only (0444) | Diagnostic: AE API state and statistics sources. |
| `t40_defog_dn_cache_reset`, `t40_defog_trans_reset_all`, `t40_defog_motion_var` | T40 | 1 (0644) | Defog fixes over the OEM: drop the air-light/transmission caches on a day/night refresh; drop all 256 (not 180) transmission entries on an EV/strength change; motion weighting from the 5x5 window variance. `0` = OEM-exact (bit-identical to the vendor chain). |
| `adr_forced_blocked` | T40 | 0444 | Diagnostic: ADR chain forced-blocked state. |
| `t40_dmsc_day_follow` | T40 | 1 (0644) | With `t40_dmsc_follow` the DMSC chain also runs in day mode (OEM behaviour). `0` = static day block. |
| `t31_awb_impl` | T31 | 2 | AWB colour-temperature detection: 0 reference C, 1 fast C, 2 MXU2 (after a load-time selftest, fast C otherwise); all bit-exact. |
| `t31_mxu2_cpm` | T31 | 0444 | Information only: CPM 0x10000034 read by the selftest (not an MXU2 gate). |
| `fcrop_upscale_pct` | T23, T31 | T31 100, T23 0 (0644) | Front-crop upscale tolerance, clamped to 100 (2.0x per axis); larger windows are refused with `-EINVAL`. |
| `t40_ae_target_oem` | T40 | 1 (0644) | AE target over the bank EV nodes and the OEM zone / band / highlight metering, also the AeTargetComp scaling of the fallback path (#84, #232); `0` = the old fixed output-Y target 122. |
| `t40_ae_stats_src` | T40 | 0 (0644) | AE statistics source: 0 = the hardware AE zone statistics and RAW histogram while their interrupts run, else the sampled frame; 1 hardware; 2 frame grid. The frame AE meters the hardware statistics like the OEM since 2026-11-07 (#232); `t40_ae_api` line `oem` shows `hw=1`. |
| `t33_defog_pf` | T33 | 1 / 0644 | Per-frame defog like the vendor (irq 10 / event 3 / irq 47, #878); 0 = init-only path of before (device A/B). |
| `chan_done_cnt` (array) | T23 | 0444 | Per-channel frame-done counters (read-only diagnostics). |
| `ivdc_reinits`, `ivdc_fs_fixes`, `ivdc_bits_lost` | T23 | 0444 | IVDC direct-mode diagnostics: ring re-initialisations, frame-start guard fixes (#800), lost status bits. |
| `ivdc_fifo_cnt` (array) | T23 | 0444 | IVDC FIFO / DDR overflow counters; the vendor counter set is also in `/proc/jz/isp/isp-ivdc` (#4). |
| `t40_ae_hi_thr` | T40 | 0 (0644) | Bright band threshold of the OEM metering; 0 = the bank value (230 on the T40 bins). |
| `t40_ae_af_night_bin` | T40 | 1 (0644) | At night the frame AE uses the night bank's antiflicker words (sc830ai: off) unless `SetAntiFlickerAttr` came in night mode; `0` = the day setting at night. |
| `t40_ae_split_legacy` | T40 | 0 (0644) | `1` = the pre-#84 exposure split (IT cap on the rung below max_it, no re-split); 0 = the OEM split (IT on the highest rung, analog gain before ISP dgain, #225). Counter `t40_ae_split_moves` (0444). |
| `t40_ae_fine_trim` | T40 | 1 (0644) | OEM fine convergence of the frame AE (#239): when the coarse stages cannot move and the integration time sits at its ceiling, the ISP digital gain is trimmed toward target/luma (at most 1.08x per sample) until the linear luma is within the OEM tolerance. `0` = the old behaviour (A/B). `t40_ae_fine_trims` (0444) counts the moves. |
| `t40_ae_trade_sensor_gain` | T40 | 1 (0644) | The antiflicker rung trade models the gain the sensor applies (cached `alloc_again` table); `0` = the GC4653 ladder (#219 C1). |
| `t40_gamma_ev` | T40 | 1 (0644) | OEM gamma EV follow-up from the bin strength nodes (#204); `0` = fixed bin curve. Read-only `t40_gamma_ev_str`, `t40_gamma_ev_writes`. A no-op on sc830ai; on 7 of 37 shipped T40 bins it changes the picture with the exposure (vendor behaviour). |
| `cdns_thresh` | T40 | **256** (was 65536; bring-up builds only, 0644) | Chroma NR repack threshold, now the OEM `gain_thres` (#213). |
| `source_awb_lum_th` | T23 | 1 (0644) | Rewrite the AWB luminance threshold (0xb038) from the AE mean on every AWB interrupt like stock (#231 L3); `0` = the fixed start value. Counters `awb_lum_th_runs`, `awb_lum_th_last` (0444). |
| `source_awb_hlil_interval` | T23 | 1 (0644) | Run the HLIL AWB on every N-th AWB statistics interrupt. Default 1 = every interrupt like stock (#233, 2026-11-11; first convergence 0.59 -> 0.35 s); 4 = the old cadence for A/B runs. |
| `t41_raw_ring` | T41 | 1 (0644) | Serve the RAW ring controls 0x80000a7 / 0x80000a8 (`IMP_ISP_RAW_RwControl`); `0` answers -4090. Default 1 since 2026-11-11 (the reset after the first RDMA start was the RAW DMA frame-done handlers, fixed, #320). The VIC frame-done callback does not depend on it. A ring left enabled is stopped on release of the tuning fd. |
| `algo_get_wait` | T23 | 1 (0644) | Custom AE/AWB library statistics request (`IMP_ISP_SetAeAlgoFunc` / `SetAwbAlgoFunc`) waits up to 2 s for the next AE/AWB run instead of answering at once without data (stock behaviour, which makes the library thread spin at 100 % CPU). 0 = stock. Beyond vendor, user-approved. |
| `t40_defog_air_day` | T40 | 1 (0644) | Defog air light curve and output range always from the day bank, also in the night bank (the vendor keeps its day curve for values seen before the day-to-night switch). 0 = curve of the active bank. |
| `warn_stack` | T21 | 0 (0644) | `1` restores the vendor `dump_stack()` after every level >= 2 ISP message (extra: off by default). |
| `t20_ae_flip_guard` | T10, T20 | 1 (since 2026-11-11, beyond vendor) | Holds a one-step flip of the IQ AE-correction curve until the exposure moved 1/16 stop, so the picture does not cycle the ISP digital gain at such a brightness. `0` = vendor behaviour. |
| `t20_trace`, `t10_runtime_trace` / `t20_runtime_trace`, `t20_trace_events` | T10, T20 | not built (since 2026-11-06) | Bring-up traces, only with `TX_ISP_TRACE=y`; the 3.10 kernel refuses an unknown parameter, so remove them from load scripts. |
| `t40_dn_keep_awb1` | T40 | **0** since 2026-11-13 (0644) | `0`: AWB1 (TOP bit 6) follows the bank like the vendor night bank (the new TOP word is written before the AWB refresh at the switch, #332); `1` keeps AWB1 at the day-bank state at night (the pre-#332 behaviour). |
| `t40_dn_top_first` | T40 | 1 (0644) | Vendor order at a day/night bank switch: TOP first, AWB refresh on the new word (#332); `0` = the pre-#332 order. |
| `t40_ae_irq_event` | T40 | 1 (0644) | The AE runs on the hardware statistics interrupt like the vendor (the histogram interrupt pushes event 1, the event thread runs the AE pass, one step per interrupt, also without a frame consumer; #82); `0` = the earlier path (AE pass and sensor write from the channel frame-done). Read-only counters `t40_ae_ev_pushes`, `t40_ae_ev_push_fail`, `t40_ae_ev_runs`. |
| `t40_ae_oem_step`, `t40_ae_every_frame` | T40 | 1, 1 (0644) | The frame AE takes the OEM exposure step (continuous analog gain from the sensor's own allocator, then ISP digital gain; #483) on every AE frame; `t40_ae_oem_step=0` = the old fixed gain-stage ladder, `t40_ae_every_frame=0` = a step on the 3-frame samples only. Counters `t40_ae_oem_steps`, `t40_ae_oem_allocs`, `t40_ae_only_runs`. |
| `t40_ae_dg_delay`, `t40_ae_sensor_fd`, `t40_ae_report_lag` | T40 | -1, 1, -1 (0644) | Loop-delay switches of the frame AE (#412, #474): ISP digital-gain write delay (-1 = like the OEM, from the bank depth; 0 = at once), when the sensor part of a step is written (1 = at the end of the AE pass that decided it, like the OEM frame-done worker, loop delay 3 AE frames; 2 = the older pending queue, loop delay 4; 0 = at once from the AE work, more overshoot), and the exposure that `isp-m0` / `GetExpr` report (-1 = the step decided bank depth + 1 AE frames ago like the OEM, 0 = the last decided step). Debug and A/B. |
| `t40_ae_isp_dgain_max_bin` | T40 | 1 (0644) | The ISP digital-gain ceiling of the AE comes from the live tuning bank (AE limit block, `tisp_ae_sensor_inform` "Long max isp dg"; sc830ai: day 5x, night 4x) instead of the fixed `ae_isp_dgain_max`; `0` restores the parameter. Read-only `t40_ae_isp_dgain_max_now` shows the ceiling in use (#483). |
| `t40_defog_trans_day` | T40 | 1 (0644) | Defog transmission of cell luma >= 180 from the day-bank levels, kept across EV and day/night changes like the OEM cache; `0` = the active bank for all luma (#332, #462). |
| `t41_raw_irq`, `t41_raw_sync`, `t41_raw_disable_ms` | T41 | 1, 1, 1000 (0644) | RAW ring (#320, #345): `t41_raw_irq` calls the RAW WDMA/RDMA frame-done callbacks from the ISR; `t41_raw_sync` writes the frame back from the CPU cache before the RDMA reads it; `t41_raw_disable_ms` is the longest wait for an RDMA frame done when the ring is disabled (`0` = the vendor, no limit). `t41_raw_trace` and `t41_raw_diag` are debug (log the first N ring calls, counters). |
| `ldc_irq`, `ivdc_irq`, `direct_mode` | T32, T33 (0444) | (in development; T33 on a module, T32 QEMU only) | Linux IRQ of the LDC (isp-m1, INTC 38) and of the IVDC (INTC 57); `direct_mode=1` routes channel 0 over the IVDC to the encoder. No device evidence (no T32/T33 camera). `aec_trace` (T33, 0644) logs the first N AE frames, `t32_isposd_trace` (0644) every ISP OSD request. |
| `direct_mode`, `ivdc_mem_line`, `ivdc_threshold_line`, `isp_memopt` | T23 (0444) | 0 | `direct_mode=1` sends frame channel 0 through the IVDC block to the encoder like the vendor module (`ivdc_mem_line` = ring height in lines, `ivdc_threshold_line` = lead threshold; `/dev/misc-ivdc` is registered). Own storage since #770: the lifted vendor code can no longer overwrite them; load-time values, read back from sysfs. Device-checked on a T23N (10 min main + sub + JPEG, no hang) |
| `sensor_mount_flip` | T23 (0444) | 0 | Flip the sensor driver applies by itself at init (bit 0 horizontal, bit 1 vertical); XORed into the flip the module sends to the sensor. `3` for the thingino sc2336 / sc2336p drivers (`shvflip=1`). Needed for a picture equal to the memory mode when flips are used (#787) |
| `ivdc_frames` | T23 (0444) | counter | Channel 0 frames completed at the ISP frame start in direct mode |
| `t33_calgo_wait_ms` | T33 (0644) | 500 | Longest wait of a custom AE / AWB library get for the next statistics frame, then EAGAIN (openimp #805, beyond vendor: the vendor module has no algorithm behind these commands) |
| `ivdc_test_reset_timeouts` | T32, T33 (0644) | 0 | Test only: the next N IVDC reset waits time out; with 2 the stream-on fails with -110 (openimp #756) |
| `srbc_debug` | T33 (0644) | 0 | Log the CPM / SRBC state around the ISP reset (openimp #625) |
| `t20_ae_flip_guard` | T10, T20 | 1 (0644) | A one-step flip of the IQ AE-correction curve is held until the exposure moved 1/16 stop (beyond vendor, #267; T10 light box brightness p-p 0.65 -> 0.28); `0` = the vendor behaviour. |
| `frame_path` | T23 (read-only, load time) | 0 | 1 = the lifted vendor frame channel code (`/dev/framechanN`, pad events, core interrupt) instead of the default frame channels; not with `direct_mode=1` (#1173). Three error-path fixes beyond the vendor, see [Beyond the Vendor](Beyond-the-Vendor). |
| `fast_start` | T23 (read-only, load time) | 0 | 1 = kernel fast start: the vendor Zeratul prime of frame channel 0 right after the sensor module loads, so the first picture is ready earlier (first snapshot 459-470 ms vs 579-589 ms after module load on a T23 test camera). Implies `frame_path=1`, not with `direct_mode=1`, needs a matching OpenIMP `next`. In thingino: `BR2_ISP_PARAMS="fast_start=1"`. User page: [T23 fast start](https://github.com/Lu-Fi/open-tx-isp/blob/next/docs/T23_FAST_START.md) (#1173) |
| `init_vw`, `init_vh`, `nrvbs` | T23 (read-only, load time) | 0 = automatic | Size and buffer count of the primed channel 0 (else the vendor bootargs `init_vw=` `init_vh=` `nrvbs=`, else the sensor size and 2). Must equal the streamer's channel 0. Only used with `fast_start=1`. |
| `fs_chn0_paddr`, `fs_ncu_size` | T23 (read-only) | - | Layout of the primed channel 0 (physical address, NCU size); read by OpenIMP to adopt the buffers as its first pool (RVBMPool0). |
| `t41_vae_colour_ev` | T41 (0644) | 1 | CCM and BCSH follow the vendor AE exposure value per frame like stock (`tisp_ccm_ev_update`, `tisp_bcsh_ev_update`); 0 = off. Vendor-equal, not beyond vendor (#1178). |

**Build option (not a module parameter):** `TX_ISP_T30_OS=y` is the default for the T30 module since 2026-11-13 (#274, #487): the recovered unit is built at `-Os` like the common objects (loaded size about 343 KB against about 628 KB at `-O0`, vendor about 348 KB; device-tested on the T30X, 35 min soak); `TX_ISP_T30_OS=n` builds the old `-O0` unit. `build_local.sh` defaults the build id to `local` (a short id, so a local module gets the firmware layout).

`t40_oem_ae` was removed together with the unused lifted OEM AE. Since 2026-11-02 the T40 parameters `enable_clm`, `clm_*`, `isp_block_init_clm_ret`, `enable_oem_isr_lit`, `oem_isr_lit_cut`, `t40_vawb` and `t40_vendor_awb_process` are gone as well (their code paths are removed, issue 85); `t41_af` and `isp_bypass_graph` stay opt-in (default 0). The T32 driver (QEMU-tested only, no camera) has its own small set (`isp_irq`, `vic_irq`, `listen_timeout_ms`, `t32_trace`).
