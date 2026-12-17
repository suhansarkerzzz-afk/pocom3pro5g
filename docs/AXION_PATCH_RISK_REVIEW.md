# AxionOS camellia patch and product risk review

Date: 2026-12-17  
Target: POCO M3 Pro 5G India, M2103K19PI / camelliap  
Baseline: AxionOS lineage-23.2 (Android 16), camellia device tree lineage-23.2

## Findings from source inspection

### 1. India product identity: region value found, fingerprint still requires validation

The inherited `lineage_camellia.mk` pins the Global MIUI build identity (`V14.0.6.0.TKSMIXM`) while the target India firmware is `V14.0.6.0.TKSINXM`. The device-tree runtime libinit maps SKU `camelliap` to POCO / M2103K19PI, but that does not automatically correct the inherited fingerprint.

New evidence found on 2026-12-17:

- A public TWRP-generated camellia tree records the India build description as `camellia-user 12 SP1A.210812.016 V14.0.6.0.TKSINXM release-keys`. This is not the same as the Android 13 package metadata.
- A separate POCO device-tree fork, `lordgaruda/device_xiaomi_chameli`, sets:
  ```make
  PRIVATE_BUILD_DESC="camellia-user 13 TP1A.220624.014 V14.0.6.0.TKSINXM release-keys"
  BUILD_FINGERPRINT := POCO/camellia_p_in/camellia:12/SP1A.210812.016/V14.0.6.0.TKSINXM:user/release-keys
  ```
- The public POCO/camellia dump index identifies a build named `missi_phoneext4_global-user 13 TP1A.220624.014 V14.0.6.0.TKSINXM release-keys`.

**Important inconsistency:** the fork's BuildDesc identifies Android 13 / TP1A while its fingerprint identifies Android 12 / SP1A. The dump's build description supports the Android 13 build tag, but the exact India POCO fingerprint string has not been extracted directly from a complete stock image or independently corroborated. The TWRP-generated tree is a recovery tree, not sufficient evidence for the complete system fingerprint.

**Action:** do not blindly copy the fork's mixed BuildDesc/fingerprint pair into the Axion product. Obtain the actual `ro.build.fingerprint`, `ro.build.description`, and partition-specific fingerprint properties from the exact India factory package or a live stock M2103K19PI device. Then choose the correct system fingerprint for the ROM and preserve SKU-aware POCO identity. The Global-to-India region mismatch is confirmed; the final replacement strings remain blocked.

### 2. Wi-Fi configure-chip patch is at the wrong layer

The device-tree patch changes `packages/modules/Wifi/service/...` to continue after a failed `configureChip`. The device-tree maintainer explicitly says this workaround belongs in `hardware/mediatek/libwifi-hal-wrapper`, where MediaTek ABI quirks can be gated, not as a framework-wide behavior change.

**Action:** do not apply this framework patch. First inspect the exact Axion manifest and MediaTek wrapper source, then implement a narrowly gated MTK compatibility fix if the wrapper can safely distinguish the affected HAL.

### 3. Wi-Fi country-code fallback needs compile and behavior verification

The patch calls `mWifiNative.setChipCountryCode(country)` after the supplicant route fails. Its correctness depends on the exact Android 16 WifiNative API and callback/state semantics in the pinned Axion Wifi module.

**Action:** verify the method exists at the exact manifest revision; inspect whether the callback updates the same state in all failure paths; then run Wifi module unit tests and device logs. Do not apply based only on matching file blob IDs.

### 4. Bluetooth patch scope

- `bluetooth_a2dp_reconnect_after_profile_drop.patch`: strongest candidate for review; it changes shared profile retry behavior. Check upstream history and run Bluetooth host tests before inclusion.
- `bluetooth_mtk_sniff_subrating.patch`: maintainer says it disables behavior globally and is not upstreamable as written. Reject this form; require an opt-in device property/config.
- `bluetooth_mtk_stray_command_response.patch`: relaxes a deliberate HCI desynchronization assertion. Do not include by default; require device opt-in and test timeout/recovery behavior.

### 5. LiveDisplay patch requires cleanup

The current patch hardcodes the camellia sysfs path and enable value in a shared Lineage HAL build file, and forces SE enabled by default. The maintainer says the path/value should be passed through Soong config from the device makefile.

**Action:** refactor to device-provided Soong config variables, preserve default behavior for other devices, and test panel HBM enable/disable/readback on camellia.

### 6. Other shared patches

- `fmradio_rds_lp64_struct.patch`: narrowly fixes userspace/kernel ABI field widths; compile FMRadio arm64 and verify RDS read length against the kernel structure.
- `sensors_multihal_vendor_type.patch`: removes fatal checks for vendor sensor type 75. Verify payload size and sensor type mapping, then run sensor HAL tests; this is a shared framework behavior change.
- `codec2_mtk_dequeue_fence_leak.patch`: invasive bufferqueue wrapper and fence wait. Review fd ownership, timeout behavior, API compatibility and performance; run Codec2/MediaCodec playback tests for longer than the reported leak window.
- `wifi_softap_share_sta_channel.patch`: changes hotspot band selection and restart behavior. Check all new API signatures and run STA+AP tests on both 2.4 GHz and 5 GHz.

## Manifest review

Axion's default manifest includes `snippets/lineage.xml` and `snippets/axion.xml`. The Lineage snippet already provides `packages/apps/FMRadio`; the Axion snippet removes and replaces `hardware/lineage/interfaces` with the Axion remote. The local manifest must not add either path again; duplicate entries have been removed in commit `48ae45e`.

The Axion base manifest text inspected does not expose a MediaTek Wi-Fi wrapper project. The exact source provider and revision for `hardware/mediatek/libwifi-hal-wrapper` must be established before moving the configure-chip fix.

## Build-readiness gate

- [x] Axion and device-tree branches identified.
- [x] Local manifest XML and product patch syntax checked previously.
- [x] Device-specific patch sources inspected.
- [x] India firmware region/version identified.
- [x] Candidate India POCO build strings found in a separate device-tree fork and compared with public build metadata.
- [ ] Resolve Android 12 vs Android 13 mismatch in the candidate India BuildDesc/fingerprint pair from the exact factory image.
- [ ] Resolve the exact MediaTek Wi-Fi wrapper project and revision.
- [ ] Port/refactor only required patches against exact checked-out source revisions.
- [ ] Run `git apply --check` on a complete source checkout.
- [ ] Run relevant module/unit tests.
- [ ] Full clean Android 16 userdebug build.
- [ ] Inspect OTA assertions, AVB metadata, ZIP contents and checksums.
- [ ] Flash and validate on the exact M2103K19PI handset after backup.

## Environment limitation

The official India fastboot package identified for extraction is `camellia_in_global_images_V14.0.6.0.TKSINXM_20230922.0000.00_13.0_in_940393ef3c.tgz`, MD5 `940393ef3cb6e722b8953ad14247dc16`. This package has not yet been extracted in the available workspace. Do not flash it merely to inspect build properties.

The current Linux workspace has insufficient disk/RAM for a full AOSP/Android 16 source sync and build, and direct GitHub DNS access is unavailable there. GitHub source review and repository documentation can continue, but no ROM build or boot test is claimed.
