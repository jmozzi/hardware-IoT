This methodology file is meant as the **generic roadmap**.  
For concrete walkthroughs refer to project folders such as:
- hardware-IoT-projects/TP-Link-router
- hardware-IoT-projects/Vtech-baby-monitor

# 1. Device enumeration

## 1.1 Target info & setup
- **Target info**: 
	- date: 
	- operator: 
	- target name: 
	- model: 
	- S/N: 
	- photos/screenshots
- **Equipment list**: 
	- model + S/N + firmware/software names & versions.
- **Artifact manifest**: 
	- pre-op hashes (`sha256`) for any firmware/ROM images produced.

## 1.2 Visual inspection / bill of materials
- External inspection / note any external **stickers and labels**: 
	- `FCC ID`: 
	- Note model, hardware revision, and default credentials.
- Internal inspection: 
	- Open device, **photograph** (high res) both sides, note connectors, test points, shielding.
- **Identify** power input(s), test pads (GND/VCC), and any labeling.
- **Map** obvious components: SoC, RAM, flash, RF front-end, PMIC, oscillators, crystals.

For a worked example of this process on a consumer router, see:  [[001-visual-FCC-check]].

## 1.3 OSINT: FCC ID, datasheets, firmware, CVEs
- Search `FCC ID`, datasheets, vendor firmware, existing `CVEs`, public photos/schematics.
- From photos / datasheets, infer:
	- likely `CPU` / `SoC` family
	- flash type (`SPI NOR` vs `NAND`, package, capacity)
	- presence of `JTAG`, `UART`, `USB`, other debug interfaces
- Collect:
	- vendor firmware images and changelogs
	- public exploits and prior research on the SoC / platform

## 1.4 Power and basic electrical checks
- Verify board **input voltage** (e.g. 9V barrel jack).
- Confirm **ground connection(s)** on board.
- Identify and, if needed, verify presence of **low‑voltage rails** (3.3V, 1.8V, etc.).
- Look for candidate **debug headers** (often 4‑pin or 5‑pin for `UART`).

For continuity / voltage test details see:  [[001b-how-to-multimeter]]

## 1.5 Suspected UART identification
Use multimeter / logic analyser to confirm a suspected `UART` header:
- `VCC`: voltage at idle close to 3.3V or target logic level.
- `GND`: continuity to board ground.
- `RX`: ~0V idle, no continuity to ground.
- `TX`: ~3.3V idle, activity (voltage fluctuations) during boot.
- Optionally, trace PCB tracks from header to SoC pins and confirm with datasheet.

Relevant background:
- [[001-UART-interface]] 
- [[002a-how-to-USB-to-serial-adapter (UART)]] 

Logic analyser usage example (decoding UART traffic):  [[002c-tryout-logic-analyser]] 

## 1.6 Interface mapping and board tracing
- Capture high‑resolution photos.
- Manually trace important nets (UART, SPI flash, JTAG) from headers to chips.
- Sketch or document:
	- Which header pin goes where.
	- Which flash chip is used and how it is wired (for later ROM dumping).

For a high‑level comparison of UART/SPI/JTAG/I2C/etc. see:  [[000-summary]]

# 2. Live access and runtime enumeration

Once I have a shell (typically via UART), I switch to **runtime enumeration** of bootloader, kernel and userspace. General approach if Linux, filesystem and binaries are present:

## 2.1 Bootloader enumeration (e.g. U‑Boot)
- Capture full boot log (via `screen`, `minicom`, etc.).
- Identify:
	- Bootloader name and version (e.g. `U-Boot 1.1.3`, vendor fork).
	- Memory map, RAM size.
	- Flash layout hints (printed partition names, `mtd` indices).
	- Whether boot can be interrupted (boot menu / interactive shell).
- If I can interrupt the bootloader:
	- List available commands.
	- Look for `tftpboot`, `printenv`, `md`, `mw`, `nand`, `sf`, etc.
	- Consider using bootloader facilities to dump flash or boot your own kernel.

Example implementation of UART live enumeration workflow on `TP-Link WR841N`:  [[003-UART-shell-live-enum]]
More notes on [[002b-how-to-UART-live-enum-MPU]]

