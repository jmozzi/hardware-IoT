# OSINT - datasheets
### CPU Madiatek
`MEDIATEK MT7628NN` - CPU 
System On Chip (SoC) containing CPU. Important details included that this is a purpose-built SoC for `N300` routers. The CPU is `MIPS24KEc`, which supports `Linux 2.6.36 SDK` and `Linux 3.10 SDK`
> Interfaces with flash memory (ROM) via SPI (Serial Peripheral Interface).
### RAM
`ESMT M13S256161A` , DRAM 32 Kb
### ROM
`cFeon QH32B-104HIP` - ROM (firmware)
Full part number: `EN25Q32B-104HIP`
`alldatasheets.com` has the datasheet here showing pinouts and other information:
`https://oldwiki.archive.openwrt.org/_media/media/datasheets/flash/en25q32.pdf`
`https://www.alldatasheet.com/datasheet-pdf/pdf/458184/EON/EN25Q32B-104HIP.html`

Noted as `Flash` ROM that communicates via `SPI`:
- contains firmware (underlying OS and all additional software for the embedded system)
--> my target as it contains:
- file system
- binaries to try reverse engineer to understand functionality and vulnerabilities
## known CVEs
check github/blogs/`opencve.io ` etc
`TP-Link TL-WR841N` router, particularly older versions (V9, V11, V13, V14), is affected by several vulnerabilities:
- **CVE-2025-9014 (Null Pointer Dereference):** A vulnerability in the referrer header check of the web portal, caused by improper input validation. **Impact:** A remote, unauthenticated attacker can cause a Denial of Service (DoS) on the web portal service. **Affected Firmware:** Versions prior to **250908** (September 8, 2025).
- **CVE-2023-33538 (Command Injection):** This high-risk vulnerability affects multiple TP-Link models, including the TL-WR841N, and allows remote code execution via a specially crafted HTTP request (specifically the `SID1` parameter).
- **CVE-2023-50224 (Information Disclosure):** Affects the `dropbearpwd` component on TP-Link WR841N, allowing network-adjacent attackers to access stored credentials.
- **CVE-2025-9377 (Critical):** An authenticated remote command execution (RCE) vulnerability exists in the Parental Control page on TL-WR841N/ND(MS) V9, affecting versions **before 241108**. This is included in CISA's Known Exploited Vulnerabilities Catalog.
- **CVE-2023-39745 (High):** Affects various versions (including V8), allowing for a Denial of Service (DoS) via a crafted GET request in the Access Control component.
- **CVE-2022-30024:** A buffer overflow in the httpd daemon on TL-WR841N V12 (firmware version 3.16.9).
- **CVE-2020-35576:** A remote code execution (RCE) vulnerability in the TL-WR841N.
- **JVNVU#92444096 (CVE-2020-xxxx):** Affects TL-WR841N V13 (JP) with firmware versions prior to 201216.