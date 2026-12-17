# AxionOS camellia patch and product risk review

Date: 2026-12-17  
Target: POCO M3 Pro 5G India, M2103K19PI / camelliap  
Baseline: AxionOS lineage-23.2 (Android 16), camellia device tree lineage-23.2

## Findings from source inspection

### 1. India product identity is not build-fingerprint validated

The inherited `lineage_camellia.mk` explicitly sets a MIUI 14 global build fingerprint:

```make
PRODUCT_BRAND := Redmi
PRODUCT_MODEL := M2103K19C
BuildFingerprint=Redmi/camellia/camellia:13/TP1A.220624.014/V14.0.6.0.TKSMIXM:user/release-keys
```

The Axion overlay sets the POCO / M2103K19PI build identity, and the device tree's runtime libinit correctly maps SKU `camelliap` to POCO / M2103K19PI. However, `PRODUCT_BUILD_PROP_OVERRIDES` still pins the **Global** fingerprint `V14.0.6.0.TKSMIXM`. Public firmware references confirm the India stock package is `V14.0.6.0.TKSINXM` (Android 13, September 2023 SPL), but I could not independently verify the exact India `BuildFingerprint` and `BuildDesc` strings from the factory image.

**Action:** region mismatch is confirmed; exact replacement values remain unverified. Do not guess them. Obtain/extract the official India factory image and read its build properties, then set the matching India fingerprint/build description. Keep runtime libinit SKU selection intact.

### 2. Wi-Fi configure-chip patch is at the wrong layer

The device-tree patch changes `packages/modules/Wifi/service/.../HalDeviceManager.java` to continue after a failed `configureChip`. The device-tree maintainer explicitly says this workaround belongs in `hardware/mediatek/libwifi-hal-wrapper`, where MediaTek ABI quirks can be gated, not as a framework-wide behavior change.

**Action:** do not apply this framework patch. First inspect the exact Axion manifest and MediaTek wrapper source, then implement a narrowly gated MTK compatibility fix if the wrapper can safely distinguish the affected HAL.

### 3. Wi-Fi country-code fallback needs compile and behavior verification

The patch calls `mWifiNative.setChipCountryCode(country)` after the supplicant route fails. Its correctness depends on the exact Android 16 WifiNative API and the callback/state semantics in the pinned Axion Wifi module.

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
- `sensors_multihal_vendor_type.patch`: removes fatal checks for vendor sensor type 75. Verify the payload size and sensor type mapping, then run sensor HAL tests; this is a shared framework behavior change.
- `codec2_mtk_dequeue_fence_leak.patch`: invasive bufferqueue wrapper and fence wait. Review fd ownership, timeout behavior, API compatibility and performance; run Codec2/MediaCodec playback tests for longer than the reported leak window.
- `wifi_softap_share_sta_channel.patch`: changes hotspot band selection and restart behavior. Check all new API signatures and run STA+AP tests on both 2.4 GHz and 5 GHz.

## Manifest review

The device product explicitly packages `FMRadio` and `vendor.lineage.livedisplay-service.sysfs`. The local manifest now includes FMRadio and Lineage interfaces. The Axion default manifest did not show a MediaTek Wi-Fi wrapper project in the inspected manifest text; the exact source provider and revision for `hardware/mediatek/libwifi-hal-wrapper` must be established before moving the configure-chip fix.

## Build-readiness gate

- [x] Axion and device-tree branches identified.
- [x] Local manifest XML and product patch syntax checked previously.
- [x] Device-specific patch sources inspected.
- [ ] Correct the inherited India model/fingerprint mismatch using verified stock firmware data.
- [ ] Resolve the exact MediaTek Wi-Fi wrapper project and revision.
- [ ] Port/refactor only the required patches against exact checked-out source revisions.
- [ ] Run `git apply --check` on a complete source checkout.
- [ ] Run relevant module/unit tests.
- [ ] Full clean Android 16 userdebug build.
- [ ] Inspect OTA assertions, AVB metadata, ZIP contents and checksums.
- [ ] Flash and validate on the exact M2103K19PI handset after backup.

## Environment limitation

The official India firmware reference lists fastboot package `camellia_in_global_images_V14.0.6.0.TKSINXM_20230922.0000.00_13.0_in_940393ef3c.tgz` with MD5 `940393ef3cb6e722b8953ad14247dc16`; use this exact region package as the source for extracting build properties and proprietary blobs. Do not flash it merely to inspect the fingerprint.

The current assistant Linux workspace has insufficient disk/RAM for a full AOSP/Android 16 source sync and build, and direct GitHub DNS access is unavailable there. GitHub source review and repository documentation can continue, but no ROM build or boot test is claimed.
