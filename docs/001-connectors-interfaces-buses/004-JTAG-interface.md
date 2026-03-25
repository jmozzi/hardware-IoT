sources: Book microcontroller exploits
other sources, can't remember

# JTAG - what is is?
> standardised debug/test interface (scan chain, boundary scan)
- for debugging and failure analysis, most chips (microcontroller chips) implement some variant of teh JTAG protocol in hardware

The classic variant has 4 signal wires:
- `TDI` - serial input
- `TDO` - serial output
- `TCK` - clock
- `TMS` - selects the mode, letting the debugger move the target state machine between different registers
	- all those details are abstracted away by the debugger hardware and software (you only need to know until you write your own)
- `TRST` - is sometimes included

multiple 2-wire variants eist for easier routing, such as:
- `cJTAG`
- `SWD` single-wired debug
- `spy-bi-wire`

If chip is unlocked:
- you can connect  a JTAG adapter to dump the chip
- and use a debugger to export the full range of flash memory to disk
If chip is locked:
- often done via a fuse or a nonvolatile memory flag
- that way the JTAG port is fully or partially disabled to prevent readout

Full JTAG lock:
- often bypassed by some sort of fault injection
	- aka the electrical, photovoltaic or electromagnetic requirements of the chip are briefly violated to bypass a protection mechanism
- Example: `STM32` chip:
	- full lock can be bypassed/degraded to partial lock by a supply voltage glitch after reset
- Example: `MSP430` chps:
	- fall from full lock to unlocked state if hit by a camera flash

Partial JTAG lock
- trickier, because they are very diverse
## JTAG pins
Common signal names you will see:

- **VTref / VREF** — target reference voltage. This is _not_ a signal; it tells the adapter the target I/O voltage (3.3V, 1.8V). Always measure this before connecting a debugger.
- **TCK** — Test Clock (JTAG) / **SWCLK** in SWD
- **TMS** — Test Mode Select (JTAG) / **SWDIO** in SWD (bidirectional)
- **TDI** — Test Data In (JTAG)
- **TDO** — Test Data Out (JTAG)
- **TRST / nTRST** — optional JTAG test reset (active low)
- **SRST / nSRST** — system reset (may also be exposed)
- **GND** — ground reference (one or more pins)
- VTref  - Target reference voltage (very important!)

Important note: many ARM Cortex-M parts **do not require full 4-wire JTAG**; they commonly use **SWD**, which uses only **SWCLK** and **SWDIO** plus VTref, GND, and often SRST.

ARM standard layout:
```
  +-------------------+
  | 1  VTref     2 GND
  | 3  TMS/SWDIO 4 GND
  | 5  TCK/SWCLK 6 GND
  | 7  TDO       8 GND
  | 9  TDI      10 GND
  +-------------------+

```
## Common physical connectors

- **10‑pin 1.27 mm (2×5)** Cortex debug connector (common on many dev/embedded boards).
    - Pin 1 is usually **VTref**. The 10‑pin layout alternates signal and ground pins.
- **20‑pin 2×10** ARM JTAG connector (older boards / development boards).
- Or **custom single row headers / test pads** — many products expose JTAG on an unlabelled pad/string.
## automated JTAG pin scanning (JtagEnum)
**JtagEnum** by Black Hills InfoSec — a Python tool to scan JTAG chains
https://github.com/cyphunk/JTAGenum
https://deadhacker.com/2010/02/03/jtag-enumeration/
## how to connect & extract firmware
connect over JTAG to your target
and how to extract data from the internal memory of the microcontroller

Wiring up debugger: eg J-Link, ST-Link or FTDI debugger
Microcontroller -> JTAG debugger
```
Target MCU         Debugger
----------         --------
GND         <---   GND
VREF        <---   VTref (sense only, not power!)
TCK         <-->   TCK
TMS         <-->   TMS
TDI         <-->   TDI
TDO         <-->   TDO
nSRST (opt) <-->   SRST
nTRST (opt) <-->   TRST
```
`VTref` tells the debugger what voltage the target I/O is using (e.g., 1.8V / 3.3V)
- Always **connect GND first**
- Be sure your **debugger operates at the correct logic voltage**
- If your board is 1.8V or 2.5V, use a level shifter or a debugger that supports low-voltage IO
## openocd
launch `openocd`:
- find correct config files
```
# For STM32F1:
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg
# for ESP32:
openocd -f interface/ftdi/esp32_devkitj_v1.cfg -f target/esp32.cfg
```
- wait for it to start... should see output like this
```

```
- open telnet or nc session to control openOCD
```
telnet localhost 444
or:
nc localhost 444
```
- halt teh CPU to safely read memory
```
> halt
```
- dump flash memory firmware
```
> dump_image firmware.bin 0x08000000 0x40000

```
Where:
- `firmware.bin` = output file
- `0x08000000` = start address of flash (typical for STM32)
- `0x40000` = number of bytes (256 KB)
The resulting `firmware.bin` is a raw binary dump of the internal flash.

- disconnect
```
> resume  # optional, let CPU run again
> shutdown # clean exit
```
- optional: analyze firmware
```
binwalk firmware.bin
strings firmware.bin | less
```
or use `ghidra`

# task
- find hardcoded password from extracted firmware, modify it, write it back, and log in  (patch firmware on the fly)
- 2 ways to do it:
	- offline and write back
	- or: live patchign in RAM via JTAG
## offline patch (firware extraction) and write-back
1. Extract firmware using JTAG
2. Analyze it locally with tools (e.g. `binwalk`, `Ghidra`, `IDA`, `strings`)
3. Find the password or password check routine
4. Modify the binary (e.g. `hexedit`, Ghidra patch)
5. Write the modified firmware back to flash via JTAG
6. Boot the device and log in with new credentials or bypassed check

Tools used:
- `binwalk` — split firmware, locate embedded file systems
- `strings` — look for hardcoded strings like passwords
- `Ghidra` — reverse engineer and find check routines
- `hexedit` — edit password inline or nop out a compare instruction
- `openocd` — to `flash_image` or `load_image` the modified firmware

Example Ghidra code that shows password check
```
if (strcmp(input, "admin123") == 0) {
    grant_access();
}
```
- Replace `"admin123"` with `"hacked!"`
- OR patch the check to always return `true` (e.g. `mov r0, #0` → `mov r0, #1`)
- OR NOP out the `strcmp` entirely

flash it back with open ocd;
```
> halt
> flash write_image erase patched.bin 0x08000000
> reset
```
log in with new password
## live patching in RAM via JTAG (on the fly patch)
Use this when:
- Flash is locked for writing
- You only want a temporary bypass
- You're exploring in real time (e.g., during a bootloader process)
example flow:
```
> halt
> mdw 0x08004123 1    # Read memory at location of strcmp
> mww 0x08004123 0xE1A00000  # NOP out instruction (e.g. ARM NOP: MOV R0, R0)
> resume
```
If you know the address of a password check or compare instruction, you can modify it live.

**Bonus**: You can set breakpoints and watch memory using JTAG too:
```
> bp 0x08004123 4 hw
> resume
```
### how to find the hardcoded password
- `strings firmware.bin | grep -i pass`
- `binwalk -e firmware.bin` → extract files (e.g., web interface scripts)
- Ghidra → open binary, search for `"strcmp"`, `"memcmp"`, `"password"` in decompiled functions
- Look for:
    - Plaintext strings
    - Password check logic
    - User login functions