# Linux 4.9 for the ASUS ZenFone Max M1 (X00P / X00PD)

An **experimental** 4.9.337 kernel for the ASUS ZenFone Max M1 (ZB555KL, MSM8937 + PMI8940).
It is based on [danascape/linux-asus-X00P-4.9](https://github.com/danascape/linux-asus-X00P-4.9)
and runs with vendor blobs made for the stock 3.18 kernel.

> [!WARNING]
> This kernel has only been tested on one device, booted from RAM with `fastboot boot`.
> It has never been flashed. Back up your data first and use it at your own risk.

## Status

Tested on an Android 10 custom ROM with 3.18 vendor blobs.

| Feature | Status |
|---|---|
| Boot, display, Wi-Fi, fingerprint, notification LED | Working |
| Touch | Working, about 1 second after screen on. Rarely the controller stops working after screen on; see known issues |
| Speaker, microphone, media playback | Working |
| Front and rear camera, photo and video | Working |
| Phone calls (tested on 2G) | Working |
| Bluetooth audio (A2DP, AAC) | Working |
| micro SD | Working at SDR104; passed write, read-back and sleep/wake tests. Earlier test builds had intermittent tuning errors |
| Suspend | Working; 0.34% battery drain per hour over a 12.6-hour idle test |
| 4G data, Wi-Fi hotspot, wired headset playback | Working |
| GPS | Receives satellite signals; a position fix is not verified yet |

## Known issues

- **Touch:** in a 3-hour test the controller watchdog tripped after 1 of 165 screen-ons. The driver
  power-cycled the chip, but the next check 2 seconds later failed too. The screen then went off, and
  touch worked at the next screen on. The cause is unknown.
- **eMMC:** earlier test builds sometimes blocked all storage I/O for 10 seconds or more. A workaround
  is in place and a 3-hour storage test showed no timeouts or data errors, but the root cause is unknown
  and the hang could not be reproduced on demand, so the workaround is not proven.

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

## Booting

Repack the kernel into a boot image that matches your ROM. The tested image uses a Magisk
ramdisk with this extra init script in `overlay.d/`:

```rc
on boot
    chown system system /dev/adsprpc-smd-secure
    chmod 0644 /dev/adsprpc-smd-secure

on property:vendor.usb.configfs=1
    setprop sys.usb.configfs 1
```

Then boot it without flashing:

```sh
fastboot boot boot.img
```

A normal reboot returns to the installed kernel.

## Credits

- [danascape](https://github.com/danascape) for the X00P 4.9 kernel tree this work is based on
- [Vhmit](https://github.com/Vhmit/android_kernel_asus_msm8937) for the 3.18 tree used as a reference
- [asus-msm8937-devs](https://github.com/asus-msm8937-devs) for the MSM8937 4.9 kernel used as a reference
- ASUS, Qualcomm / Code Aurora Forum, and the Linux kernel community
- [Claude](https://claude.com/claude-code) by Anthropic for help with debugging, development and documentation

## License

GPL-2.0, see [COPYING](../COPYING).
