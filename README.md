# HP EliteBook 840 G6 — Hackintosh EFI

<p align="center">
  <strong>OpenCore EFI for the HP EliteBook 840 G6 — macOS 26.4, mic + camera + native AirDrop working.</strong>
</p>

<p align="center">
  <a href="https://github.com/bangmujer/hp-elitebook-840-g6-hackintosh/releases"><img src="https://img.shields.io/github/v/release/bangmujer/hp-elitebook-840-g6-hackintosh" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-26.4-black?logo=apple&logoColor=white" alt="macOS 26.4">
  <img src="https://img.shields.io/badge/OpenCore-EFI-blue" alt="OpenCore EFI">
  <img src="https://img.shields.io/badge/SMBIOS-MacBookPro15%2C2-green" alt="SMBIOS MacBookPro15,2">
</p>

Daily-driver OpenCore EFI maintained by **MJR**. Mic and camera were broken for a year; both work now. AirDrop works natively on Intel Wi-Fi.

> **Serial numbers are blank.** Generate your own before booting.

## Hardware

| Component | Detail |
|---|---|
| Laptop | HP EliteBook 840 G6 |
| CPU | Intel Core i5-8365U (Whiskey Lake) |
| RAM | 16 GB |
| Display | 1920×1080, Intel UHD 620 |
| Storage | WDC PC SA530 256 GB NVMe |
| Audio | Realtek ALC215 (`alcid=18`) + Intel SST DMIC |
| Camera | HP HD Camera Quanta 0408:5343 |
| Wi-Fi / Bluetooth | Intel AX200 |
| SMBIOS | MacBookPro15,2 |
| macOS | 26.4 (25E246) |

## Status

| Feature | Status | Notes |
|---|---|---|
| Boot macOS 26.4 | ✅ | 1920×1080 |
| Wi-Fi | ⚠️ | ForbiddenItlwm 0.8 experimental driver; works, but periodic ~30s drops on crowded 2.4 GHz mesh (roaming/scan) still being debugged |
| Bluetooth | ✅ | IntelBluetoothFirmware + BlueToolFixup |
| AirDrop native | ✅ | ForbiddenItlwm + BTLEAdvFixup 26.4 patterns by MJR, no USB tether |
| Speakers | ✅ | AppleALC `alcid=18` + SimpleHDA, no OCLP root patch |
| Internal mic | ✅ | IntelSSTDMIC layout 6, `-sstdmiclayout=6` |
| Internal camera | ✅ | HPQuantaUVCFix, UVC 1.5 probe fix |
| Apple Music DRM | ⚠️ | `unfairgva=4`, FairPlay software fallback, iGPU encode may suffer |
| Keyboard / trackpad | ✅ | VoodooI2C / PS2 / RMI |
| Battery | ✅ | VirtualSMC + SMCBatteryManager |
| USB 3 speeds | ⚠️ | SS01/SS02 mapped (ports 13/14), flashdisk test pending |
| Touchscreen | ✅ | ELAN 04f3:2424, works after trackpad use (PS2Trackpad plugin off) |
| OpenCore picker | ✅ | MJR-Dev circuit theme full screen, blue icons, Shell + Reset NVRAM, 5s timeout, hidden EFI Backup entry (space) |
| Handoff / Universal Clipboard | ✅ | Wireless, no USB tether |
| Instant Hotspot | ✅ | iPhone Personal Hotspot auto-join verified 2026-12-29, `-btleadvlocalkeys -btleadvirklist`, 26.4 IRK patterns by MJR |
| Continuity Camera | ✅ | Wireless iPhone camera, no USB tether |
| Brightness keys | ✅ | Working from the start |
| NVMe TRIM + PM | ✅ | ThirdPartyTrim + NVMeFix |
| Trackpad gestures | ✅ | Mission Control / App Expose / Launchpad / Desktop |
| Battery charging limit | ⚠️ | Via HP BIOS Battery Health Manager (80%), no macOS option on Intel |

## Tutorial / Cara pakai

1. Download EFI dari Releases.
2. Isi serial sendiri pakai GenSMBIOS, model `MacBookPro15,2`.
3. BIOS: UEFI, Secure Boot off, AHCI, VT-x/VT-d on, Fast Boot off.
4. Salin folder `EFI` ke partisi EFI, backup EFI lama dulu.
5. Reboot, cek Sound, Wi-Fi, Bluetooth, kamera, mic.

## Credits

- [Acidanthera](https://github.com/acidanthera) — OpenCore, Lilu, VirtualSMC, AppleALC, WhateverGreen
- [qqaoshi888](https://github.com/qqaoshi888/IntelSSTDMIC) — IntelSSTDMIC
- [Qonfused](https://github.com/Qonfused/AzureWaveUVCFix) — AzureWaveUVCFix pattern
- [OpenIntelWireless](https://github.com/OpenIntelWireless) / [zxystd](https://github.com/zxystd) — Intel Wi-Fi/Bluetooth
- [laobamac](https://github.com/laobamac/SimpleHDA) — SimpleHDA
- [retropineaple](https://github.com/retropineaple) — ForbiddenItlwm / BTLEAdvFixup
- [MJR](https://github.com/bangmujer) — HPQuantaUVCFix, BTLEAdvFixup 26.4 patterns, MJR-Dev picker

## Disclaimer

For educational use on hardware you own. Keep a backup EFI on USB.

## License

MIT © 2026 [MJR](https://github.com/bangmujer). See [LICENSE](LICENSE). MIT applies to MJR's own config/scripts/docs; bundled third-party kexts/drivers remain under their respective licenses.