## 2.2 Kernel and root filesystem characteristics
From boot logs and `/proc`:
- Kernel version (e.g. `2.6.36`), build system (e.g. `buildroot`).
- CPU architecture (e.g. `MIPS`, little vs big endian).
- Root filesystem type (e.g. `squashfs`, `jffs2`) and location (e.g. `/dev/mtdblock2`).
- Init binary (e.g. `init=/sbin/init` on kernel cmdline).

These details determine:
- Which cross‑toolchain / emulation setup you need.
- How you later extract/emulate the firmware image.

More detailed notes on firmware: [[005-firmware]].

## 2.3 Writable storage and staging area for tools
- Use `mount` and simple write tests to identify writable paths (often `/var` or `/var/tmp`).
- Create a dedicated tools directory (e.g. `/var/tmp/_tools`).
- Stage cross‑compiled helpers (e.g. full `busybox-mipsel`, `nc`, custom binaries) via `TFTP` or `HTTP`.

File transfer notes:  [[002e-transferring-files-TFTP]]

## 2.4 Basic OS enumeration (embedded Linux focus)
- Identify available commands (`busybox`, `ps`, `netstat`, `ifconfig`, `iptables`, `uci`, etc.).
- Enumerate:
	- Users and passwords (`/etc/passwd`, `/etc/shadow`, config data).
	- Running processes and ownership (`ps`).
	- Listening sockets and bound addresses (`netstat`).
	- Init scripts (e.g. `/etc/init.d/rcS`) and service startup logic.
- Look for:
	- Non‑standard binaries and daemons.
	- Debug / backdoor services.
	- Evidence of least‑privilege violations (everything running as `root` / `admin`).

Generic enumeration note:  [[002f-nc-shell]], [[002g-check-ps-and-netstat]], 
Example on `TP-Link WR841N`: see the *Findings* section in [[003-UART-shell-live-enum]].

## 2.5 Configuration and secret hunting
- Grep recursively for interesting keywords:
	- `pass`, `admin`, `root`, `api`, `.com`, `.xml`, `.conf`, `key`, etc.
- Focus on:
	- `/etc`, `/var`, `/var/tmp`, and device‑specific state dirs.
	- NVRAM / config partitions visible via `/proc/mtd`.
- When you find hashes:
	- Save them with context (which service, which user).
	- Crack with `hashcat` using appropriate mode (e.g. `-m 500` for MD5 crypt).

Methodology for `rootfs` / `config` enumeration:  [[004b-enum-root-filesystem]].
Hash‑cracking example based on the `TP-Link` project:  [[003-UART-shell-live-enum]] (Crack Hashes section).

## 2.6 Console logging as a map to functions
- While interacting with the web UI or services, watch UART / console logs.
- **Goal**:
	- Build a list of **function names** and **commands** associated with specific actions.
	- Identify obvious system call wrappers like `util_execSystem` as potential **command‑injection targets**.
- **Typical workflow**:
	- Trigger actions in the web UI (login, change SSID, run diagnostics).
	- Note printed function names and command lines (e.g. `iwpriv`, `ping`, etc.).
	- Store these names for later when searching inside libraries with `strings` or during reversing.

Console‑logging as enumeration technique:  [[002i-how-to-console-logging]]
Concrete example of `util_execSystem` and injection in the router project:  [[007-util_execSystem-command injection]]

# 3. Firmware acquisition

**Goal**: obtain a **bit‑accurate copy of firmware** matching the target device.

## 3.1 Sources of firmware
- Vendor firmware download (online portal).
- Full flash dump via:
	- SPI flash programmer (e.g. `CH341A`) attached directly to flash chip.
	- Bootloader protocol (e.g. `tftpboot`, custom read commands over UART).
	- In‑system dump from shell (e.g. `dd if=/dev/mtdX of=/tmp/part.bin`).
- Always:
	- Check voltage range (3.3V vs 5V) before attaching programmers.
	- Match programmer pinout to chip orientation (pin 1 marker, red stripe, etc.).

Firmware extraction methods overview:  [[010-Firmware extraction methods]]
ROM programmer workflow:  [[003-how-to-extract-firmware-w-ROM-Programmer]]

## 3.2 Hashing and artefact tracking
- For every acquired image:
	- Store filename, origin (vendor / flash dump / partition), date, and hash (e.g. SHA‑256).
	- Keep raw images immutable; work on copies.

# 4. Firmware analysis and filesystem extraction

Once I have a firmware image:

