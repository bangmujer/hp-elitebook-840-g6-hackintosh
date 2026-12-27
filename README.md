# HP EliteBook 840 G6 — Hackintosh EFI

<p align="center">
  <strong>OpenCore EFI for the HP EliteBook 840 G6 — macOS 26.4 with working internal microphone, camera and native AirDrop.</strong>
</p>

<p align="center">
  <a href="https://github.com/bangmujer/hp-elitebook-840-g6-hackintosh/releases"><img src="https://img.shields.io/github/v/release/bangmujer/hp-elitebook-840-g6-hackintosh" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-26.4-black?logo=apple&logoColor=white" alt="macOS 26.4">
  <img src="https://img.shields.io/badge/OpenCore-EFI-blue" alt="OpenCore EFI">
  <img src="https://img.shields.io/badge/SMBIOS-MacBookPro15%2C2-green" alt="SMBIOS MacBookPro15,2">
</p>

A daily-driver OpenCore EFI for the HP EliteBook 840 G6 (Whiskey Lake),
maintained by **MJR**. The internal microphone, internal camera and native
AirDrop all work on macOS 26.4, each with its own fix documented below.

> **Serial numbers are blank.** `SystemSerialNumber`, `MLB`, `SystemUUID`
> and `ROM` in `config.plist` are intentionally empty. Generate your own
> (see the tutorial) before booting, or iServices will refuse to sign in.

## Hardware

| Component | Detail |
|---|---|
| Laptop | HP EliteBook 840 G6 |
| CPU | Intel Core i5 quad-core 1.9 GHz (Whiskey Lake) |
| RAM | 16 GB |
| Display | 1920×1080, Intel UHD Graphics 620 |
| Storage | WDC PC SA530 256 GB NVMe |
| Audio | Realtek ALC215 (`alcid=18`) + Intel SST DMIC microphones |
| Camera | HP HD Camera (Quanta 0408:5343, internal USB) |
| Wi-Fi / Bluetooth | Intel AX200 (ForbiddenItlwm + IntelBluetoothFirmware) |
| SMBIOS | MacBookPro15,2 |
| macOS | 26.4 (25E246) |

## Status

### Working
- Boots macOS 26.4, internal display at 1920×1080
- Wi-Fi (ForbiddenItlwm) and Bluetooth (IntelBluetoothFirmware + BlueToolFixup)
- ✅ **AirDrop native** — ForbiddenItlwm 0.8 + BTLEAdvFixup with macOS 26.4
  bluetoothd patterns by MJR, Intel AX200. Verified working 2026-12-27
  on macOS 26.4, no USB tether needed. Requires the OCLP legacy Wi-Fi
  stack (IOSkywalkFamily / IO80211FamilyLegacy injection + Kernel Block)
  disabled and OCLP root patches reverted.
- Internal speakers (AppleALC, `alcid=18`)
- ✅ **Internal microphone** — via IntelSSTDMIC v1.0.8 layout 6
  (`-sstdmiclayout=6`). Verified working 2026-12-27 on macOS 26.4.
- ✅ **Internal camera** — via HPQuantaUVCFix v1.0.2 (UVC 1.5 probe fix,
  adapted from AzureWaveUVCFix). Verified working 2026-12-27 on macOS 26.4.
  Disable with boot-arg `-hpquantauvcoff` if needed.
- Keyboard, trackpad (VoodooI2C / VoodooPS2 / VoodooRMI)
- Battery status (VirtualSMC + SMCBatteryManager)
- MJR-Dev OpenCore picker theme

### Not working (yet)
- Nothing major known; USB 3 speeds pending SS port mapping (see Notes).

### Notes
- USB map (UTBMap) currently covers HS ports only — USB 3 runs at USB 2
  speeds until SS ports are mapped.
- SIP is largely disabled (`csr-active-config` = `030a0000`, AMFIPass included).

## Tutorial / Cara pakai

### 1. Download
Ambil rilis terbaru dari halaman Releases, lalu ekstrak. Isinya folder `EFI` (BOOT + OC).

### 2. Isi serial sendiri (wajib)
Generate pakai GenSMBIOS model `MacBookPro15,2`, isi ke `PlatformInfo > Generic`:
SystemSerialNumber, MLB, SystemUUID, ROM (MAC address 6 byte).

### 3. Setting BIOS (F10 saat nyala)
UEFI, Secure Boot off, SATA AHCI, VT on, Fast Boot off.

### 4. Pasang EFI
Mount partisi EFI, backup folder `EFI` lama, ganti dengan folder `EFI` dari repo ini. Reboot.

### 5. Setelah masuk macOS
Cek Wi-Fi, Bluetooth, AirDrop, kamera (Photo Booth), mic (Voice Memos).

## Credits
Acidanthera (OpenCore, Lilu, VirtualSMC, AppleALC, WhateverGreen), qqaoshi888 (IntelSSTDMIC), Qonfused (AzureWaveUVCFix), retropineaple (ForbiddenItlwm / BTLEAdvFixup), OpenIntelWireless, zxystd (IntelBluetoothFirmware), BrcmPatchRAM (BlueToolFixup), VoodooI2C/PS2/RMI, USBToolBox, Dortania/OCLP, 1Revenger1, corpnewt, OCAuxiliaryTools, HPQuantaUVCFix + 26.4 AirDrop patterns by MJR.

## Disclaimer
For educational use on hardware you own. Keep a backup EFI before changing anything.
