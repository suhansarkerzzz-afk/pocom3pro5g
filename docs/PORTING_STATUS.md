# AxionOS camellia port — technical status

## 1. Target identity

ADB-reported device: `M2103K19PI`, product/vendor device `camellia`, boot SKU `camelliap`. This is the India POCO M3 Pro 5G variant. Do not confuse it with the Global POCO SKU `M2103K19PG` / `camellianp`, or Redmi Note 10 5G variants.

The common upstream tree supports five model identifiers with runtime hardware selection. Its maintainer states that the two India variants have not been independently tested. The port therefore needs real-device validation on this exact handset.

## 2. Source baseline

- AxionOS: `https://github.com/AxionAOSP/android`, branch `lineage-23.2`.
- Device tree: `https://github.com/cristidclxvi/android_device_xiaomi_camellia`, branch `lineage-23.2`.
- Kernel: `https://github.com/cristidclxvi/android_kernel_xiaomi_camellia`, branch `lineage-23.2`, 4.14.357-openela.
- Connectivity modules: `https://github.com/cristidclxvi/android_kernel_modules_xiaomi_camellia`, branch `lineage-23.2`.

AxionOS explicitly supports LineageOS-compatible device trees. Its device makefile integration requires `TARGET_DISABLE_EPPE := true` and inheriting `vendor/lineage/config/common_full_phone.mk`. AxionFx is optional; the proposed product enables it.

## 3. Product integration patch

`patches/0001-add-axion-product.patch` adds a separate `axion_camellia` product and lunch choice. It inherits the existing device product rather than replacing the LineageOS product. It sets the Axion flags before inheritance and uses the verified India POCO model as fallback identity.

Apply it from the root of the synced device-tree checkout only after validating the source revision:

```bash
git apply --check /path/to/pocom3pro5g/patches/0001-add-axion-product.patch
git apply /path/to/pocom3pro5g/patches/0001-add-axion-product.patch
```

**India fingerprint blocker confirmed:** device-tree runtime libinit correctly maps `camelliap` to POCO / M2103K19PI, but inherited `PRODUCT_BUILD_PROP_OVERRIDES` still pins the Global fingerprint `V14.0.6.0.TKSMIXM`. India stock firmware is `V14.0.6.0.TKSINXM`; exact India `BuildFingerprint` and `BuildDesc` still need extraction from the official factory image. Do not guess these values. See [AXION_PATCH_RISK_REVIEW.md](AXION_PATCH_RISK_REVIEW.md).

## 4. Android 16 / 4.14 kernel constraint

Android 16's BPF loader and `netd` expect a 5.10-level BPF feature set. The camellia 4.14 kernel source carries a Linux 5.10 BPF backport and the device product properties set `ro.bpf.kver_override=5.10.239`. Do not replace this kernel with an arbitrary stock 4.14 tree or remove the BPF compatibility work.

The device tree disables VINTF kernel-requirement enforcement because required `HAVE_MOVE_PMD` / `HAVE_MOVE_PUD` features do not exist in 4.14, and disables UFFD GC because the kernel lacks the needed userfaultfd support.

## 5. Device-tree items to preserve

The source tree contains extensive device-specific configuration for:
- MT6833 radio / IMS / VoLTE and modem profiles;
- Wi-Fi HAL structure compatibility, country-code handling and single-radio hotspot behavior;
- source-built Wi-Fi, Bluetooth, GPS and FM connectivity modules;
- SKU-selected panel, touch, fingerprint and camera hardware;
- MediaTek audio, Codec2, sensors, thermal and charging control;
- stock vendor VNDK 31 compatibility.

Do not simplify or replace `BoardConfig.mk`, `device.mk`, `proprietary-files.txt`, init scripts, sepolicy, SKU configuration or kernel module order without checking the reason each item exists.

## 6. Patches requiring Axion compatibility review

The device tree's `patches/README.md` lists patches to shared LineageOS repositories. These patches are not automatically applied by syncing the device tree. Before applying each patch:
1. Identify the exact Axion manifest revision of the target project.
2. Check whether the fix already exists upstream.
3. Run `git apply --check` against that exact checkout.
4. Adapt only when context differs; never force-apply blindly.
5. Build the affected module and keep a patch log.

Patch families include Wi-Fi HAL/configuration/hotspot behavior, LiveDisplay, Bluetooth controller quirks and reconnect handling, FM RDS LP64 structure, sensor vendor type handling, and MediaTek Codec2 dequeue-fence cleanup. Some patches are explicitly described by their author as needing an upstreamable/opt-in form; do not ship those globally without reviewing the scope.

