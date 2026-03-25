# 1. Overview

- **Target**: `TP-Link WR841N` router
- **Goal**:
	- Physical inspection and UART bring‑up.
	- Live enumeration over UART (bootloader, kernel, rootfs, configs).
	- Firmware extraction and filesystem analysis.
	- Reversing config decryption and system wrappers.
	- Identifying and exploring command‑injection‑style issues.

# 2. High‑level flow of this project

1. **Physical enum & OSINT**
	- Visual inspection, FCC ID lookup, chip identification.  
	- Internal inspection and OSINT on chips
	- Confirmed presence of UART header; verified voltages.
2. **Bringing up UART**
	- Confirmed UART pinout via multimeter and logic analyser.  
	- Attached USB‑to‑serial adapter and captured boot logs.
3. **UART shell and runtime enum**
	- Obtained unauthenticated root shell over UART.
	- Performed live enumeration of bootloader, kernel, rootfs, and processes.  
4. **Firmware extraction**
	- Dumped firmware from SPI flash using an external ROM programmer.
	- Analysed and extracted the `SquashFS` root filesystem with `binwalk`.  
5. **Root filesystem enumeration**
	- Mapped out `/bin`, `/sbin`, `/usr`, `/lib`, `/etc`, `/www` inside extracted rootfs.
	- Identified interesting binaries. 
6. **Config decryption path**
	- From runtime enum: discovered encrypted XML configs (`/etc/default_config.xml`, `/etc/reduced_data_model.xml`).
	- From `rootfs`: located references to those files in `libcmm.so`.
	- Reversed the decrypt function and recovered how configs are handled.  
7. **Command‑injection surface**
	- Observed `util_execSystem` usage in console logs when using the web UI.
	- Mapped logs to the underlying binary and assessed injection possibilities (is there user input sanitisation?).

For a **contrasting** device class (MCU, no IP, RF link): see [[0-Vtech-baby-monitor-methodology]]

