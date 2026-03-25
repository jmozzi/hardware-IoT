# Internal visual inspection VTech BM2700
Photographs of the devices' PCB boards:

## Parent Unit:
Full view:  
![Screenshot|398](images/parent_unit.png)

CPU (A) & Flash (B) on parent unit:  
![Screenshot|401](images/parent_unit_chips1.png)

UART connectors (`Tx`, `GND`, `Rx`) on parent unit:  
![Screenshot|397](images/Pasted%20image%2020260320100716.png)
## Baby Unit:
Full view:  
![Screenshot|397](images/baby_unit.png)

CPU (A) and Flash(B) on baby unit:  
![Screenshot|395](images/baby_unit_chips1.png)
## Bill of materials (BOM)
BOM table for parent unit:

| Component                 | Marking                        | Likely function                                                                                                                                    |
| ------------------------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| SoC / baseband  processor | MW1892D <br>C7THV32867.Q 20480 | - RF baseband decoding<br>- MJPEG video decoding<br>- LCD driving/control<br>- audio processing<br>- MCU control logic<br>- often use custom ASICs |
| Flash SPI NOR             | H25S80                         | - likely stores firmware, boot code, system config (extraction target , see [[04-extract-firmware]])                                               |
| RF module                 | shielded area                  | camera ↔ parent link, proprietary 2.4 GHz FHSS link, see [[00-Vtech-baby-monitor-threat-model]]                                                    |
| Crystal                   | D16.00                         | 16.00 MHz<br>likely the **reference oscillator for the RF subsystem**                                                                              |
| UART pads                 |                                | factory / test pads - not a Linux shell                                                                                                            |
| audio amplifier           | 8002B CM7Q0D.1                 | speaker SPK1                                                                                                                                       |

## MW1892D - SoC 
**Marked `A` on above images:**
- **~1 MB flash** strongly implies **not** a Linux-class camera SoC (those usually want **much** larger NOR/NAND). 
	- So: **bare-metal / RTOS-style** firmware, **not** IP camera stack.
- **MW1892D** may be **house markings**, not the die marketing name.

## H25S80  - SPI Flash
**Marked `B` on above images:**

|        |                                                                                    |
| ------ | ---------------------------------------------------------------------------------- |
| Family | EON/ESMT **25S80-class** SPI NOR                                                   |
| Size   | **8 Mbit (1 MB)**                                                                  |
| I/F    | SPI (modes 0/3), **1.65–1.95 V**, 256-byte pages, ~75 MHz class                    |
| Role   | Stores bootloader, firmware, settings.                                             |
| Notes  | Small flash ⇒ **architecture ceiling** (MCU / compact RTOS, not big Linux rootfs). 
see [[04-extract-firmware]]
## UART interface 
The following surface mount test points, or pads can be seen:
```
COM2 GND, COM5 TX, COM6 USBDP (USB data +), COM7 USBDM (USB data -), COM4 RX, COM1 +6V (power rail)
```
See [[03a-UART -live-enum]] on how I connect a UART-to-serial adapter to these UART test points to enumerate the boot sequence.
- **+6 V** is a **power rail**; remember not to tie to a 3.3 V USB–TTL adapter.    
![Screenshot|210](images/UART.png)

> Boot/menu strings reference **ATE**, **Debug info**, **LCD**  **menu interface**, not POSIX shell. 
> Candidate for **fuzzing** (odd inputs, long strings) 

What I can try with these firmware menu interfaces:
- send unexpected input
- fuzzing commands
- long strings (buffer issues)

This might:
- expose hidden commands
- allow memory access
- enable test modes

## Other test pads
```
TP12, 15, 13, 17, 26, 18, 35, 34, 16, 22
```
- These are **test points** used during manufacturing.
- Tracing them can reveal **additional debugging interfaces**.
They may connect to:
- JTAG
- SPI flash lines
- power rails
- RF test signals
Try:
- follow PCB traces
- check continuity with a multimeter
- compare with SoC pins

## RF section & audio
- **Bottom-left shield** (`[ RF SHIELD ]`): likely transceiver / synth / filtering which matches **FHSS** documentation.  
- **16 MHz** crystal at RF section: **reference for RF subsystem** (PLL → hop synthesizer).  
- **8002B**: SoC audio out → 8002B → **SPK1** (red wires in photos).



# Networking capability

| Observation                          | Conclusion                                                          |
| ------------------------------------ | ------------------------------------------------------------------- |
| Shielded RF block, proprietary link  | Not Wi‑Fi AP/client; **no** TCP/IP requirement for normal operation |
| SoC + 1 MB SPI                       | **Not** a typical Linux AP SoC footprint                            |
| No RJ45, no Ethernet magnetics/PHY   | No Ethernet                                                         |
| No ESP/Broadcom/Realtek Wi‑Fi module | No obvious 802.11 stack on PCB                                      |
| Antenna structure                    | **Proprietary 2.4 GHz** (FHSS), not consumer Wi‑Fi layout only      |
| UART = ATE/debug strings             | Factory test path, not network login                                |

**Net:** attack surface is **RF + physical + firmware**, not LAN services — aligns with [[00-Vtech-baby-monitor-threat-model]].



