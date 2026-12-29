# Intel NUC 11 / DP-to-HDMI PCON Fork of LibreELEC CB1

This is a dedicated fork of [CroqueMr/libreelec-CB1](https://github.com/CroqueMr/libreelec-CB1) (currently based on **`R2.3.2`**) maintaining DisplayPort-to-HDMI protocol converter (PCON) support for Intel Gen11+ / Gen12 systems.

## What this fork adds

1. **Standard Dolby Vision over DP-to-HDMI PCON (`linux-9955-dp-pcon-dv.patch`, `linux-9984-dp-pcon-dv-bridge.patch`)**
   Standard (TV-led) Dolby Vision tunnelling over an onboard DP-to-HDMI protocol converter on Gen11+ Intel graphics, plus `verified_bridge` support in `drm_dvbridge_validate_link()`. `linux-9955` also provides the single PCON board gate used by every patch below.
2. **HBR Bitstream Audio and 7.1 LPCM (`linux-9956-pcon-hbr-audio.patch`)**
   Fixes TrueHD 7.1 Atmos, DTS-HD MA, and multichannel LPCM playback across start, pause/resume, seek, stop/resume, HDR10 link retrains, and track switches on Intel Tiger Lake + Parade PS185 PCONs (500 ms bridge settle guard, explicit `ICT`/`EPT` reset on bridge resets for clean HBR re-entry, audio output switched on only once a stream is set up and running and off before it changes, automatic recovery from the Gen12 `0x65f20` audio backend fault as a safety net, and keeping bitstream audio muted after a link drop until it is set up again as bitstream).
3. **10-bit HDR10 Settle (`linux-9957-dp-pcon-hdr10-10bit-settle.patch`)**
   Tracks PS185 10-bit mode entry (`pipe_bpp >= 30`) and waits out the 2000 ms settle window, or schedules a 2050 ms post-settle link retrain, so the converter does not drop the HDR10 DRM InfoFrame when the output jumps straight from 8-bit to 10-bit HDR10. With the defaults below this jump, and so the retrain, is rare.
4. **10/12-bit YCbCr 4:2:0 at 4K50/4K60 for HDR and SDR (`linux-9958-dp-pcon-hdr10-420.patch`)**
   Enables `ycbcr420_passthrough` and VSC SDP `colorimetry_support` on PS185 PCONs and prefers 10/12-bit YCbCr 4:2:0 (the deepest the TV's EDID allows; 12-bit on the Bravia 7) over 8-bit RGB when 4K50/4K60 cannot fit in 10-bit RGB: for PQ (HDR10) and HLG, and by default also for plain SDR (`i915.pcon_sdr_420`), so a 4K60 GUI runs at 10/12 bpc.
5. **HDR fastset without unnecessary modesets (`linux-9986-dp-pcon-hdr-fastset.patch`)**
   When the output is already at 10 bpc or more and VSC colorimetry is unchanged, live HDR10/HLG metadata updates (`GMP 1 -> 1`) and same-gamut `HDR10 -> SDR BT.2020` (`GMP 1 -> 0`) are applied as a fastset (no TV resync or audio teardown). Enabling HDR10 from SDR (`GMP 0 -> 1`) or changing VSC colorimetry (`BT.2020 <-> BT.709`) takes a single full modeset so the PS185 updates both DRM and HDMI AVI InfoFrames (with no 2 s retrain when already settled at 10+ bpc) (`i915.pcon_hdr_fastset`).
6. **HDMI output in Player Info (`7.4/0101-drm-i915-pcon-output-state.patch`)**
   CB1 reports the HDMI output itself since R2.3.0, through `CB1_OUTPUT_STATE`. This one-line patch makes i915 report the format the converter sends to the TV instead of the one sent into the converter, so 4K60 shows as 4:2:0.
7. **Exact DisplayPort pixel clock (`7.4/0102-drm-i915-exact-dp-pixel-clock.patch`)**
   Linux rounds the ratio that generates the DisplayPort pixel clock, so the picture clock ran slightly off against the exact audio clock (about 0.098 ms a minute at 1080p 23.976 Hz, and in the other direction at 4K). This picks an exact link M/N ratio, no larger than before, on external DisplayPort outputs only, while keeping the existing ratio for panels and adapters that carry a kernel quirk. Submitted upstream to Linux (`[RFC PATCH] drm/i915/dp: Use an exact link M/N for the dotclock`); drop once merged into Linux.
8. **Generated custom tone curves on Intel CM11EB (`kodi-9999-pcon-6-cm11eb-curve-gpu.patch`)**
   On Intel CM11EB boards with `i915.dv_pcon` enabled (not `0`), Kodi detects the board automatically and raises the integrated GPU minimum frequency from 100 to 900 MHz while a generated custom tone curve is active, provided the current limits start at 100 MHz and allow 900 MHz. It restores 100 MHz when the curve is released, and recovers 100 MHz on the next Kodi launch after an abnormal exit. Other boards and custom GPU limits are left untouched. No helper script or configuration file is needed.
9. **GBM presentation latency (`kodi-9998-gbm-display-latency.patch`)**
   CB1 measures how many refreshes a picture takes. This patch counts them from the last vblank, as in [Kodi PR #31270](https://github.com/xbmc/xbmc/pull/31270) (merged upstream), and uses the queue depth on routes CB1 does not measure. Existing `<latency><delay>` offsets in `advancedsettings.xml` still apply.
10. **Playback fixes not in CB1 R2.3.2 yet**
    * `kodi-9999-native-width.patch` ([Kodi PR #31359](https://github.com/xbmc/xbmc/pull/31359)): keeps the native picture width when aspect rounding would otherwise trigger scaling.
    * `kodi-9999-pcon-1-bluray-clip-joins.patch` ([CB1 Kodi PR #227](https://github.com/CroqueMr/xbmc/pull/227), merged in CB1 after R2.3.2): prevents picture freezes at Dolby Vision clip joins on Blu-ray disc folders.
    * `kodi-9999-pcon-2-bluray-chosen-tracks.patch` ([CB1 Kodi PR #228](https://github.com/CroqueMr/xbmc/pull/228), merged in CB1 after R2.3.2): keeps the chosen audio and subtitle tracks when playing Blu-ray playlists directly.
    * `kodi-9999-pcon-3-upscaler-repeat.patch` ([CB1 Kodi PR #284](https://github.com/CroqueMr/xbmc/pull/284)): keeps shader-upscaled frames after a missed refresh instead of upscaling the same picture twice.
    * `kodi-9999-pcon-4-dv-edid-wait.patch` and `kodi-9999-pcon-5-edid-watchdog.patch` ([CB1 Kodi PR #285](https://github.com/CroqueMr/xbmc/pull/285)): waits up to 5 s (probing DisplayPort once a second and keeping the VAAPI decoder alive) if a TV drops its EDID briefly at a Dolby Vision start.
11. **R2.x integration**
    * **Changed on R2.3.2:** rebased onto CB1 `R2.3.2` (Linux 7.4, CB1 2.6). Dropped `0008-drm-cb1-displayport-range.patch` ([CB1 PR #694](https://github.com/CroqueMr/libreelec-CB1/pull/694)) and `kodi-9999-pcon-3-interlaced-upscaler-cadence.patch` ([CB1 Kodi PR #253](https://github.com/CroqueMr/xbmc/pull/253)), both now included in CB1 `R2.3.2`. Added `7.4/0102-drm-i915-exact-dp-pixel-clock.patch`, CM11EB generated tone curve GPU minimum (`kodi-9999-pcon-6`), NScale repeat (`kodi-9999-pcon-3`), and Dolby Vision EDID recovery (`kodi-9999-pcon-4` and `kodi-9999-pcon-5`).
    * **Added on R2.3.1:** backport of upstream CB1 PR #694 (now in R2.3.2). Our PCON output-state patch is numbered `0101` so it stays after CB1 patches.
    * **Dropped on R2.3.0:** our output telemetry (`linux-9985`, `kodi-9997` and the two NVIDIA patches), replaced by CB1's own version, and `kodi-9999-lookahead-startup-retry.patch`, which CB1 merged.
    * **Changed in `R2.2.1-pcon6`:** `linux-9956` prevents several common Gen12 audio faults during lossless HDR10 starts. Keep automatic recovery enabled for the remaining cases. `R2.2.1-pcon2` to `pcon5` were private test builds.
    * **Dropped in `R2.2.1-pcon1`:** `kodi-9996` and both `kodi-9999-577` patches. CB1 R2.2.1 includes the shader header fix and the Quick Select fixes from CB1 #593 and #594. CB1 now carries its Kodi overlays in its pinned source, so `package.mk` applies only the fork patches.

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

> **Leave Kodi menu output set to SDR on the PS185.** With `i915.pcon_sdr_420=1` (the default), the 4K60 SDR menu already keeps the converter at 10/12 bpc (12 bpc on the Bravia 7). Once the 2 s settle window has passed, HDR10 can start without a delayed link retrain interrupting bitstream audio.
>
> An HDR10 menu still requires a modeset when switching from 60 Hz to a 23.976 Hz film and can add a resync for SDR BT.709 playback. A TV-led Dolby Vision menu uses an 8-bit RGB tunnel, so starting HDR10 from that menu could trigger the settle window and retrain again.

* **GUI:** a 4K60 GUI runs as 10/12-bit YCbCr 4:2:0 (check with Player Info, under Output). A 1080p GUI runs as 10/12-bit RGB and also works.
* **Starting an HDR10 film:** one modeset for the refresh/resolution change and HDR10 enablement (`GMP 0 -> 1`; one TV resync). Because the 4K60 4:2:0 (or 1080p) GUI is already settled at 10+ bpc, there is no 2 s `linux-9957` retrain, and live HDR metadata updates (`1 -> 1`) run as a fastset without interrupting HBR audio.
* **4K60 HDR10/HLG from a 4K60 GUI:** both run as 12-bit YCbCr 4:2:0 on the test TV (pipe bpp 36); `SDR -> HDR10` (`GMP 0 -> 1`) and `BT.2020 <-> BT.709` switches take one modeset so the PS185 updates DRM and AVI InfoFrames, while live HDR metadata updates (`1 -> 1`) and same-gamut `HDR10 -> SDR BT.2020` run as fastsets with no TV resync.
* **Stopping:** stopping an HDR10 film returns to the 10/12-bit GUI via a modeset (so the PS185 resets the AVI InfoFrame to BT.709); switching 4K60 HDR10 -> 4K60 SDR BT.2020 (e.g. via Quick Select) fastsets.
* **Dolby Vision:** unchanged (its own path, an 8-bit RGB tunnel; never uses the fastset or SDR 4:2:0). Stopping DV returns to the 10/12-bit GUI. Going **straight** from a DV item to an HDR10 item without passing through the GUI (playlists, "Up Next") is still a direct 8 -> 10-bit entry, which is what the `linux-9957` retrain (`i915.pcon_hdr_latch=1`) remains in place for.
* **Quick Select DV -> HDR10 during a film:** also a direct 8 -> 10-bit entry, so it costs two TV resyncs: the switch itself, then the `linux-9957` retrain about 2.2-2.5 s later. Bitstream audio is muted across the retrain and comes back about 0.5 s after it (see the troubleshooting notes). `HDR10 -> DV` goes back to the 8-bit tunnel and needs no retrain.

## What we learned (troubleshooting notes)

These come from several long debugging sessions on a NUC 11 + PS185 + Bravia 7 + Q990F (eARC). They may help with other TVs and soundbars too.

* **Every full modeset is a TV resync, and eARC receivers dislike bursts of them.** Before `CModeChangeHold` and the 4:2:0 GUI, every HDR10 start was two full modesets about 1-2.5 s apart (mode change, then either Kodi's separate HDR-enable commit or the `linux-9957` retrain), each tearing down display audio and restarting the HBR bitstream. After a session of those the Bravia -> Q990F link could drop to **legacy ARC** or wedge the soundbar's DTS decoder. An Amlogic player on the same TV never triggered it.
* **How `linux-9958` and `linux-9986` split the work:** CB1's `CModeChangeHold` holds the start/stop mode change so the refresh/resolution change and HDR10 combine into one commit. `i915.pcon_sdr_420=1` (`linux-9958`) does the heavy lifting on normal HDR10 starts by keeping the 4K60 GUI at 10/12-bit, eliminating `linux-9957`'s 2 s retrain modeset. `linux-9986` (`i915.pcon_hdr_fastset=1`) is a narrower refinement that avoids resyncs on live HDR metadata updates (`GMP 1 -> 1`) and same-gamut `HDR10 -> SDR BT.2020` (`1 -> 0`), while deliberately letting `GMP 0 -> 1` and `BT.2020 <-> BT.709` switches modeset cleanly.
* **Spotting legacy-ARC fallback:** the TV shows DTS-HD / DTS:X / TrueHD, but the soundbar is silent, while Dolby Digital Plus still plays. **TrueHD silent too = the link fell back to legacy ARC.** The soundbar may still report `E_ARC`. Fix: power the TV and soundbar off and on **together** (a shared switch works well). Turning eARC off on the TV gives sound in the meantime.
* **Spotting a wedged soundbar DTS decoder:** TrueHD plays but DTS-HD stays silent, while the PCON is still sending DTS-HD (the TV shows it). Starting other content and coming back usually clears it; otherwise power-cycle the soundbar.
* **The Gen12 audio fault (`0x65f20` bit 5) on lossless HDR10 starts.** Look for `Gen12 display audio fault latched` in `dmesg`. The register is undocumented in the Intel material we found. These observations come from tracing on Tiger Lake with the PS185.
  * **What you saw:** the picture froze for about 0.9 s shortly after an HDR10 film started, the sound broke, and the picture hitched again about 3.5 s in. That was the recovery power-cycling the display, followed by the `linux-9957` retrain. Once the fault latches there is no sound until **every** display pipe is switched off. Resetting only display audio and the HDA controller, or retraining the active pipe, does not clear it.
  * **Who was affected:** on `R2.2.1-pcon1`, 20 of 23 HDR10 starts with TrueHD, DTS-HD MA or DTS:X froze. Dolby Vision starts (5) and HDR10 starts with Dolby Digital Plus or plain DTS (3) did not.
  * **Triggers seen on earlier builds.** Changing or tearing down the stream feeding a live output could latch the fault within about 2 ms. Traces caught it when
    * the converter's channel count or format changed, or was cleaned up;
    * the pin was moved to another converter;
    * a mode change took the link down just after the stream was unbound;
    * the output was on for a stream that the player opened but never started;
    * the output had been cut off abruptly and then came back on with another channel layout.
  * **Why HDR10 starts with lossless audio:** Kodi reopens its audio while the display is changing mode. The switch from stereo to an 8-channel bitstream then landed on an output that was still on. Both the stock driver and earlier versions of `linux-9956` did this.
  * **What changed in pcon6.** A mode change leaves the output off until the stream is set up and DMA is running. On a normal stop the driver unbinds the converter, gives it 10 ms to drain, then turns off the output before clearing the converter format.
  * **What did not work:** deferring only the channel count change still left 6 of 10 starts faulting. Leaving the converter set up when the stream closes made things worse, because the pin then moved to another converter with the output on.
  * **Result.** A stress test of 441 lossless HDR10 starts and stops across five films ran clean. Switching between audio formats still exposed faults. See [Audio checks for the next release](#audio-checks-for-the-next-release).
* **Films do not all start in the same order.** With most HDR10 films Kodi changes the display mode about 0.1 s in and opens the lossless stream after that. One test film opened its stream first, on every start, and changed mode 0.5 to 0.7 s in, so the mode change took down a live bitstream. Nothing in its streams explains this. Include such a film when testing audio changes.
* **Watch stops and idle time as well as starts.** Some faults latched at a stop or only showed up at the next start. Tests that looked at starts alone missed them.
* **Bitstream audio across a link retrain (fixed in `R2.1.0-pcon5`):** found with Quick Select DV -> HDR10 during DTS-HD MA and TrueHD Atmos (Profile 7 FEL) films.
  * **Sequence, from traces:** Kodi's own switch commit is clean (Kodi closes and reopens its audio itself, set up as bitstream, format `0x9817`). About 2.2-2.5 s later `linux-9957` retrains the link without Kodi knowing: i915 disables display audio, the ELD goes invalid and the HDA pin detaches while Kodi's stream keeps running. Kodi's audio prepares in that gap go down the detached-pin path and set the converter up as plain PCM (`0x1817`, no non-audio bit), because the bitstream flag is tied to the pin. About 0.25 s later the link is back and display audio is re-enabled. Kodi sees the device list change and reopens its audio as bitstream 30-450 ms after that.
  * **Before `pcon5`:** the pin was unmuted as soon as it reattached, so for 0.2-0.5 s DTS-HD or TrueHD reached the TV labelled as PCM. The TV then showed **2.0 LPCM** with no sound, and the soundbar could wedge too. It was intermittent: some switches survived the window. Switching back to DV did **not** clear it; stopping and restarting the film did (the fresh PCM -> bitstream start does a full bridge reset), and the soundbar sometimes needed a power cycle as well.
  * **Fix (`linux-9956`):** a bitstream pin that reattaches without valid hardware state stays muted until the next prepare sets it up as bitstream and unmutes it. A routine ELD refresh with valid state is unaffected, and PCM audio is unchanged. Cost: about 0.5 s of extra silence after the retrain.
  * **Verified:** 12 traced retrains on `pcon5-test` all kept sound; every `0x1817` setup happened only while the pin was detached. One earlier, untraced switch on the Profile 7 TrueHD film still left the TV on 2.0 LPCM, and could not be reproduced in many later attempts, so its cause is unknown.
  * **Why it was missed:** it needs a bitstream soundtrack playing while the kernel retrains on its own. Normal starts and stops no longer retrain (10-bit GUI), Kodi-driven switches reopen the audio themselves, and the failure is timing-dependent. The silent soundbar also looked like the known Q990F quirks below.
* **Spotting a wedged TV audio input:** the TV's audio info shows **2.0 LPCM** during a DTS-HD or TrueHD film and there is no sound, while Kodi is still passing the bitstream (`AES0=0x06` in the Kodi log). This is the TV, not the soundbar. Stop and restart the film to clear it.
* **Why the GUI bit depth matters:** the PS185 drops the HDR10 InfoFrame if HDR arrives within ~2 s of the output first going 10-bit; the retrain works around that but is itself a full modeset. A 10+ bpc GUI avoids the 8 -> 10-bit jump and the 2 s retrain entirely. Re-sending the HDR InfoFrame without a modeset straight after an 8 -> 10-bit jump does **not** work (the TV stays SDR).
* **PS185 fastset limits (`GMP 0 -> 1` and `AVI BT.2020 -> BT.709`):** verified via Quick Select `DV -> HDR10 -> SDR -> HDR10` on both 4K24 RGB and 4K60 4:2:0: the PS185 drops HDR10 on a live `GMP 1 -> 0` fastset, but: (1) it will not re-latch HDR10 from a live `GMP 0 -> 1` fastset without a modeset, and (2) without a modeset it does not reset its HDMI AVI InfoFrame colorimetry from `BT.2020` back to `BT.709`, leaving the TV in SDR BT.2020 with oversaturated skin tones. `linux-9986` therefore fastsets only when VSC colorimetry is unchanged and `GMP` is not turning `0 -> 1`, while both `SDR -> HDR10` and `HDR10 -> SDR BT.709` take a single clean modeset.
* **Useful checks:**
  * `dmesg | grep -E "PS185|audio fault|resync"` shows settle windows, retrains, fastsets and audio faults.
  * The Kodi log (`/storage/.kodi/temp/kodi.log`) shows `OnLostDisplay`, passthrough sink opens (`AES0=0x06` = bitstream, `0x04` = PCM) and `DVBridge signal ... hdr_value`.
  * Detailed tracing: `echo 0x4 > /sys/module/drm/parameters/debug` plus dynamic debug for `snd_hda_codec_hdmi` / `snd_hda_codec_intelhdmi` (add `log_buf_len=16M` to the boot line first, or stream it to a file with `journalctl -k -f -o short-monotonic`; LibreELEC's `dmesg` has no `-w`).
  * Reading an HDA trace: `hda_codec_setup_stream ... format=0x9817` is 8-channel 192 kHz HBR bitstream (DTS-HD MA, TrueHD); `format=0x1817` is the same layout set up as PCM. `HDMI: hinfo ... not registered` means the pin is detached (link down). `retraining link` and `post-settle HDR10 retrain complete` mark a `linux-9957` retrain.

## Known limitations

* A Quick Select switch from Dolby Vision to HDR10 during a film still costs two TV resyncs (the switch, then the `linux-9957` retrain) and about 0.5 s of extra silence with bitstream audio. The Q990F tolerated this throughout `pcon5` testing.
* Some soundbars' DTS-HD decoders can lose lock after a seek inside a DTS-HD stream. Changing content usually recovers it. Check for a kernel fault in `dmesg` before attributing silence to the decoder.
* **4K50/60 SDR goes out as 10/12-bit YCbCr 4:2:0** (`i915.pcon_sdr_420`, default on) instead of 8-bit RGB. HDMI 2.0 cannot carry 10-bit full-colour RGB at 4K60, so at that refresh rate the choice is either 8-bit full colour or 10/12-bit 4:2:0. Bit depth goes up (8 -> 10/12-bit); colour resolution goes down: one colour sample per 2x2 pixels, i.e. 1920x1080 colour at 4K, while brightness stays at full 3840x2160. We think this is a clearly worthwhile trade, because it is what lets an HDR10 start avoid the extra retrain and audio interruption (see above).
  * **SDR video at 4K50/60: changed, and on balance better.** Video is stored as 4:2:0, so 4:2:0 on the wire can still carry all the colour detail the source has. It is not the source's own 4:2:0 passed through, though: Kodi still renders each frame to full-colour RGB, and the display engine converts that back to YCbCr and reduces it to 4:2:0 for output (the PS185 only passes it on). The cost is one extra colour downsample in the NUC and upsample in the TV, which can soften the finest colour edges very slightly. In return, 10-bit sources keep their bit depth instead of being cut to 8-bit RGB. 4K50/60 HDR10 and HLG take the same path.
  * **4K60 GUI: the one real limitation, and why it is small.** Kodi draws the GUI with full colour resolution, so here 4:2:0 does discard something, but very little in practice:
    * Kodi's default artwork cache is capped at 1080 lines (`imageres`/`fanartres` 1080 in `advancedsettings.xml`), skins are laid out at 1920x1080, and add-ons such as PM4K fetch backgrounds at 1920x1080. That artwork never had more than 1080p colour detail, so it loses nothing.
    * Every element keeps the colour detail it would have on a 1080p TV, plus full 4K brightness detail. Sharpness lives in brightness, so text and edges stay sharp.
    * The honest limitation: detail finer than 1080p *in colour* is lost. That means coloured text and thin coloured lines (focus outlines, progress bars) have their colour edges at 1080p resolution, and posters fetched above 1080p (e.g. PM4K's poster scaling) keep their extra detail in brightness only. White or grey text is unaffected. On the test TV the 4:2:0 GUI was indistinguishable from RGB at normal viewing distance, and the 10/12-bit output reduces banding in dark, blurred backgrounds.
  * **Not affected:** film modes (4K 23.976-30 and all 1080p/720p) still go out as full-colour RGB at 10/12-bit; 4K50/60 HDR10/HLG was already 10/12-bit 4:2:0; Dolby Vision uses its own path.
  * If your TV does show soft coloured text in the GUI and that bothers you more than the extra resync, set `i915.pcon_sdr_420=0` (HDR10 starts from a 4K60 GUI then need the retrain again; a 1080p GUI avoids that).
* 4K50 <-> 4K59.94/60 refresh changes are always a full modeset.

## Audio checks for the next release

* **Exercise a format change.** On the NUC 11 + PS185, leave *Keep audio device alive* off and `i915.pcon_audio_recovery=1`. Start a film, select DTS-HD MA after about 2 s, play for 3 s, stop, wait 2 s, then start a 23.976 Hz HDR10 film with Dolby Digital Plus (E-AC-3). Play for at least 4 s, stop and allow 2 s at the menu. Check for a picture freeze or missing sound. The fault occurred with both the installed Kodi and an audio-alignment trial.
* **Count faults even when playback resumes.** Compare `dmesg | grep -E "Gen12 display audio (fault latched|resync complete)"` before and after. Record the number of transitions, startup and teardown faults separately, and whether each recovery reported `fault cleared`. Investigate any `STILL LATCHED` or repeated recovery. Include normal viewing as well as rapid switches.
* **Compare like with like.** With the `pcon6` kernel and the `v1.3.5` Kodi audio-alignment trial, the first E-AC-3 output enable faulted in 12 of 140 transitions in the initial run and 8 of 140 in an independent repeat. Two more faults in the first run followed a converter stream-tag clear while output was still on during teardown. All 22 cleared on the first recovery attempt. These counts apply to rapid switching on one setup. Glitch frequency during normal viewing is unknown.

**Why the existing timing stays in place.** An extra 50 ms wait before DMA looked promising for 41 rounds, then faulted twice in the next 19. The fault also occurred with both the final FIFO clear and the DP audio configuration rewrite omitted. Two apparent timing bands (4.5-5.2 and 8.4-8.8 ms after vertical blanking began) missed all eight faults in the independent run. Only four starts fell inside them. These results give no reason to add a delay, skip those writes or avoid particular scanlines.

## What may remain

**Seen in testing**

* **An intermittent Gen12 audio fault.** A lossless HDR10 film faulted once in the 58-check `pcon5` test, then started cleanly 103 times. On `pcon6`, switching from DTS-HD MA to Dolby Digital Plus reproduced the fault more reliably. Recovery can freeze the picture for about a second and interrupt sound. The underlying trigger remains open.
* **Recovery can give up.** After two failed attempts in a row it stops trying, so that it cannot blank the screen over and over. The sound then stays off until a reboot.

**Assumptions, not confirmed**

* **Possible contribution from mode changes.** i915 can change audio timing and invalidate the ELD while output is live. In both 140-transition runs, output was already off at entry to the last `hsw_audio_codec_disable` before each first E-AC-3 enable. ALSA also reproduced the fault at a fixed refresh rate without a preceding modeset. A modeset is therefore unnecessary for this failure.
* **Timing values.** The 10 ms, 50 ms and 500 ms waits were found by testing on one PS185. Another converter may need different ones.
* **Other hardware.** The `0x65f20` handling applies to display version 12 only and has only been tested on a Tiger Lake NUC 11. Whether other Intel generations have the same fault is not known.

**Not tested on this build**

* Turning the TV or soundbar off and on, or changing the TV input, during a film.
* Sleep and wake.
* A full-length film, and live TV.
* Quick Select from Dolby Vision to HDR10 during a film.

If it happens to you, please open an issue with the output of `dmesg | grep -E "PS185|audio fault|resync"`, the film's audio format and what you did just before.

## CB1 NScale attribution and licensing

**Developed by CroqueMr** (Copyright © 2026 CroqueMr).

The prebuilt `R2.3.2-pcon*` distribution images (`.tar` and `.img.gz`) bundle the unmodified **CB1 NScale** and **CB1 NScale Fast** runtime files under `/usr/share/cb1/external-upscalers/` (including `LICENSE`, `NOTICE.md`, and `PORTING.md`) extracted from the official `CroqueMr/libreelec-CB1` `R2.3.2` release. These model files are licensed under [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/) with the additional technical porting permission in `PORTING.md`, and are kept outside this Git repository.
