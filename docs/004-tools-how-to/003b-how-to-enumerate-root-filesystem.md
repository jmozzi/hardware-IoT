# Enumerating the extracted root filesystem

**When:** You have extracted the root filesystem (e.g. `SquashFS` via `binwalk`) from a firmware image.  

## Scope
- **Full pentest:** enumerate all files, binaries, passwords, API keys, URLs, etc.
- **Focused aim (here):** Relate what I saw during live UART enumeration [[002b-how-to-UART-live-enum-MPU]] and web portal use to the actual files in the `rootfs` — config paths, libraries that implement the logged functions, and decrypt logic for encrypted configs. This makes reversing easier.

## Relate log labels to binaries and libraries
- Use my list of function names from console logging: [[002i-how-to-console-logging]].
- Search for those names in the extracted `rootfs`. Reversing usually focuses on `/lib` (shared objects). 
	- Example: `strings -f /lib/* | grep "oal_wlan_ra_setWlanBasicCfg"` → identifies the library that implements that function.
- Find config files: 
	- `find . -name "*.xml"` (e.g. inside `squashfs-root`).
- If configs are encrypted (gibberish when viewed): in `/lib` search for references to those filenames, e.g. 
	- `strings -f * | grep ".xml"` — the library that loads them likely contains the decrypt function.
- Reverse that decrypt function: see [[004a-how-to-Ghidra]].
	- Worked example: [[005-reverse-decrypt-function]].

