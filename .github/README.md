# Linux 4.9 for the ASUS ZenFone Max M1 (X00P / X00PD)

An **experimental** 4.9.337 kernel for the ASUS ZenFone Max M1 (ZB555KL, MSM8937 + PMI8940).
It is based on [danascape/linux-asus-X00P-4.9](https://github.com/danascape/linux-asus-X00P-4.9)
and runs with vendor blobs made for the stock 3.18 kernel.

> [!WARNING]
> This kernel has only been tested on one device. Back up your data and your boot partition first,
> and use it at your own risk.

## Status

Tested on an Android 10 custom ROM with 3.18 vendor blobs.

| Feature | Status |
|---|---|
| Boot, display, Wi-Fi, fingerprint, notification LED | Working |
| Touch | Working |
| Speaker, microphone, media playback | Working |
| Front and rear camera, photo and video | Working |
| Phone calls | Working |
| Bluetooth audio | Working |
| micro SD | Working |
| Suspend | Working |
| 4G data, Wi-Fi hotspot, wired headset playback | Working |
| GPS | Partly tested |

GPS receives satellite signals, but a position fix is not verified yet. Phone calls were tested on 2G,
and Bluetooth audio with A2DP and AAC.

## KernelSU-Next

This branch adds KernelSU-Next (`legacy` branch, commit `aff55cb161b4`) with manual hooks. Root access was tested
with the v3.4.2 manager app, which has to be installed separately. Modules are not tested.

Uninstall Magisk before you install the KernelSU-Next zip. The zip stops if it finds Magisk.

## Main changes

- **Audio:** support the older AVS 2.7 ADSP firmware (PCM format V3, voice call setup).
- **Camera:** pass the frame format to the 3.18 HAL, which fixes green photos, and enable the front flash.
- **Video:** use the 3.18 V4L2 control IDs and buffer flags expected by the vendor encoder.
- **Storage:** correct the micro SD card detect polarity.
- **Boot:** expose the real kernel command line to Magisk, and reboot on a crash instead of entering the Qualcomm download mode.

## Building

The tested build uses AOSP Clang r416183b (12.0.5) and the LineageOS GCC 4.9 toolchains
for arm64 and arm. With all of them in your `PATH`:

```sh
MAKE_ARGS="O=out ARCH=arm64 CC=clang CLANG_TRIPLE=aarch64-linux-gnu- \
  CROSS_COMPILE=aarch64-linux-android- CROSS_COMPILE_ARM32=arm-linux-androideabi-"

make $MAKE_ARGS X00P_defconfig
make $MAKE_ARGS -j"$(nproc)" Image.gz-dtb
```

The image is written to `out/arch/arm64/boot/Image.gz-dtb`.

## Installing

Use the zip files from the releases page with TWRP, on an Android 10 ROM:

1. Back up the **Boot** partition in TWRP.
2. Install the zip and reboot.

The zip replaces only the kernel in the boot partition, so an installed Magisk is kept. It also adds
`/vendor/etc/init/k49.rc`, which ROMs made for 3.18 need for USB and audio on this kernel:

```rc
on boot
    chown system system /dev/adsprpc-smd-secure
    chmod 0644 /dev/adsprpc-smd-secure

on property:vendor.usb.configfs=1
    setprop sys.usb.configfs 1
```

To go back, restore the Boot backup. The extra file can stay.

## Credits

- [danascape](https://github.com/danascape) for the StormBreaker X00P 4.9 kernel tree this work is based on
- [Vhmit](https://github.com/Vhmit/android_kernel_asus_msm8937) for the 3.18 tree used as a reference
- [asus-msm8937-devs](https://github.com/asus-msm8937-devs) for the MSM8937 4.9 kernel used as a reference
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) for the root support in this branch
- ASUS, Qualcomm / Code Aurora Forum, and the Linux kernel community
- [Claude](https://claude.com/claude-code) by Anthropic for help with debugging, development and documentation

## License

GPL-2.0, see [COPYING](../COPYING).
