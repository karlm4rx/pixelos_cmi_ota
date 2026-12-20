# PixelOS 17 for Xiaomi Mi 10 Pro (cmi) – unofficial

Unofficial PixelOS 17 (Android 17) build for the Mi 10 Pro (cmi), signed with private release keys and updated over the air.

**Downloads:** see [Releases](https://github.com/karlm4rx/pixelos_cmi_ota/releases). Each release lists the full ROM zip, `recovery.img`, the incremental update and SHA-256 checksums.

| | |
| --- | --- |
| ROM | PixelOS 17 · Android 17 (CP2A.260605.016) |
| Device trees | LineageOS 24.0 (cmi, sm8250-common) with PixelOS bring-up |
| Kernel | LineageOS android_kernel_xiaomi_sm8250, 4.19 (CIP), unmodified |
| Vendor blobs | TheMuppets, lineage-24.0 |
| Build type | userdebug, release-keys, SELinux enforcing |
| Google apps | Included |

The 4.19 kernel is reported to Android as 5.10 (`ro.bpf.kver_override`), because Android 17's BPF loader refuses kernels older than 5.4. This is required to boot and has no visible effect in daily use.

## What works

| Area | Status |
| --- | --- |
| Boot, encryption (FBE + metadata), SELinux enforcing | Working; reboots stable |
| Display | 90 Hz with adaptive refresh (60 Hz idle), auto brightness, always-on display, double-tap to wake |
| Fingerprint (in-display) | Enrol and unlock with the screen on |
| Cameras | All five lenses: main 27 MP (binned), ultra wide, 2x portrait, 3.5x tele/macro, front; 4K video; flash and torch |
| Calls and SMS | Working; VoLTE via IMS (tested on o2 Germany) |
| Connectivity | Wi-Fi 5 GHz, Bluetooth audio, NFC (tags and cards), GPS, USB MTP/ADB, USB OTG, IR blaster, USB tethering |
| Audio | Stereo speakers without bass distortion, microphones, vibration |
| Sensors | Proximity during calls, light sensor, accelerometer/gyro/compass, auto-rotate |
| Charging | Wired, wireless, and reverse wireless charging (PowerShare quick settings tile) |
| Battery | Deep sleep works: about 0.7 %/h in standby with SIM |
| Updates | Built-in Updater with full and incremental OTAs |

## Known issues

- **Fingerprint from always-on display:** touching the icon on AOD does not unlock; tap the screen first, then use the fingerprint.
- **108 MP and 8K video:** 108 MP is only reachable through Xiaomi vendor tags, so camera apps get 27 MP at most. 8K (7680×4320) works through the standard camera API in apps that offer it (about 24 fps); the default Aperture app offers 4K at most.
- **Google Wallet payments:** not expected to work. Play Integrity passes BASIC; DEVICE and STRONG need hardware attestation.
- **Tethering hardware offload:** disabled on purpose (not supported by the 4.19 kernel). Tethering works through normal kernel forwarding.
- **Not tested:** VoWiFi, LDAC, Wi-Fi hotspot clients with mobile data. Reports welcome.

## Requirements

- Mi 10 Pro (cmi) with an unlocked bootloader
- Latest official MIUI firmware for your region (MIUI 14, Android 13)
- A PC with current platform-tools (`adb`, `fastboot`)
- The full ROM zip and `recovery.img` from the same release

## Clean installation

A first installation needs a clean flash: coming from any other ROM, data must be formatted because the build is signed with its own keys.

1. Back up your data; it will be erased.
2. Boot to fastboot (Power + Volume down) and flash the recovery: `fastboot flash recovery recovery.img`
3. Boot into it: `fastboot reboot recovery`
4. Choose **Factory reset → Format data/factory reset** and confirm.
5. Choose **Apply update → Apply from ADB**, then on the PC: `adb sideload PixelOS_cmi-17-<date>.zip` (the full zip, not the incremental)
6. Choose **Reboot system now**. The first boot takes a few minutes.

Use the included recovery only. TWRP cannot handle Android 17 encryption.

## Updates

Updates arrive in **Settings → System → System update** and keep your data. Incremental packages (tens of MB) are offered when you are on the previous build; otherwise the full package is offered.

To update manually, boot the recovery, choose **Apply update → Apply from ADB** and `adb sideload` the full zip. No wipe needed.

## Play Integrity setup (once after installation)

PixelOS ships a built-in Play Integrity fix that is empty by default. Set it up after the Google restore has finished installing your apps, because the last step clears Play Store data and stops pending downloads.

1. Enable Developer options: **Settings → About phone**, tap **Build number** seven times.
2. Open **Settings → System → Developer options → Spoofing → Play Integrity Fix**.
3. Tap **Fetch Pixel fingerprint**, then confirm **Clear Play Store data**.
4. Reboot. Play Store → Settings → About should now show the device as certified.

## Sources

- Device trees: [android_device_xiaomi_cmi](https://github.com/karlm4rx/android_device_xiaomi_cmi), [android_device_xiaomi_sm8250-common](https://github.com/karlm4rx/android_device_xiaomi_sm8250-common) (branch seventeen)
- Kernel (GPL): [LineageOS/android_kernel_xiaomi_sm8250](https://github.com/LineageOS/android_kernel_xiaomi_sm8250), branch lineage-24.0
- ROM: [PixelOS](https://github.com/PixelOS-AOSP), branch seventeen
- Vendor blobs: [TheMuppets](https://github.com/TheMuppets), lineage-24.0

## Credits

PixelOS team · LineageOS and the sm8250 maintainers · TheMuppets · jhchong94 for the unofficial PixelOS build for the Mi 10 (umi) that started this port

---

This repository also hosts `cmi.json` and `changelogs/cmi.md`, which the built-in Updater reads.
