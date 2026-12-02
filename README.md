# ASUS TUF Gaming F15 FX507ZC4 (i7-12700H) OpenCore EFI

OpenCore 1.0.9 EFI for running macOS Sequoia 15.8.3 on the ASUS TUF Gaming F15 FX507ZC4 with an Intel Core i7-12700H. Integrated graphics run with Metal 2 acceleration at 1080p 144 Hz using WhateverXe 0.8.7 and WhateverXe-Graphics 0.4.6.

Before using this EFI on your own machine, generate a fresh SMBIOS (`MacBookPro16,2`) with GenSMBIOS and replace `MLB`, `SystemSerialNumber`, `SystemUUID`, and `ROM` in `OC/config.plist`.

## Tested hardware

| Component | Hardware on this unit | Notes |
| --- | --- | --- |
| Laptop and BIOS | ASUS TUF Gaming F15 FX507ZC4, BIOS FX507ZC4.312 | VMD disabled |
| CPU | 12th Gen Intel Core i7-12700H (6 P-cores, 8 E-cores) | Comet Lake CPUID spoof, CpuTopologyRebuild 2.0.2, CpuTscSync 1.1.3 |
| Integrated GPU | Intel UHD Graphics (`8086:4626`, single-channel RAM) | Metal 2, 1536 MB VRAM, 1920x1080 at 144 Hz via WhateverXe 0.8.7 |
| Discrete GPU | NVIDIA GeForce RTX 3050 Laptop GPU (`10DE:25A2`) | Disabled under macOS via `SSDT-Disable_GPU_PEG1.aml`, active in Windows |
| Memory | 16 GB DDR4 3200 MHz | Single stick |
| Storage | WD PC SN740 512 GB NVMe (`15B7:5017`) | NVMeFix 1.1.4, native TRIM enabled |
| Audio | Realtek ALC256 (`10EC:0256`, subsys `1043:1673`) | AppleALC 1.9.9, `layout-id=56` |
| Wi-Fi | Intel Wi-Fi 6E AX210 (`8086:2725`) | AirportItlwm 2.4.0 (Sequoia build) |
| Bluetooth | Intel AX210 internal USB (`HS10`) | IntelBluetoothFirmware 2.5.0, IntelBTPatcher 2.5.0, BlueToolFixup 2.7.3 |
| Ethernet | Realtek RTL8168 GbE (`10EC:8168`) | RealtekRTL8111 2.4.2, `en0` built-in |
| Touchpad | ASUS Precision Touchpad (`ASUP1205`, I2C0 `8086:51E8`) | VoodooI2C 2.9.1, VoodooI2CHID, `-vi2c-force-polling` |
| Keyboard and hotkeys | PS/2 keyboard + ASUS WMI (`ATKD`) | VoodooPS2Keyboard 2.3.8, BrightnessKeys, MHelper 0.3.1 |
| USB | PCH XHCI (`8086:51ED`) + TXHC (`8086:461E`) | XHCI-unsupported 0.9.2, USBToolBox + UTBMap 1.1 |

## Feature status

| Feature | Status | Details |
| --- | --- | --- |
| Metal 2 graphics acceleration | Working | Requires installing `WhateverXe-Graphics-0.4.6.pkg` inside macOS |
| Internal display at 144 Hz | Working | 1920x1080, ARGB8888, brightness control active |
| Internal audio | Working | Realtek ALC256 with `layout-id=56` (internal speakers verified) |
| Intel AX210 Wi-Fi | Working | Native macOS Wi-Fi menu via AirportItlwm 2.4.0 |
| Intel AX210 Bluetooth | Configured | Kexts enabled for `HS10`; full cold shutdown required if stuck after Windows |
| Realtek Gigabit Ethernet | Working | Mapped as built-in `en0` |
| Precision touchpad and gestures | Working | Polling mode on I2C0 with conflicting PS/2 mouse/trackpad plugins disabled |
| Battery status and ASUS hotkeys | Working | VirtualSMC 1.3.9 + SMCBatteryManager + MHelper 0.3.1 |
| NVIDIA RTX 3050 | Disabled in macOS | Powered off under Darwin only; works normally when dual-booting Windows |
| AirDrop, Handoff, Continuity | Not supported | Hardware limitation of Intel Wi-Fi cards on macOS |
| iPhone Mirroring, Apple Intelligence | Not supported | Requires Apple Silicon or T2 Mac hardware |

## BIOS settings

Set these options in ASUS UEFI (`F2`) before booting the installer:

1. Disable Fast Boot.
2. Disable Secure Boot.
3. Disable Intel VMD Controller so the NVMe drive appears as a standard PCIe NVMe controller.
4. Keep VT-d enabled (`DisableIoMapper` is set to `true` in `config.plist`).

## Installation

1. Copy the `EFI` folder to the EFI partition of a FAT32 USB flash drive first. Test from USB before touching your internal Windows EFI partition.
2. Generate your own `MacBookPro16,2` SMBIOS using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and fill in `PlatformInfo -> Generic` (`MLB`, `SystemSerialNumber`, `SystemUUID`, and `ROM` set to your Ethernet MAC address).
3. Boot macOS Sequoia 15.8.3 from OpenCore and complete the installation. During the first boot, macOS will report `Display 7 MB` without hardware acceleration; this is expected until step 4.
4. Download [WhateverXe-Graphics-0.4.6.pkg](https://github.com/b00t0x/WhateverXe-Graphics/releases/tag/v0.4.6) (must match `WhateverXe.kext` 0.8.7 in this EFI), run the installer inside macOS, wait for AuxKC rebuild to finish without errors, and restart.
5. After reboot, check About This Mac and System Information under Graphics/Displays to confirm `Intel UHD Graphics`, `1536 MB`, and `Metal 2`.

## Why this EFI uses a live DSDT patch instead of a static DSDT.aml

On BIOS `FX507ZC4.312`, firmware relocates all nine NVS memory regions (including `GNVS`) across reboots and NVRAM resets. Dropping a static `DSDT.aml` into `OC/ACPI` causes those memory addresses to go stale on the next restart, which makes Wi-Fi, NVMe, or other ACPI devices disappear.

Instead of shipping a static DSDT, `OC/config.plist` applies a 90-byte OpenCore `ACPI -> Patch` to the live firmware DSDT at boot time. That patch wraps the forward `Scope (\_SB.PC00.XHCI.RHUB.HS07 -> WCAM)` inside `If (One)` so macOS ACPICA parses the fresh BIOS table cleanly on every boot.

If your laptop runs a different BIOS version or a different Wi-Fi, NVMe, or touchpad variant, verify your PCI paths and regenerate your own USB map (`UTBMap.kext`) with USBToolBox from Windows.

## Dual-booting with Windows

- Keep `EFI/Microsoft` intact when copying `OC` and `BOOT/BOOTx64.efi` to your internal EFI partition.
- Disable Windows Fast Startup in Control Panel under Power Options.
- Shut down Windows completely instead of using Restart when switching to macOS; warm restarts can leave the Intel AX210 Wi-Fi and Bluetooth firmware in a Windows state.
- `CustomSMBIOSGuid` is set to `true` and `UpdateSMBIOSMode` is set to `Custom`, so Windows keeps its original SMBIOS and license activation.
- `SSDT-Disable_GPU_PEG1.aml` checks `_OSI ("Darwin")`, so the RTX 3050 stays active when you boot Windows from OpenCore.

## Graphics and kext versions included

- OpenCore 1.0.9 (with `AudioDxe.efi` and startup chime audio configured)
- Lilu 1.7.3, VirtualSMC 1.3.9 (+ Battery, LightSensor, Processor, SuperIO)
- WhateverXe 0.8.7, AMFIAnchor 0.1.2, AMFIAnchorInjector 1.0.0 (`csr-active-config = 03080000`)
- CpuTopologyRebuild 2.0.2, CpuTscSync 1.1.3, RestrictEvents 1.1.7
- AppleALC 1.9.9, NVMeFix 1.1.4, RealtekRTL8111 2.4.2
- AirportItlwm 2.4.0, IntelBluetoothFirmware 2.5.0, IntelBTPatcher 2.5.0, BlueToolFixup 2.7.3
- VoodooI2C 2.9.1, VoodooI2CHID 1.0, VoodooPS2Controller 2.3.8, BrightnessKeys, MHelper 0.3.1
- XHCI-unsupported 0.9.2, USBToolBox, UTBMap 1.1

## Credits

- [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe), [b00t0x/WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics), and [b00t0x/AMFIAnchor](https://github.com/b00t0x/AMFIAnchor) for Intel Xe-LP graphics acceleration and AMFI support.
- [rty-ann/asusfx507zc4hackintosh](https://github.com/rty-ann/asusfx507zc4hackintosh/releases/tag/1.1.3) for the FX507ZC4 base EFI.
- [Acidanthera](https://github.com/acidanthera), [OpenIntelWireless](https://github.com/OpenIntelWireless), [VoodooI2C](https://github.com/VoodooI2C), and the Dortania OpenCore guide.
