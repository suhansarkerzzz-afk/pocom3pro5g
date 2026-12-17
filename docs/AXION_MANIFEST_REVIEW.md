# AxionOS 23.2 manifest compatibility review

Date: 2026-12-17

## Scope

Compared AxionOS `lineage-23.2`'s main manifest and included snippets with the camellia device-tree dependencies and shared-repository patch targets. This is a manifest/path review only; it is not a full source sync or compile.

## Manifest structure verified

Axion's `default.xml` includes both `snippets/lineage.xml` and `snippets/axion.xml`.

- `snippets/lineage.xml` already supplies `hardware/lineage/interfaces` and `packages/apps/FMRadio`.
- `snippets/axion.xml` removes and re-adds `hardware/lineage/interfaces` from the Axion remote. Therefore the final project at that path is Axion's fork, not the LineageOS project entry.
- The local device manifest must not add either path again. The previous local entries duplicated paths already provided by the included manifest snippets and have now been removed.

## Camellia dependencies supplied by local manifest

These device-specific paths are not supplied by the Axion base manifest and remain in `local_manifests/axion_camellia.xml`:

- `device/xiaomi/camellia`
- `kernel/xiaomi/camellia`
- `kernel/xiaomi/vendor`
- `device/mediatek/sepolicy_vndr`
- `hardware/mediatek`
- `hardware/xiaomi`
- `vendor/mediatek/ims` (pinned commit)
- `prebuilts/clang/host/linux-x86-r383902` (pinned AOSP tag)

## Patch-target presence in Axion manifest

| Patch area | Target path | Axion manifest status |
|---|---|---|
| Wi-Fi HAL/configuration/hotspot | `packages/modules/Wifi` | Present via Axion snippet |
| Bluetooth controller / reconnect | `packages/modules/Bluetooth` | Present via Axion snippet |
| Sensors vendor type | `hardware/interfaces` | Present via Axion snippet |
| MediaTek Codec2 fence handling | `frameworks/av` | Present via Axion snippet |
| LiveDisplay sysfs HAL | `hardware/lineage/interfaces` | Present; Axion snippet replaces Lineage project |
| FM Radio RDS JNI | `packages/apps/FMRadio` | Present via Lineage snippet |

### Consequences

1. Patch target presence does not prove patch compatibility. Every patch still needs exact-revision source review and `git apply --check` in a full checkout.
2. The Wi-Fi configure-chip workaround belongs in the MediaTek Wi-Fi HAL wrapper layer, not as a framework-wide change. The wrapper's exact source project/revision and the correct device-scoped integration still need confirmation.
3. Bluetooth sniff-subrating and stray-command-response patches have global behavior implications. Do not apply globally without adapting and testing their scope.
4. LiveDisplay and FMRadio source projects are already supplied by Axion's included manifest snippets; do not add duplicate local project entries.

## Axion product integration

Axion's `README.mkdn` confirms:
```make
TARGET_DISABLE_EPPE := true
$(call inherit-product, vendor/lineage/config/common_full_phone.mk)
```

It documents `TARGET_INCLUDE_AXFX := true` as optional. The current separate product patch follows the required integration and does not replace `lineage_camellia.mk`.

## Validation status

- [x] Axion manifest remotes/default branch inspected.
- [x] Included Lineage and Axion snippets inspected.
- [x] Duplicate local entries for `hardware/lineage/interfaces` and `packages/apps/FMRadio` removed.
- [x] Device-specific dependency paths compared with the Axion base manifest.
- [x] Patch target paths compared with the Axion manifest and snippets.
- [x] Axion product integration guidance checked against `README.mkdn`.
- [ ] Run local `git apply --check` for each patch in a full source checkout.
- [ ] Adapt or gate Bluetooth controller patches as device-scoped behavior.
- [ ] Resolve exact MediaTek Wi-Fi wrapper project/revision and inspect its API.
- [ ] Full repo sync, build, package inspection and device validation.

## Important limitation

The available Linux workspace has insufficient disk/RAM for a full Android source checkout/build, and direct GitHub DNS access is unavailable there. GitHub connector reads were used for this review. No Android build, APK/ROM ZIP, flash or phone boot test has been performed.
