# HP EliteBook 840 G6 — Hackintosh EFI

<p align="center">
  <strong>OpenCore EFI for the HP EliteBook 840 G6 — macOS 26.4 with working internal microphone and camera.</strong>
</p>

<p align="center">
  <a href="https://github.com/bangmujer/hp-elitebook-840-g6-hackintosh/releases"><img src="https://img.shields.io/github/v/release/bangmujer/hp-elitebook-840-g6-hackintosh" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-26.4-black?logo=apple&logoColor=white" alt="macOS 26.4">
  <img src="https://img.shields.io/badge/OpenCore-EFI-blue" alt="OpenCore EFI">
  <img src="https://img.shields.io/badge/SMBIOS-MacBookPro15%2C2-green" alt="SMBIOS MacBookPro15,2">
</p>

A daily-driver OpenCore EFI for the HP EliteBook 840 G6 (Whiskey Lake),
maintained by **MJR**. The two things that stayed broken for a year on this
machine — the internal microphone and the internal camera — both work now,
each with its own fix documented below.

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
| Wi-Fi / Bluetooth | Intel (AirportItlwm + IntelBluetoothFirmware) |
| SMBIOS | MacBookPro15,2 |
| macOS | 26.4 (25E246) |

## Status

### Working
- Boots macOS 26.4, internal display at 1920×1080
- Wi-Fi (AirportItlwm) and Bluetooth (IntelBluetoothFirmware + BlueToolFixup)
- Internal speakers (AppleALC, `alcid=18`)
- ✅ **Internal microphone** — via [IntelSSTDMIC](https://github.com/qqaoshi888/IntelSSTDMIC)
  v1.0.8 layout 6 (`-sstdmiclayout=6`); the 840 G6 mics are 2 PDM DMICs on
  the Intel SST DSP, not an analog mic on the ALC215, so AppleALC alone can
  never drive them. Verified working 2026-12-27 on macOS 26.4
  (Voice Memos recording, mean −17.9 dB).
- ✅ **Internal camera** — via HPQuantaUVCFix v1.0.2 (included in this EFI),
  a Lilu plugin adapted from
  [AzureWaveUVCFix](https://github.com/Qonfused/AzureWaveUVCFix). The Quanta
  0408:5343 is a UVC 1.5 camera: it answers the probe control with a 48-byte
  block while macOS asks for 34, so the stream never starts (black preview).
  The kext reads the full 48 bytes and returns the 34-byte prefix macOS
  expects. Verified working 2026-12-27 on macOS 26.4 (Photo Booth).
  Disable with boot-arg `-hpquantauvcoff` if needed.
- Keyboard, trackpad (VoodooI2C / VoodooPS2 / VoodooRMI)
- Battery status (VirtualSMC + SMCBatteryManager)

### Not working (yet)
- AirDrop only works with the iPhone USB-tethered (Intel Wi-Fi /
  AirportItlwm AWDL limitation).

### Notes
- USB map (UTBMap) currently covers HS ports only — USB 3 runs at USB 2
  speeds until SS ports are mapped.
- SIP is largely disabled (`csr-active-config` = `030a0000`, AMFIPass
  included) — required for the current Wi-Fi patching approach.

## Tutorial / Cara pakai

### 1. Download
Ambil `EFI-v1.1.zip` (atau rilis terbaru) dari halaman
[Releases](https://github.com/bangmujer/hp-elitebook-840-g6-hackintosh/releases),
lalu ekstrak. Isinya folder `EFI` (BOOT + OC).

### 2. Isi serial sendiri (wajib)
Serial di `EFI/OC/config.plist` sengaja dikosongin. Dua pilihan:

- **Generate baru** pakai [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS):
  pilih model `MacBookPro15,2`, lalu isi hasilnya ke
  `PlatformInfo > Generic`:
  - `SystemSerialNumber` ← Serial
  - `MLB` ← Board Serial
  - `SystemUUID` ← SmUUID
  - `ROM` ← MAC address Wi-Fi/Ethernet kamu (6 byte, tanpa titik dua)
- **Pindah dari config lama** kalau kamu sudah punya serial yang jalan:
  salin 4 field yang sama dari config.plist lama kamu.

Boot dengan serial kosong tetap bisa masuk macOS, tapi iMessage/FaceTime/
iCloud bakal nolak.

### 3. Setting BIOS (F10 saat nyala)
- Boot mode: UEFI, Secure Boot: **off**
- SATA mode: AHCI
- Virtualization (VT-x/VT-d): on
- Fast Boot: off

### 4. Pasang EFI
- **Install baru:** salin folder `EFI` ke partisi EFI flashdisk installer,
  boot dari flashdisk (F9), install macOS, lalu salin folder `EFI` yang sama
  ke partisi EFI SSD.
- **Ganti EFI yang sudah ada:** mount partisi EFI (mis. pakai
  OCAuxiliaryTools → Mount ESP), **backup folder `EFI` lama**, lalu ganti
  dengan folder `EFI` dari repo ini. Reboot.

### 5. Setelah masuk macOS
- Cek Sound → Input/Output, Wi-Fi, Bluetooth, baterai.
- Kamera internal sudah jalan (HPQuantaUVCFix), mic internal juga
  (IntelSSTDMIC layout 6). Tes di Photo Booth + Voice Memos.
- Reset NVRAM dari menu OpenCore (`Reset NVRAM`) kalau habis ganti
  config/boot-args ada yang terasa aneh.

### Troubleshooting singkat
- **Stuck di logo Apple:** boot verbose (tambah `-v` di boot-args), foto
  baris terakhirnya.
- **iMessage gagal aktivasi:** serial/MLB/ROM belum bener atau belum
  digenerate — ulangi langkah 2.
- **Wi-Fi hilang habis update macOS:** AirportItlwm harus cocok sama versi
  macOS-nya, update kext-nya dulu.
- **Kamera hitam lagi:** pastikan `HPQuantaUVCFix.kext` enabled di
  `Kernel > Add` dan boot-arg `-hpquantauvcoff` **tidak** ada.
- **Mic internal hilang:** pastikan `IntelSSTDMIC.kext` enabled dan
  boot-arg `-sstdmiclayout=6` ada.

## Credits

This EFI stands on the work of the Hackintosh community. Thank you to:

- **[Acidanthera](https://github.com/acidanthera)** — OpenCore, Lilu,
  VirtualSMC (+ SMCBatteryManager, SMCProcessor, SMCSuperIO,
  SMCLightSensor), AppleALC, WhateverGreen, RestrictEvents, BrightnessKeys
- **[qqaoshi888](https://github.com/qqaoshi888/IntelSSTDMIC)** —
  IntelSSTDMIC, the kext that finally made the internal DMIC microphones work
- **[Qonfused](https://github.com/Qonfused/AzureWaveUVCFix)** —
  AzureWaveUVCFix, the UVC 1.5 probe-fix pattern HPQuantaUVCFix is adapted from
- **[OpenIntelWireless](https://github.com/OpenIntelWireless)** —
  AirportItlwm (Intel Wi-Fi)
- **[zxystd](https://github.com/zxystd)** — IntelBluetoothFirmware,
  IntelBTPatcher
- **[BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM)** —
  BlueToolFixup
- **[VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)**,
  **[VoodooPS2](https://github.com/acidanthera/VoodooPS2)**,
  **[VoodooRMI](https://github.com/VoodooSMBus/VoodooRMI)** —
  keyboard & trackpad
- **[USBToolBox](https://github.com/USBToolBox/tool)** — USB port mapping
- **[AMFIPass](https://github.com/dortania/OpenCore-Legacy-Patcher)** /
  **[Dortania](https://dortania.github.io/OpenCore-Install-Guide/)** —
  AMFIPass, IOSkywalkFamily, IO80211FamilyLegacy and the OpenCore guide
- **[1Revenger1](https://github.com/1Revenger1)** — ECEnabler
- **[corpnewt](https://github.com/corpnewt/GenSMBIOS)** — GenSMBIOS
- **OCAuxiliaryTools** — config editing & ESP mounting
- **HPQuantaUVCFix** — camera fix for this machine, by MJR

## Disclaimer

For educational use on hardware you own. Hackintosh is not supported by
Apple or HP; keep a backup EFI on a USB stick before changing anything.
