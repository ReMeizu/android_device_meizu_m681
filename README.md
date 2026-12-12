# Meizu M3 Note (m681)

Device tree for the Meizu M3 Note (M681 board) for LineageOS 20.0.

## Specifications

| | |
| --- | --- |
| SoC | MediaTek MT6755 (Helio P10) |
| CPU | 8x Cortex-A53 |
| GPU | Mali-T860 MP2 |
| Display | 1080 x 1920 |
| Kernel | 4.9 prebuilt (`m681_49_defconfig`) |
| Shipped Android | 7.0 (Flyme 6.2.0.2A) |

## Status

- Treble product, vendor layout and compatibility configuration: present
- Boot with the current kernel: untested
- Display, touch, Wi-Fi, Bluetooth: untested
- SIM, LTE, calls: untested
- Camera, audio, sensors, fingerprint: untested
- GPS: untested
- SELinux: permissive

## Building

This is a standalone device tree. There is no complete public LineageOS 20
manifest for `m681`. In a LineageOS 20.0 checkout, place this branch at
`device/meizu/m681` and supply the matching dependencies below.
The [public manifests](https://github.com/ReMeizu/android_local_manifests_meizu)
cover other product configurations.

The build also needs the prebuilt kernel at
`device/meizu/m681/prebuilt/Image.gz-dtb` and the legacy MediaTek framework
and HAL adaptations for this platform.

```sh
source build/envsetup.sh
breakfast m681
brunch m681
```

More information: [ReMeizu](https://github.com/ReMeizu).
