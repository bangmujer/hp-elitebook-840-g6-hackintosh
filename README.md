# HP EliteBook 840 G6 — Hackintosh EFI

OpenCore EFI for the HP EliteBook 840 G6, running macOS 26.4 (Tahoe).
Maintained by **MJR** ([@bangmujer](https://github.com/bangmujer)).

> ⚠️ Serial numbers are intentionally blank. Generate your own SMBIOS
> (MacBookPro15,2) with GenSMBIOS and fill in `PlatformInfo > Generic`
> (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) before use.
> Never reuse someone else's serials.

## Hardware

| Part | Detail |
|---|---|
| Laptop | HP EliteBook 840 G6 |
| CPU | Intel Core i5 quad-core 1.9 GHz (Whiskey Lake) |
| RAM | 16 GB |
| Display | 1920×1080 internal LCD, Intel UHD 620 |
| Storage | WDC PC SN530/SA530 256 GB NVMe |
| Audio | Realtek ALC215 (`alcid=18`), internal mics are Intel SST PDM DMICs |
| Camera | HP HD Camera (Quanta 0408:5343, internal USB) |
| SMBIOS | MacBookPro15,2 |
| macOS | 26.4 (Tahoe) |

## Status

### Working
- Boots macOS 26.4, internal display at 1920×1080
- Wi-Fi (AirportItlwm) and Bluetooth (IntelBluetoothFirmware + BlueToolFixup)
- Internal speakers (AppleALC, `alcid=18`)
- ✅ **Internal microphone** — via [IntelSSTDMIC](https://github.com/qqaoshi888/IntelSSTDMIC)
  v1.0.8 layout 6 (`-sstdmiclayout=6`); the 840 G6 mics are 2 PDM DMICs on
  the Intel SST DSP, not an analog mic on the ALC215. Verified working
  2026-12-27 on macOS 26.4 (Voice Memos recording, mean −17.9 dB).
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

### 1. Siapkan SMBIOS sendiri (wajib)
Serial di repo ini dikosongkan. Sebelum dipakai, generate identitas
mesinmu sendiri:

1. Download [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).
2. Generate untuk model **MacBookPro15,2** — kamu dapat `Serial`,
   `Board Serial (MLB)`, dan `SmUUID`.
3. Buka `EFI/OC/config.plist` (pakai ProperTree / OCAuxiliaryTools),
   isi di `PlatformInfo > Generic`:
   - `SystemProductName` = `MacBookPro15,2`
   - `SystemSerialNumber` = Serial hasil generate
   - `MLB` = Board Serial hasil generate
   - `SystemUUID` = SmUUID hasil generate
   - `ROM` = alamat MAC kartu jaringanmu (6 byte, tanpa titik dua)
4. Simpan. **Jangan** pakai serial orang lain dan jangan bagikan
   serialmu — satu serial dipakai banyak mesin bisa kena blacklist
   iServices (iMessage/FaceTime).

> Sudah punya serial sendiri dari instalasi sebelumnya? Tinggal copy
> 4 kolom itu dari config lamamu, mesinmu kembali persis seperti semula.

### 2. BIOS (HP EliteBook 840 G6)
Masuk BIOS dengan `F10` saat booting, atur kurang lebih:
- Boot mode: **UEFI** (Legacy/CSM off)
- Secure Boot: **off** (atau custom keys kalau kamu paham)
- SATA mode: **AHCI**
- Virtualization (VT-x/VT-d): on
- Fast Boot: off

### 3. Pasang EFI
- **Install baru:** copy folder `EFI` repo ini ke partisi EFI USB
  installer macOS, boot dari USB (`F9` → pilih USB), install seperti biasa.
- **Sudah terinstall:** mount partisi EFI disk internal (mis. pakai
  OCAuxiliaryTools → Mount ESP), backup folder `EFI` lama, lalu ganti
  dengan folder `EFI` dari repo ini. Reboot.

### 4. Setelah masuk macOS
- Cek Sound → Input/Output, Wi-Fi, Bluetooth, baterai.
- Kamera internal sudah jalan (HPQuantaUVCFix), mic internal juga
  (IntelSSTDMIC layout 6). Tes di Photo Booth + Voice Memos.
- Reset NVRAM dari menu OpenCore (`Reset NVRAM`) kalau habis ganti
  config/boot-args ada yang terasa aneh.

### Troubleshooting singkat
- **Stuck di logo / panic:** boot verbose tambahkan `-v` di boot-args,
  foto baris terakhirnya.
- **iMessage/FaceTime gagal login:** hampir selalu serial/MLB/ROM
  belum diisi atau tidak valid — ulangi langkah 1.
- **Wi-Fi tidak muncul:** AirportItlwm versi harus cocok dengan versi
  macOS; cek rilis terbaru di repo AirportItlwm.

## Credits
- [OpenCore](https://github.com/acidanthera/OpenCorePkg) and the
  [Acidanthera](https://github.com/acidanthera) kexts (Lilu, AppleALC,
  WhateverGreen, VirtualSMC, …)
- [IntelSSTDMIC](https://github.com/qqaoshi888/IntelSSTDMIC) by qqaoshi888
- VoodooI2C, VoodooPS2, VoodooRMI, USBToolBox, AirportItlwm, and the rest
  of the Hackintosh community
