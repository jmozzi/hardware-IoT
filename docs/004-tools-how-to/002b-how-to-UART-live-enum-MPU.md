## UART-based OS enumeration (generic pattern)
**When**: 
This note describes **device-agnostic UART / shell enumeration** once you already have some kind of shell (typically UART).
This assumes the presence of a Microprocessor architecture (bootloader, root file system, binaries, processes, etc).
The enumeration flow is slightly different from a normal “Linux-on-a-VM” checklist because we care about **bootloaders, flash layout, and embedded constraints**.
For a concrete example see [[003-UART-shell-live-enum]]
### 1. Bootloader-focused checks

- Look at the `bootloader`:
  - Bootloader and kernel versions, root filesystem (RFS) type.
  - Can I drop into a shell (without auth)?
  - Memory locations, partitions.
  - Initialisation scripts and other early config files.
  - Can I interrupt the bootloader (e.g. U‑Boot menu)?

See also: `notes-methodology/009-enumeration/010-uboot-console`.

### 2. Root filesystem & configuration

- From boot logs, `/proc/cmdline`, `mount` and `/proc/mtd`, identify:
  - Root filesystem type and location.
  - Writable folders.
  - Interesting directories (`/var`, `/etc`, `/www`, etc.).
- Check config files:
  - Can I read them?
  - If encrypted, can I later hunt down/reverse the encrypt library/key?

More detail: `notes-methodology/009-enumeration/015-enumerate-root-filesystem`.

### 3. Available binaries and tooling

- What binaries do I have available (`busybox`, `ps`, `netstat`, `tftp`, `nc`, etc.)?
- If insufficient:
  - Stage full `busybox` and other tools from the analysis VM.
  - Use bridging/TFTP as in `notes-methodology/009-enumeration/004-transferring-files-TFTP`.

### 4. Processes, network and logging

- Check running processes and network connections (`ps`, `netstat`).
- Use additional console logging to see what functionality translates to what functions (helps reversing and finding injection points).
- Always:
  - Note down all findings and gathered info.
  - Cross‑reference with your target‑specific enum, e.g. `TP-Link-router/003-UART-shell-live-enum`.

