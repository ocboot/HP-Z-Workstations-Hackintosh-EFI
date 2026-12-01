# HP Z Workstations — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP Z Workstations** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP Z2 Mini G4 Workstation** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Z-Workstations-Hackintosh-EFI/releases/download/latest/HP-Z2-Mini-G4-Workstation-EFI.7z) · [Details](https://ocboot.com/hp-z2-mini-g4-workstation-efi/) |
| **HP Z2 SFF G5** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Z-Workstations-Hackintosh-EFI/releases/download/latest/HP-Z2-SFF-G5-EFI.7z) · [Details](https://ocboot.com/hp-z2-sff-g5-efi/) |
| **HP Z2 Tower G5** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Z-Workstations-Hackintosh-EFI/releases/download/latest/HP-Z2-Tower-G5-EFI.7z) · [Details](https://ocboot.com/hp-z2-tower-g5-efi/) |
| **HP Z230** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Z-Workstations-Hackintosh-EFI/releases/download/latest/HP-Z230-EFI.7z) · [Details](https://ocboot.com/hp-z230-i5-4590-efi/) |
| **HP Z240 Tower** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Z-Workstations-Hackintosh-EFI/releases/download/latest/HP-Z240-Tower-EFI.7z) · [Details](https://ocboot.com/hp-z240-efi/) |

## Model Notes & BIOS Settings

### HP Z2 Mini G4 Workstation

Compatible models: HP Z2 SFF G4 Workstation, HP Z2 Mini G4 Workstation, and HP Z2 Tower G4 Workstation.

### HP Z2 SFF G5

Configured for a QTB3 ES CPU with Intel UHD P630 iGPU, running macOS Ventura 13.7.

### HP Z2 Tower G5

HP Xeon W-1250 workstation—in practice it sets up just like a standard 10th Gen desktop Hackintosh, without the complexity of C621 or X299 platforms.

Verified on Xeon W-1250P ES + HP Z2 Tower G5 + Radeon VII running macOS Ventura 13.6.

The CPU is an ES sample, though any 10th Gen CPU works with little difference. If your CPU has an iGPU, remember to enable it in BIOS.

Equipped with a Radeon VII dGPU and a Broadcom BCM94360CS wireless card.

### HP Z230

This 4th Gen system was installed with a GTX 750 Ti dGPU, which limits macOS support to 10.13.6 High Sierra.

Two additional untested configs are included: `config-igpu.plist` is for iGPU-only setups (if you have no dGPU, you can try it—supports up to Big Sur).

Audio: the internal speaker works, while the headphone jack has no sound.

Compatible models: HP Z230 Tower Workstation and HP Z230 SFF Workstation.

### HP Z240 Tower

HP Z240 Workstation with Xeon E3-1230 v5 (Skylake architecture), configured like a 6th Gen desktop Hackintosh. With a GTX 770 dGPU, it supports up to macOS Big Sur.

Swapping to another supported dGPU allows installing newer macOS versions.

Compatible models: HP Z240 and Z238 series Workstations.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-Z-Workstations-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
