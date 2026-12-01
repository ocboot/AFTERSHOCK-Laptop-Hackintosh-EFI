# AFTERSHOCK Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **AFTERSHOCK Laptop** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **AFTERSHOCK APEX 15** | - | - | macOS | [Download 7z](https://github.com/ocboot/AFTERSHOCK-Laptop-Hackintosh-EFI/releases/download/latest/AFTERSHOCK-APEX-15-EFI.7z) · [Details](https://ocboot.com/aftershock-apex-15-efi/) |

## Model Notes & BIOS Settings

### AFTERSHOCK APEX 15

AFTERSHOCK APEX 15 (10th Gen i7-10875H + RTX 3060) Hackintosh verified on Sonoma 14.7.4. This laptop uses a Clevo or Tongfang barebone chassis, sharing nearly identical hardware and BIOS layouts with brands like Hasee, making installation much simpler.

Compatibility is quite complete: iGPU, audio, Ethernet, Wi-Fi, and Bluetooth all work; the RTX 3060 dGPU is unsupported under macOS.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/AFTERSHOCK-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
