# AxionOS for POCO M3 Pro 5G (camelliap)

Unofficial device-port preparation for **POCO M3 Pro 5G India**.

| Item | Verified target |
|---|---|
| Model | M2103K19PI |
| Boot hardware SKU | `camelliap` |
| Device codename | `camellia` |
| SoC | MediaTek MT6833 / Dimensity 700 |
| AxionOS base | `lineage-23.2` (Android 16) |
| Device tree / kernel | `lineage-23.2` |

## Current status

- [x] Confirmed target identity from the user's ADB output.
- [x] Checked AxionOS 23.2 manifest and device-tree integration instructions.
- [x] Identified the maintained camellia Android 16 device tree, kernel and connectivity-module sources.
- [x] Added the source-sync manifest in `.repo/local_manifests/axion_camellia.xml`.
- [ ] Add and validate an Axion-specific product makefile.
- [ ] Adapt and dry-run the device-specific platform patches against Axion's exact source revisions.
- [ ] Extract the required proprietary blobs from matching stock MIUI 14 firmware/device.
- [ ] Run a full build and resolve compile errors.
- [ ] Test boot, radio/5G, Wi-Fi/hotspot, Bluetooth, camera, audio, sensors, fingerprint and charging on the India SKU.

**No ROM ZIP has been built or tested yet.** The India SKU is not confirmed by the device-tree maintainer's own hardware testing, so it must be treated as a test target, not as proven fully working.

## Source sync

This project targets the AxionOS `lineage-23.2` branch. Initialize the official Axion manifest first, then copy `local_manifests/axion_camellia.xml` into `.repo/local_manifests/` and sync.

See [Porting status and technical notes](docs/PORTING_STATUS.md) before building.

## Safety

- Keep the bootloader unlocked. Never relock it with a custom build signed using test keys.
- Back up all data before any device flashing.
- The camellia recovery has device-specific installation requirements; do not use generic TWRP/OrangeFox instructions.
- Do not flash a build until its target SKU, boot image and checksum have been checked.
