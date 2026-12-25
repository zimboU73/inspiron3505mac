# Dell Inspiron 3505 — Hackintosh EFI (macOS 12)


<br>

> [!WARNING]
>
> For educational purposes only. Proceed at your own risk. __I am not responsible for anything that may happen to your computer__. Always keep your data backed up. No support or warranty is provided.

<br>

OpenCore EFI configuration for the Inspiron 15 3505. **Experimental.**

**__Note:__ Generate your own SMBIOS and add serial number and other details to the config.plist. The provided EFI does not include any SMBIOS. MacBookPro16,2 must be used for stability.**

This project is heavily work-in-progress and is not liable to receive updates in the future, depending on research and further development.
<br>

---

## Hardware Specifications

| | |
|:--|:--|
| **Laptop** | Dell Inspiron 3505 |
| **CPU** | AMD Ryzen 5 3450U |
| **GPU** | AMD Radeon Vega 8 iGPU (2GB) |
| **Memory** | 8 GB DDR4 (2400MHz) |
| **Storage** | 256 GB Samsung PM991a NVMe SSD |
| **Wi-Fi** | Qualcomm Atheros QCA9377 |
| **Audio** | Cirrus Logic CS8409 |

<br>


## Compatibility

| macOS Version | Status |
|:--|:--|
| Catalina (10.15) up to Monterey (12) | ✅ Tested and working |
| Ventura (13) and newer | ⚠️ Currently unable to boot |

<br>

**Note:** macOS Ventura and later versions appear to get stuck during boot at the following message:

`kdp_core zlib memory 0x7000`

Further investigation is required to determine the cause and resolve the issue.

## What to expect

| Component | Status | Notes |
|:--|:--|:--|
| Graphics | ✅ Working | Full graphics acceleration via [NootedRed](https://github.com/ChefKissInc/NootedRed) |
| Keyboard | ✅ Working | Built-in keyboard via VoodooI2C |
| Touchpad | ✅ Working | Built-in touchpad via VoodooI2CHID |
| Bluetooth | ✅ Working | Via BlueToolFixup.kext |
| Webcam | ✅ Working | Built-in webcam |

<br>

| Component | Status | Notes | Workarounds |
|:--|:--|:--|:--|
| Wi-Fi | ❌ Not working | Work-in-progress | Use LAN / [HoRNDIS](https://github.com/jwise/horndis) / USB Wifi |
| Audio | ❌ Not working | Essentially unsupported codec | Use Bluetooth audio |
| Sleep / Wake | ❌ Not working | No real sleep, system keeps running. |

#### Note: For more details on unsupported components please read [CS8409.md](https://github.com/zimboU73/inspiron3505mac/blob/main/cs8409.md) and [qca9377.md](https://github.com/zimboU73/inspiron3505mac/blob/main/qca9377.md).


<br>

## Credits


- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) — OpenCore documentation.
- [Acidanthera / OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) — OpenCore Bootloader
- [AMD-OSX / AMD_Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) — AMD CPU kernel patches for running macOS on AMD hardware.
- [ChefKissInc / NootedRed](https://github.com/ChefKissInc/NootedRed) — AMD integrated graphics support and acceleration for unsupported macOS hardware.


