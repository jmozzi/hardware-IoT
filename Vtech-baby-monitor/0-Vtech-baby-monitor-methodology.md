# 1. Overview

- **Target**: VTech **BM2700** baby monitor (parent unit and camera unit; work so far centred on **parent unit** with display and controls).

- **Architecture (contrast with a Linux router)**:
	- **MCU-class SoC** (`MW1892D`, ~132 MHz): not a general-purpose Linux SoC.
	- **SPI NOR flash** (e.g. `H25S80` / EN25 family, **1 MB** class): stores bootloader + firmware; **no SquashFS / root filesystem**.
	- **No TCP/IP stack**: no Wi‑Fi AP, no web UI, no SSH/telnet; link is **2.4 GHz FHSS** between paired units.
	- **Pre-paired RF**: trust is bound to factory pairing / device identity, not network credentials.
	- **Factory / engineering exposure**: UART exposes a **test console** (ATE, debug info, LCD settings), not an interactive Linux shell.

- **Goal**:
	- Document target, BOM, and OSINT.
	- Map **attack surface** and **threat model** (proximity RF + physical hardware.
	- **On-board testing**: voltages, continuity, safe UART bring-up.
	- **Live UART enumeration**: boot logs, factory menu behaviour, **no** U-Boot shell / kernel / `/etc`.
	- **Firmware extraction**: dump SPI flash (ROM programmer / clip); *in progress*, see [[04-extract-firmware]].
	- **Future**: static analysis (`strings`, Ghidra on raw firmware), optional **SDR / protocol** work on FHSS link.

# 2. High-level flow of this project

1. **Attack surface & threat framing**  
	Consolidate RF vs hardware vs firmware angles.
2. **Target info 
	Record model, S/N, photos, equipment list; plan **SHA-256** hashes for any flash dumps when available.
2. **External & internal inspection (BOM)**  
	Identify SoC, flash, RF front-end, crystals, test pads.
3. **OSINT**  
	Datasheets for flash / SoC where public; FCC or regional filings if applicable; known CVEs for class of device.
4. **On-board testing**  
	Safe power, GND reference, logic levels before UART or programmer.
5. **UART / factory console (live enum, not a Linux shell)**  
	Capture boot sequence; enumerate test menu (ATE, debug, LCD).
6. **Firmware extraction (planned / blocked)**  
	Identify SPI flash pinout; use clip + `flashrom` / `CH341A`; if in-circuit read fails (brownout / shared VCC), isolate flash (e.g. lift VCC leg).
7. **Static analysis & RF (future)**  
	After a dump: `strings`, Ghidra, map flash regions; optionally SDR capture of FHSS traffic for confidentiality / pairing analysis -> ties back to threat model rows for **RF** and **firmware**.

# 3. How this differs from `TP-Link-router` 

| Dimension | TP-Link WR841N | VTech BM2700 |
|-----------|----------------|--------------|
| OS | Embedded **Linux** | **Bare-metal / RTOS-style** firmware |
| Boot | **U-Boot**, kernel cmdline | Vendor bootloader → single firmware image |
| Shell | **Root UART shell** | **Factory test console** (menus, no POSIX shell) |
| Storage model | **Partitions**, **SquashFS** rootfs | **Monolithic flash** / fixed regions |
| Remote attack surface | **LAN / web / services** | **RF link** (proximity), not IP |
| Primary follow-on | Network enum, `binwalk` rootfs, web → `libcmm.so` | Flash dump → raw reversing; optional SDR |