## 7. India SKU behavior

The target SKU is `camelliap`. NFC is not present on this SKU; do not advertise or force-enable NFC. The device tree's runtime SKU identity logic should be preserved. The maintainer's notes say the India variants have not been independently tested, so successful boot on another camellia SKU is not sufficient proof.

## 8. Proprietary blobs and firmware

The device tree README says proprietary blobs are not included and must be extracted from stock MIUI 14 V14.0.6.0 using its `extract-files.py`. The build also uses a pinned MediaTek IMS repository and a dedicated clang r383902 toolchain for the 4.14 kernel. Use matching stock firmware/vendor files; do not substitute random firmware packages.

## 9. Build gate checklist

- [x] Sync manifest prepared for AxionOS 23.2 and camellia dependencies.
- [x] Separate Axion product patch drafted.
- [x] Patch syntax and hunk check passed against the exact upstream AndroidProducts.mk content fetched from the device-tree branch (temporary test checkout; not yet applied to a full synced source tree).
- [ ] Confirm product's India fallback fingerprint from stock firmware.
- [ ] Extract and validate proprietary blobs.
- [ ] Review every shared-repository patch against the current Axion revision.
- [ ] Complete a clean userdebug build.
- [ ] Inspect ZIP contents, boot image, AVB metadata and target assertions.
- [ ] Verify checksum.
- [ ] Flash only after a complete backup and a reviewed recovery procedure.
- [ ] Record real-device test results; never infer them from a successful compile.

## 10. Known install cautions from the device tree

The upstream camellia install guide says recovery is part of the boot image and the device has no separate recovery partition. It warns that `fastboot -w` does not correctly format userdata on this device; first installation requires formatting data from the bundled recovery. These instructions must be rechecked against the final Axion package before use.

## 11. Axion manifest compatibility review (2026-12-17)

A separate review is recorded in [AXION_MANIFEST_REVIEW.md](AXION_MANIFEST_REVIEW.md).

- Added `hardware/lineage/interfaces` because the device tree uses the LiveDisplay sysfs HAL, and `packages/apps/FMRadio` because `device.mk` explicitly packages `FMRadio`. Both use the `lineage-23.2` branch.
- Compared patch old-file blob IDs with the exact Axion `lineage-23.2` files for Wi-Fi, Bluetooth, Sensors, Codec2, LiveDisplay and FMRadio. All checked target files match their patch base IDs. This is source-base verification, not a local `git apply --check`.
- Bluetooth sniff-subrating and stray HCI-response fixes remain subject to device-scoped/opt-in review before inclusion.

- Axion's `default.xml` defines the `github`, `private` and `aosp` remotes; the current local manifest remote names are valid.
- The device-specific MediaTek/Xiaomi/kernel/IMS/clang dependencies are absent from Axion's default manifest and are supplied by the camellia local manifest.
- Axion's default manifest contains the Wi-Fi, Bluetooth, Sensors and frameworks/av patch target projects.
- It does not contain `hardware/lineage/interfaces` or `packages/apps/FMRadio`; the LiveDisplay and FM RDS patches are therefore blocked until their project sources are deliberately resolved.
- The Wi-Fi configure-chip patch is flagged by its maintainer as belonging in the MediaTek HAL wrapper layer; it must not be blindly applied to the framework.
- Bluetooth global-behavior patches need device-scoped/opt-in review before inclusion.

The review is manifest-level only. No full sync, patch application against checked-out source, compile, ROM package, flash or hardware test has been performed.


## 12. Patch and product risk review (2026-12-17)

A detailed source-level risk review is recorded in [AXION_PATCH_RISK_REVIEW.md](AXION_PATCH_RISK_REVIEW.md). Key blockers: the inherited Redmi/global fingerprint is not validated for M2103K19PI; the Wi-Fi configure-chip patch is in the wrong layer and must be investigated in the MediaTek wrapper; several shared patches require API, scope, and test review before application. No patches have been applied to a full synced Android source checkout.


Official India factory package identified for source-property/blob extraction (not for flashing): `camellia_in_global_images_V14.0.6.0.TKSINXM_20230922.0000.00_13.0_in_940393ef3c.tgz`, MD5 `940393ef3cb6e722b8953ad14247dc16`. Exact fingerprint extraction remains pending.