## 4.1 Quick sanity checks with `strings`
- `strings -n 10 <filename>`
	- Look for bootloader / kernel banners, web UI text, XML tags, etc.
	- Observe where text stops and “gibberish” starts (compressed or encrypted sections).

Background note:  [[003c-how-to-firmware-extraction-analysis]]

## 4.2 Structural analysis with `binwalk`
- **Identify sections:**
	- Bootloader.
	- Kernel (often compressed).
	- Root filesystem (e.g. `squashfs`).
	- Additional partitions (e.g. `config`, `radio`) that may not be auto‑detected.
- **Use:**
	- `binwalk <image>` – layout.
	- `binwalk -E <image>` – entropy, hints of compression/encryption.
	- `binwalk -e <image>` – automated extraction.

If automated extraction fails or misses parts (e.g. U‑Boot, config partitions), use the **manual extraction** approach in [[003c-how-to-firmware-extraction-analysis#How to extract manually]].

## 4.3 Exploring extracted root filesystem
- Typical interesting paths:
	- `/bin`, `/sbin` – core binaries, init system.
	- `/usr/bin`, `/usr/sbin` – network daemons, `httpd`, `miniupnpd`, TR‑069 agents, etc.
	- `/lib` – shared libraries (`.so` files) where most vendor logic and crypto lives.
	- `/www` or similar – web UI, CGI scripts, config forms, JS validation.
- Use `strings`, `grep`, and `find` to:
	- Locate config files: `*.xml`, `*.conf`, `*.dat` etc.
	- Identify references to API endpoints, credentials, encryption keys.

Generic enumeration of extracted filesystems:  [[003b-how-to-enumerate-root-filesystem]]

## 4.4 Dealing with encrypted / obfuscated config files
**Goal**: find and reverse the **decrypt function** for config files such as `default_config.xml`.

**Method:**
- In extracted `rootfs`:
	- Identify unreadable XML / config files (gibberish instead of text).
	- Search libraries for references to those filenames, e.g.:  
	`strings -f /lib/* | grep "default_config.xml"`.
	- The library that refers to these files (e.g. `libcmm.so`) likely contains the decrypt logic.
	- Reverse the decrypt routine and recover keys, then decrypt configs offline.

Methodology note:  [[004b-how-to-decrypt-config-files]]
Worked example `TP-Link WR841N`:  [[004a-how-to-Ghidra]]

# 5. Reversing

## 5.1 Instruction set and tooling
- Identify architecture (e.g. `MIPS32`, endianness) via `file` on binaries.
- Set up reverser (e.g. `Ghidra`):
	- New project.
	- Import files of interest (shared libraries, init binaries, web daemons).

General  [[004a-how-to-Ghidra]].

## 5.2 Mapping logs to code
- Take the list of function names from console logs and config parsing (e.g. `util_execSystem`, `dm_decryptFile`, `aol_wlan_ra_setSec`, etc.).
- Use `strings` and `Ghidra` search to locate those functions in libraries.
- For each candidate:
	- Inspect decompiled code.
	- Rename variables and re‑type them based on log messages and error strings.

Example workflow and naming strategy is captured in:  [[005-reverse-decrypt-function]]

## 5.3 Crypto and key extraction
- Use:
	- Error strings and debug messages to infer algorithms (e.g. `DES decrypt error`).
	- Constant arrays and key schedules in data sections for candidate keys.
- Once key & algorithm are known:
	- Re‑implement decryption offline.
	- Decrypt config files and validate results.

Example: DES key discovery for config decryption on `TP-Link WR841N`:  [[005-reverse-decrypt-function]]

## 5.4 Example: command injection via system wrappers
- Identify wrapper functions that accept user input (e.g. from web UI) and pass it to `system()` or equivalent.
- Confirm from logs what exact command line is built.
- Assess:
	- Input validation and escaping.
	- Possibility of injecting shell meta characters (`;`, `&&`, `|`, etc.).

Methodology and example:  [[007-util_execSystem-command injection]]

# 6. Putting it together

In practice, the above steps form a loop:
1. **Enumerate hardware and live system** (UART, bootloader, kernel, `rootfs`, processes).
2. **Acquire and analyse firmware** (`binwalk`, `squashfs` extraction, config hunting).
3. **Reverse key components** (config decryption, system wrappers, network services).
4. **Develop and validate exploits** (command injection, credential recovery, backdoor insertion).



