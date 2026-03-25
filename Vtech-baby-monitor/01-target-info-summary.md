# Target info VTech BM2700: 
- target name: `vtech` baby monitor parent unit and baby unit
- model: `BM2700`
- S/N: `20510002184`
- An embedded SoC with integrated MCU core + peripherals (RF, audio, etc.)

## Hardware overview

| Topic                | Detail                                                                                                                                                                                    |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SoC**              | `MW1892D`: CPU running at **132 MHz**; baseband + MCU-style control (not Linux-class).                                                                                                    |
| **Flash**            | `H25S80` — **8 Mbit (1 MB) SPI NOR**, **1.65–1.95 V**, primary **firmware extraction** target. For full marking / datasheet notes see [[01b-internal-inspection-BOM#H25S80 - SPI Flash]]) |
| **Build / strings**  | `V320PUFU7770`; flash map hints e.g. `CTRL_FLASH_MAP` 1 KB, `FLASH_USERSETTING_MAP` 4 KB; **ATE / debug / LCD** menu paths in firmware.                                                   |
| **LCD** controller   | `ST7789`                                                                                                                                                                                  |
| **Audio** amplifier  | `8002B` (small speaker amp, typical class-AB ~2 W class)                                                                                                                                  |
| **RF** section       | **2.4 GHz FHSS**, **2407.5–2475 MHz** frequency span, **21 channels**; **16 MHz** crystal (RF/reference).                                                                                 |
| **Debug / bring-up** | UART test pads, possible **SWD/JTAG** on TPs, see **[[01b-internal-inspection-BOM]]**, **[[03a-UART -live-enum]]**, **[[04-extract-firmware]]**.                                          |
| video encoding       | **MJPEG**                                                                                                                                                                                 |

## Architecture

Embedded **SoC + SPI firmware** 
**no** Wi‑Fi/Ethernet/IP stack on this product; 
camera ↔ parent over **proprietary RF** 
see threat model + [[01b-internal-inspection-BOM#Networking capability]] for reasoning.

*Photos, BOM table, UART pin legend, “why not Linux”, and TP list live in **[[01b-internal-inspection-BOM]]**.*



