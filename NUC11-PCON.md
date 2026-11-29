# Intel NUC 11 / DP-to-HDMI PCON Fork of LibreELEC CB1

This is a dedicated fork of [CroqueMr/libreelec-CB1](https://github.com/CroqueMr/libreelec-CB1) (currently based on **`R1.2.0`**) maintaining DisplayPort-to-HDMI protocol converter (PCON) support for Intel Gen11+ / Gen12 systems.

## What this fork adds

1. **Standard Dolby Vision over DP-to-HDMI PCON (`linux-9955-dp-pcon-dv.patch`, `linux-9984-dp-pcon-dv-bridge.patch`)**
   Standard (TV-led) Dolby Vision tunneling over an onboard DP-to-HDMI protocol converter on Gen11+ Intel graphics, plus `verified_bridge` support in `drm_dvbridge_validate_link()`.
2. **HBR Bitstream Audio and 7.1 LPCM (`linux-9956-pcon-hbr-audio.patch`)**
   Fixes TrueHD 7.1 Atmos, DTS-HD MA, and multichannel LPCM playback across start, pause/resume, seek, stop/resume, HDR10 link retrains, and track switches on Intel Tiger Lake + Parade PS185 PCONs (including 500 ms bridge settle guard, explicit `ICT`/`EPT` reset on bridge resets for clean HBR re-entry, and automatic Gen12 `0x65f20` audio fault recovery).
3. **10-bit HDR10 Settle (`linux-9957-dp-pcon-hdr10-10bit-settle.patch`)**
   Tracks PS185 10-bit mode entry (`pipe_bpp >= 30`) and waits out the 2000 ms settle window (or schedules a 2050 ms post-settle link retrain) so the converter does not drop the HDR10 DRM InfoFrame when switching from 8-bit SDR to 10-bit HDR10.
4. **4K50/4K60 10-bit YCbCr 4:2:0 HDR10 (`linux-9958-dp-pcon-hdr10-420.patch`)**
   Enables `ycbcr420_passthrough` and VSC SDP `colorimetry_support` on allowlisted PS185 PCONs and prefers 10-bit YCbCr 4:2:0 over 8-bit RGB when 4K50/4K60 HDR10 cannot fit in 10-bit RGB.
5. **Read-Only Wire Telemetry (`CroqueMr/libreelec-CB1#340`, `CroqueMr/xbmc#117`)**
   * `linux-9985-cb1-output-format-telemetry.patch`, `nvidia-open-kernel-modules-9012-cb1-output-format.patch`, `nvidia-pascal-modeset-9011-cb1-output-format.patch`: exposes read-only `CB1_OUTPUT_FORMAT` and `CB1_OUTPUT_BPC` connector properties.
   * `kodi-9997-wire-output-telemetry-and-scantype.patch`: wires the kernel output telemetry properties and scan type into Kodi's PlayerProcessInfo / OSD.
6. **Pending Upstream Kodi Fixes (`kodi-9998`, `kodi-9996`)**
   * `kodi-9998-fix-swig-action-richcompare.patch` ([`xbmc/xbmc#30906`](https://github.com/xbmc/xbmc/pull/30906), the Piers backport of [`xbmc/xbmc#30822`](https://github.com/xbmc/xbmc/pull/30822)): fixes `xbmcgui.Action !=` comparisons under Kodi 22 SWIG `-builtin` (for example PM4K `OK` -> `Back` closing the OSD instead of stopping playback).
   * `kodi-9996-fix-audio-start-pts-interpolated.patch` ([`xbmc/xbmc#30850`](https://github.com/xbmc/xbmc/pull/30850)): preserves interpolated audio start PTS for `PLAYER_STARTED` on MPEG-TS streams (e.g. UK Freeview HD `aac_latm`).

## Verified hardware and support policy

* **Tested hardware:** Intel NUC 11 (`CM11EB*` (`CM11EBV58W` / non-vPro `CM11EB*`), Tiger Lake i5-1145G7) with onboard Parade PS185 DP-to-HDMI PCON feeding a Sony Bravia 7 (eARC to Samsung Q990F).
* **Other Intel Gen11+ PCON boards:** `linux-9955` defaults `i915.dv_pcon=-1` (verified boards only). Other Intel Gen11+ / HDA DP-to-HDMI PCON boards can enable the full PCON stack (DV, HDR10 settle, 4K60 4:2:0 HDR10, and HBR/LPCM audio) with a single kernel parameter: `i915.dv_pcon=1` (`-1` = `CM11EB*` auto [default], `0` = off).
* **Maintenance:** Builds are compiled locally and published on a best-effort basis when upgrading personal hardware. GitHub Issues are open for PCON / `i915.dv_pcon` hardware and audio reports (please report general CB1 issues upstream at `CroqueMr/libreelec-CB1`).
