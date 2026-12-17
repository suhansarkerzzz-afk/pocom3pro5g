# AxionOS 23.2 manifest compatibility review

Date: 2026-12-17

## Scope

Compared the AxionOS `lineage-23.2` `default.xml` against the camellia device-tree dependencies and the shared-repository patch targets. This is a manifest/path review only; it is not a full source sync or compile.

## Confirmed Axion manifest remotes

The Axion manifest defines all three remotes:
- `github`
- `private`
- `aosp`

Its default revision is `refs/heads/lineage-23.2`. The local manifest's use of `github` and `aosp` is therefore valid.

## Camellia dependencies not present in Axion default.xml

These paths are not in Axion's default manifest and must be supplied by the local manifest or another explicit dependency mechanism:
- `device/mediatek/sepolicy_vndr`
- `hardware/mediatek`
- `hardware/xiaomi`
- `vendor/mediatek/ims`
- `kernel/xiaomi/camellia`
- `kernel/xiaomi/vendor`
- `prebuilts/clang/host/linux-x86-r383902`

The current `local_manifests/axion_camellia.xml` includes these projects. The source tree's own README documents the same dependency repositories and pinned IMS / clang revisions.

## Patch-target presence in Axion default.xml

| Patch area | Target path | Axion default manifest |
|---|---|---|
| Wi-Fi HAL/configuration/hotspot | `packages/modules/Wifi` | Present |
| Bluetooth controller / reconnect | `packages/modules/Bluetooth` | Present |
| Sensors vendor type | `hardware/interfaces` | Present |
| MediaTek Codec2 fence handling | `frameworks/av` | Present |
| LiveDisplay sysfs HAL | `hardware/lineage/interfaces` | Not present |
| FM Radio RDS JNI | `packages/apps/FMRadio` | Not present |

### Consequences

1. Wi-Fi, Bluetooth, sensors and Codec2 patch targets exist as projects in the Axion default manifest, but each patch still needs exact-revision `git apply --check` and duplicate-fix review.
2. The LiveDisplay patch cannot be applied until the correct Android 16 repository/path is identified and explicitly synced. Do not invent a project entry.
3. FMRadio is absent from the default manifest. The FM RDS patch is not build-relevant unless the ROM intentionally adds the FMRadio app project. Do not add it blindly.
4. The Wi-Fi configure-chip patch is described by the device-tree patch notes as belonging at the MediaTek Wi-Fi HAL wrapper layer, not as a broad framework workaround. Keep it out of the build until that integration is reviewed.
5. Bluetooth sniff-subrating and stray-command-response patches have global behavior implications. Their own patch notes recommend opt-in/device-scoped handling. Do not apply globally without adapting and testing.

## Axion product integration

Axion's README.mkdn confirms:
```make
TARGET_DISABLE_EPPE := true
$(call inherit-product, vendor/lineage/config/common_full_phone.mk)
```

It documents `TARGET_INCLUDE_AXFX := true` as optional. The current separate product patch follows the required integration and does not replace `lineage_camellia.mk`.

## Validation status

- [x] Axion manifest remotes/default branch inspected.
- [x] Device-tree local dependency paths compared with default manifest.
- [x] Patch target paths compared with default manifest.
- [x] Axion product integration guidance checked against README.mkdn.
- [x] Add missing LiveDisplay HAL and FMRadio projects to local manifest.
- [x] Compare old-file Git blob IDs for reviewed patches against Axion branch files; all checked targets match.
- [ ] Run local `git apply --check` for each patch in a full source checkout.
- [ ] Adapt or gate Bluetooth controller patches as device-scoped behavior.
- [ ] Full repo sync, build, package inspection and device validation.

## Important limitation

The available Linux workspace has insufficient disk/RAM for a full Android source checkout/build, and direct GitHub DNS access is unavailable there. GitHub connector reads were used for this review. No Android build, APK/ROM ZIP, flash or phone boot test has been performed.
