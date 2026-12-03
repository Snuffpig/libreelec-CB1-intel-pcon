# Intel NUC 11 / DP-to-HDMI PCON Fork of LibreELEC CB1

This is a dedicated fork of [CroqueMr/libreelec-CB1](https://github.com/CroqueMr/libreelec-CB1) (currently based on **`R2.0.0`**) maintaining DisplayPort-to-HDMI protocol converter (PCON) support for Intel Gen11+ / Gen12 systems.

## What this fork adds

1. **Standard Dolby Vision over DP-to-HDMI PCON (`linux-9955-dp-pcon-dv.patch`, `linux-9984-dp-pcon-dv-bridge.patch`)**
   Standard (TV-led) Dolby Vision tunneling over an onboard DP-to-HDMI protocol converter on Gen11+ Intel graphics, plus `verified_bridge` support in `drm_dvbridge_validate_link()`. `linux-9955` also provides the single PCON board gate used by every patch below.
2. **HBR Bitstream Audio and 7.1 LPCM (`linux-9956-pcon-hbr-audio.patch`)**
   Fixes TrueHD 7.1 Atmos, DTS-HD MA, and multichannel LPCM playback across start, pause/resume, seek, stop/resume, HDR10 link retrains, and track switches on Intel Tiger Lake + Parade PS185 PCONs (500 ms bridge settle guard, explicit `ICT`/`EPT` reset on bridge resets for clean HBR re-entry, and automatic recovery from the Gen12 `0x65f20` audio backend fault).
3. **10-bit HDR10 Settle (`linux-9957-dp-pcon-hdr10-10bit-settle.patch`)**
   Tracks PS185 10-bit mode entry (`pipe_bpp >= 30`) and waits out the 2000 ms settle window, or schedules a 2050 ms post-settle link retrain, so the converter does not drop the HDR10 DRM InfoFrame when the output jumps straight from 8-bit to 10-bit HDR10. With the defaults below this jump, and so the retrain, is rare.
4. **10/12-bit YCbCr 4:2:0 at 4K50/4K60 for HDR and SDR (`linux-9958-dp-pcon-hdr10-420.patch`)**
   Enables `ycbcr420_passthrough` and VSC SDP `colorimetry_support` on PS185 PCONs and prefers 10/12-bit YCbCr 4:2:0 (the deepest the TV's EDID allows; 12-bit on the Bravia 7) over 8-bit RGB when 4K50/4K60 cannot fit in 10-bit RGB: for PQ (HDR10) and HLG, and by default also for plain SDR (`i915.pcon_sdr_420`), so a 4K60 GUI runs at 10/12 bpc.
5. **HDR fastset without unnecessary modesets (`linux-9986-dp-pcon-hdr-fastset.patch`)**
   When the output is already at 10 bpc or more and VSC colorimetry is unchanged, live HDR10/HLG metadata updates (`GMP 1 -> 1`) and same-gamut `HDR10 -> SDR BT.2020` (`GMP 1 -> 0`) are applied as a fastset (no TV resync or audio teardown). Enabling HDR10 from SDR (`GMP 0 -> 1`) or changing VSC colorimetry (`BT.2020 <-> BT.709`) takes a single full modeset so the PS185 updates both DRM and HDMI AVI InfoFrames (with no 2 s retrain when already settled at 10+ bpc) (`i915.pcon_hdr_fastset`).
6. **Read-Only Wire Telemetry (`CroqueMr/libreelec-CB1#340`, `CroqueMr/xbmc#117`)**
   * `linux-9985-cb1-output-format-telemetry.patch`, `nvidia-open-kernel-modules-9012-cb1-output-format.patch`, `nvidia-pascal-modeset-9011-cb1-output-format.patch`: expose read-only `CB1_OUTPUT_FORMAT` and `CB1_OUTPUT_BPC` connector properties.
   * `kodi-9997-wire-output-telemetry-and-scantype.patch`: wires the kernel output telemetry properties, scan type, and universal `Signal` (`SDR / BT.709`, `SDR / BT.2020`, `HLG / BT.2020`, `PQ / BT.2020`) into Kodi's PlayerProcessInfo / OSD.
7. **Pending Upstream Kodi Fixes (`kodi-9998`, `kodi-9996`, `kodi-9995`, `kodi-9994`, `kodi-9993`, `kodi-9992`)**
   * `kodi-9998-fix-swig-action-richcompare.patch` ([`xbmc/xbmc#30906`](https://github.com/xbmc/xbmc/pull/30906), the Piers backport of [`xbmc/xbmc#30822`](https://github.com/xbmc/xbmc/pull/30822)): fixes `xbmcgui.Action !=` comparisons under Kodi 22 SWIG `-builtin` (for example PM4K `OK` -> `Back` closing the OSD instead of stopping playback).
   * `kodi-9996-fix-audio-start-pts-interpolated.patch` ([`xbmc/xbmc#31007`](https://github.com/xbmc/xbmc/pull/31007), the Piers backport of [`xbmc/xbmc#30850`](https://github.com/xbmc/xbmc/pull/30850), merged to master on 2026-12-02): preserves interpolated audio start PTS for `PLAYER_STARTED` on MPEG-TS streams (e.g. UK Freeview HD `aac_latm`).
   * `kodi-9995-fix-hdr10-basic-async-overlay-refresh.patch` ([`CroqueMr/xbmc#157`](https://github.com/CroqueMr/xbmc/pull/157)): keeps DV-to-HDR10 Basic (`DVBRIDGE_MODE_HDR10_BASIC`) equal-PTS GUI overlay refreshes on the async presentation path so opening `o` / `DialogPlayerProcessInfo` or the Quick Select menu does not stall into `glFinish()` and a blocking atomic commit. On `R2.0.0` the patch also adds the same clause to the overlays' new `overlayRefresh` retry check (outside its `expansion` gate), so a `Busy` GUI rekey retry stays async too; this second hunk is not in the PR yet (see the [R2.0.0 follow-up](https://github.com/CroqueMr/xbmc/pull/157#issuecomment-7422623125)).
   * `kodi-9994-fix-native-dv-kernel-mode-parity.patch` ([`CroqueMr/xbmc#167`](https://github.com/CroqueMr/xbmc/pull/167)): matches `SupportsNativeDVOutput()` on `Backend::KERNEL` to the kernel's `1920x1080` / `3840x2160` rule, keeps `m_dvCapabilities.nativeDV` synced across mode changes, and uses current-mode `caps.nativeDV` for in-playback Quick Select menus so 720p modes grey out Dolby Vision instead of hitting `-EINVAL`.
   * `kodi-9993-fix-hdr10-to-dv-restore-hdr-metadata.patch` ([`CroqueMr/xbmc#168`](https://github.com/CroqueMr/xbmc/pull/168)): clears CB1's synthetic `HDR_OUTPUT_METADATA` snapshot on HDR10-conversion -> DV transitions and calls `SetHDR(nullptr)` when tearing down CB1 HDR10 conversion, preventing the TV from staying stuck in HDR10 after a failed DV activation.
   * **When to drop:** remove each patch (file and its entry in the `post_unpack()` loop in `packages/mediacenter/kodi/package.mk`, which applies them with `--fuzz=0` after the CB1 `cb1-v2` overlays) once the CB1 Kodi source (`CB1_KODI_SOURCE_COMMIT`) includes its upstream fix: `kodi-9998` (`#30906`), `kodi-9996` (`#31007`), `kodi-9995` (`#157`), `kodi-9994` (`#167`), and `kodi-9993` (`#168`). Left in place after that, `patch` fails on the already-applied fix and stops the build.

   * `kodi-9992-fix-ordinary-sdr-colorimetry-restore.patch` ([`CroqueMr/xbmc#170`](https://github.com/CroqueMr/xbmc/pull/170)): passes `picture != nullptr` as `nativeSDRShader` in `PrepareOrdinaryDVOutput()` across both GLES and GL GBM contexts so returning from DV or HDR10 conversion to ordinary SDR preserves `m_nativeSDRVideo` and restores `SDR BT.709` (`DV.SDROutputGamut` / `DV.SignalIntent`) cleanly.

## Verified hardware and support policy

* **Tested hardware:** Intel NUC 11 (`CM11EB*`: `CM11EBV58W` / non-vPro `CM11EB*`, Tiger Lake i5-1145G7) with onboard Parade PS185 DP-to-HDMI PCON feeding a Sony Bravia 7, eARC to a Samsung Q990F soundbar.
* **Other Intel Gen11+ PCON boards:** `i915.dv_pcon=-1` (default) enables the PCON stack on verified boards only. Other Intel Gen11+ / HDA DP-to-HDMI PCON boards can enable all of it (DV, HDR10 settle, 4:2:0, HDR fastset, HBR/LPCM audio) with `i915.dv_pcon=1`; `0` turns it all off. Note: the PS185's DPCD branch OUI reads all zeros, so boards are identified by DMI, not by the converter.
* **Maintenance:** Builds are compiled locally and published on a best-effort basis when upgrading personal hardware. GitHub Issues are open for PCON / `i915.dv_pcon` hardware and audio reports (please report general CB1 issues upstream at `CroqueMr/libreelec-CB1`).

## Kernel parameters

All are boot parameters (add them to the `APPEND` line in `/flash/syslinux.cfg` and the `linux` line in `/flash/EFI/BOOT/grub.cfg`). The defaults are the recommended, tested setup, so none of them need setting on a verified board.

| Parameter | Default | Meaning |
|---|---|---|
| `i915.dv_pcon` | `-1` | `-1` = PCON stack on allowlisted boards (`CM11EB*`), `1` = on for any Gen11+ PCON board, `0` = off (video **and** audio fixups). |
| `i915.pcon_sdr_420` | `1` | At 4K50/60, send SDR as 10/12-bit YCbCr 4:2:0 instead of 8-bit RGB (10-bit RGB does not fit HDMI 2.0). Keeps the GUI at 10+ bpc so HDR10 starts need no retrain. `0` restores 8-bit RGB SDR. Never applies to Dolby Vision or LLDV. |
| `i915.pcon_hdr_fastset` | `1` | Fastset live HDR metadata updates (`GMP 1 -> 1`) and same-gamut `HDR10 -> SDR BT.2020` (`1 -> 0`) when already at 10+ bpc with unchanged format and VSC colorimetry; `SDR -> HDR10` (`0 -> 1`) and `BT.2020 <-> BT.709` switches take a single full modeset so the PS185 updates DRM and AVI InfoFrames. `0` restores full modesets everywhere. Never applies to Dolby Vision or LLDV. |
| `i915.pcon_hdr_latch` | `1` | After a direct 8 -> 10-bit HDR10 entry, retrain the link once the 2 s PS185 settle window has passed (a full modeset). `0` disables it (the TV may then stay in SDR). |
| `i915.pcon_audio_recovery` | `1` | On a latched Gen12 audio backend fault (`0x65f20` bit 5), power-cycle the display (a visible blank and TV resync). `0` only logs the fault. |

Boot check: `dmesg | grep "PCON audio fixups enabled"` confirms the HDA side is active.

## How playback works with the defaults

* **GUI:** a 4K60 GUI runs as 10/12-bit YCbCr 4:2:0 (check with `modetest -c`: `CB1_OUTPUT_FORMAT` 4 = 4:2:0, `CB1_OUTPUT_BPC`). A 1080p GUI runs as 10/12-bit RGB and also works.
* **Starting an HDR10 film:** one modeset for the refresh/resolution change and HDR10 enablement (`GMP 0 -> 1`; one TV resync). Because the 4K60 4:2:0 (or 1080p) GUI is already settled at 10+ bpc, there is no 2 s `linux-9957` retrain, and live HDR metadata updates (`1 -> 1`) run as a fastset without interrupting HBR audio.
* **4K60 HDR10/HLG from a 4K60 GUI:** both run as 12-bit YCbCr 4:2:0 on the test TV (pipe bpp 36); `SDR -> HDR10` (`GMP 0 -> 1`) and `BT.2020 <-> BT.709` switches take one modeset so the PS185 updates DRM and AVI InfoFrames, while live HDR metadata updates (`1 -> 1`) and same-gamut `HDR10 -> SDR BT.2020` run as fastsets with no TV resync.
* **Stopping:** stopping an HDR10 film returns to the 10/12-bit GUI via a modeset (so the PS185 resets the AVI InfoFrame to BT.709); switching 4K60 HDR10 -> 4K60 SDR BT.2020 (e.g. via Quick Select) fastsets.
* **Dolby Vision:** unchanged (its own path, an 8-bit RGB tunnel; never uses the fastset or SDR 4:2:0). Stopping DV returns to the 10/12-bit GUI. Going **straight** from a DV item to an HDR10 item without passing through the GUI (playlists, "Up Next") is still a direct 8 -> 10-bit entry, which is what the `linux-9957` retrain (`i915.pcon_hdr_latch=1`) remains in place for.

## What we learned (troubleshooting notes)

These come from a long debugging session on a NUC 11 + PS185 + Bravia 7 + Q990F (eARC). They may help with other TVs and soundbars too.

* **Every full modeset is a TV resync, and eARC receivers dislike bursts of them.** Before `CModeChangeHold` and the 4:2:0 GUI, every HDR10 start was two full modesets about 1-2.5 s apart (mode change, then either Kodi's separate HDR-enable commit or the `linux-9957` retrain), each tearing down display audio and restarting the HBR bitstream. After a session of those the Bravia -> Q990F link could drop to **legacy ARC** or wedge the soundbar's DTS decoder. An Amlogic player on the same TV never triggered it.
* **How `linux-9958` and `linux-9986` split the work:** CB1's `CModeChangeHold` holds the start/stop mode change so the refresh/resolution change and HDR10 combine into one commit. `i915.pcon_sdr_420=1` (`linux-9958`) does the heavy lifting on normal HDR10 starts by keeping the 4K60 GUI at 10/12-bit, eliminating `linux-9957`'s 2 s retrain modeset. `linux-9986` (`i915.pcon_hdr_fastset=1`) is a narrower refinement that avoids resyncs on live HDR metadata updates (`GMP 1 -> 1`) and same-gamut `HDR10 -> SDR BT.2020` (`1 -> 0`), while deliberately letting `GMP 0 -> 1` and `BT.2020 <-> BT.709` switches modeset cleanly.
* **Spotting legacy-ARC fallback:** the TV shows DTS-HD / DTS:X / TrueHD, but the soundbar is silent, while Dolby Digital Plus still plays. **TrueHD silent too = the link fell back to legacy ARC.** The soundbar may still report `E_ARC`. Fix: power the TV and soundbar off and on **together** (a shared switch works well). Turning eARC off on the TV gives sound in the meantime.
* **Spotting a wedged soundbar DTS decoder:** TrueHD plays but DTS-HD stays silent, while the PCON is still sending DTS-HD (the TV shows it). Starting other content and coming back usually clears it; otherwise power-cycle the soundbar.
* **The Gen12 audio fault (`0x65f20` bit 5)** shows in `dmesg` as `Gen12 display audio fault latched`. Once latched, the audio backend outputs nothing until **every** display pipe is switched off: resetting only display audio and the HDA controller, or retraining the active pipe, was tested and does not clear it. So the recovery power-cycles the display (one blank/resync). The first start after a recovery may be silent; the next one plays normally. With the defaults it is rare and was only seen on the HBR -> PCM switch at stop.
* **Why the GUI bit depth matters:** the PS185 drops the HDR10 InfoFrame if HDR arrives within ~2 s of the output first going 10-bit; the retrain works around that but is itself a full modeset. A 10+ bpc GUI avoids the 8 -> 10-bit jump and the 2 s retrain entirely. Re-sending the HDR InfoFrame without a modeset straight after an 8 -> 10-bit jump does **not** work (the TV stays SDR).
* **PS185 fastset limits (`GMP 0 -> 1` and `AVI BT.2020 -> BT.709`):** verified via Quick Select `DV -> HDR10 -> SDR -> HDR10` on both 4K24 RGB and 4K60 4:2:0 — the PS185 drops HDR10 on a live `GMP 1 -> 0` fastset, but: (1) it will not re-latch HDR10 from a live `GMP 0 -> 1` fastset without a modeset, and (2) without a modeset it does not reset its HDMI AVI InfoFrame colorimetry from `BT.2020` back to `BT.709`, leaving the TV in SDR BT.2020 with oversaturated skin tones. `linux-9986` therefore fastsets only when VSC colorimetry is unchanged and `GMP` is not turning `0 -> 1`, while both `SDR -> HDR10` and `HDR10 -> SDR BT.709` take a single clean modeset.
* **Useful checks:**
  * `dmesg | grep -E "PS185|audio fault|resync"` shows settle windows, retrains, fastsets and audio faults.
  * The Kodi log (`/storage/.kodi/temp/kodi.log`) shows `OnLostDisplay`, passthrough sink opens (`AES0=0x06` = bitstream, `0x04` = PCM) and `DVBridge signal ... hdr_value`.
  * Detailed tracing: `echo 0x4 > /sys/module/drm/parameters/debug` plus dynamic debug for `snd_hda_codec_hdmi` / `snd_hda_codec_intelhdmi` (add `log_buf_len=16M` to the boot line first).

## Known limitations

* A Gen12 audio fault can still occasionally latch on the HBR -> PCM switch at stop; recovery costs one resync on the GUI and possibly one silent start.
* Some soundbars' DTS-HD decoders can lose lock after a seek inside a DTS-HD stream; changing content usually recovers it. Kodi's *Keep audio device alive* setting may help but is untested.
* **4K50/60 SDR goes out as 10/12-bit YCbCr 4:2:0** (`i915.pcon_sdr_420`, default on) instead of 8-bit RGB. HDMI 2.0 cannot carry 10-bit full-colour RGB at 4K60, so at that refresh rate the choice is either 8-bit full colour or 10/12-bit 4:2:0. Bit depth goes up (8 -> 10/12-bit); colour resolution goes down: one colour sample per 2x2 pixels, i.e. 1920x1080 colour at 4K, while brightness stays at full 3840x2160. We think this is a clearly worthwhile trade, because it is what lets an HDR10 start avoid the extra retrain and audio interruption (see above).
  * **SDR video at 4K50/60: changed, and arguably better.** Video is stored as 4:2:0, so it never had more colour detail than is now sent. Previously the GPU enlarged the colour to full resolution itself and cut 10-bit sources to 8-bit; now the native 4:2:0 signal goes to the TV, which does the colour enlargement with its own (usually better) video processing, and 10-bit sources keep their bit depth.
  * **4K60 GUI: the one real limitation, and why it is small.** Kodi draws the GUI with full colour resolution, so here 4:2:0 does discard something, but very little in practice:
    * Kodi's default artwork cache is capped at 1080 lines (`imageres`/`fanartres` 1080 in `advancedsettings.xml`), skins are laid out at 1920x1080, and add-ons such as PM4K fetch backgrounds at 1920x1080. That artwork never had more than 1080p colour detail, so it loses nothing.
    * Every element keeps the colour detail it would have on a 1080p TV, plus full 4K brightness detail. Sharpness lives in brightness, so text and edges stay sharp.
    * The honest limitation: detail finer than 1080p *in colour* is lost. That means coloured text and thin coloured lines (focus outlines, progress bars) have their colour edges at 1080p resolution, and posters fetched above 1080p (e.g. PM4K's poster scaling) keep their extra detail in brightness only. White or grey text is unaffected. On the test TV the 4:2:0 GUI was indistinguishable from RGB at normal viewing distance, and the 10/12-bit output reduces banding in dark, blurred backgrounds.
  * **Not affected:** film modes (4K 23.976-30 and all 1080p/720p) still go out as full-colour RGB at 10/12-bit; 4K50/60 HDR10/HLG was already 10/12-bit 4:2:0; Dolby Vision uses its own path.
  * If your TV does show soft coloured text in the GUI and that bothers you more than the extra resync, set `i915.pcon_sdr_420=0` (HDR10 starts from a 4K60 GUI then need the retrain again; a 1080p GUI avoids that).
* 4K50 <-> 4K59.94/60 refresh changes are always a full modeset.

## CB1 NScale attribution and licensing

**Developed by CroqueMr** (Copyright © 2026 CroqueMr).

The prebuilt `R2.0.0-pcon*` distribution images (`.tar` and `.img.gz`) bundle the unmodified **CB1 NScale** and **CB1 NScale Fast** runtime files under `/usr/share/cb1/external-upscalers/` (including `LICENSE`, `NOTICE.md`, and `PORTING.md`) extracted from the official `CroqueMr/libreelec-CB1` `R2.0.0` release (byte-identical to the R1.4.0 payload). These model files are licensed under [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/) with the additional technical porting permission in `PORTING.md`, and are kept outside this Git repository.
