# TP-Link WR841N — threat model & attack surface

**Purpose**: Make explicit *what* is being secured, *who* might attack it, and *where* this project’s methodology applies. 

**Device class**: Consumer **Wi‑Fi router** — embedded **Linux**, **U-Boot**, **network services**, **web management**, **SPI flash** with kernel + **SquashFS** root filesystem.

## 1. Why this target 

- Represents a **common “smart” embedded class**: full **IP stack**, **remote management**, **many binaries**.
- Attack surface spans **physical debug (UART)**, **local network**, and **software** (kernel, userspace, CGI/web).
- Contrasts with the **VTech BM2700** project: **no Linux**, **no IP**, **RF-only** remote link — see [[0-Vtech-baby-monitor-methodology]]

## 2. Assets (what we protect)

| Asset                               | Notes                                                            |
| ----------------------------------- | ---------------------------------------------------------------- |
| **Administrator credentials**       | Web UI, Dropbear/SSH if enabled; may appear in configs or hashes |
| **Wi‑Fi credentials & LAN privacy** | PSK, SSID, client data transiting the AP                         |
| **Firmware integrity**              | Flash image; tampering could persist backdoors                   |
| **Management plane**                | HTTP(S) daemon, UPnP, TR-069-style stacks (vendor-dependent)     |
| **Debug / maintenance access**      | UART, bootloader menus, TFTP recovery                            |
Note: TR-069-style stacks means: all the software (on devices + servers) that lets an ISP remotely control and monitor home network equipment using TR-069

## 3. Trust boundaries
Trust boundaries = the point in a system where the level of trust changes (data crossing from something less trusted to more trusted or vice versa)
- input validation, identity authentication, enforced security rules should happen at trust boundaries
- the home router threat model is: from untrusted -> to trusted
```
Internet / WAN  ──►  Router (SoC + Linux)  ◄──►  LAN clients
                          │
                    Physical attacker
                    (UART, flash, JTAG)
```

- **WAN boundary**: 
	- Risk: attacker may hit exposed services (if any) with remote exploits (e.g. web UI, TR-069 client etc), credential bruteforce, malformed packets targeting kernel / network stack.
	- Mitigate: drop unsolicited inbound traffic, input validation, disable / lock down remote management if not needed, rate limiting, authentication
- **LAN boundary**: 
	- Risk: attacker on Wi‑Fi/Ethernet can reach web UI and services, lateral movement, abuse of UPnP, local APIs
	- Mitigate: segment network, disable insecure protocols (e.g. telnet), authentication for admin access
- **Physical boundary**: 
	- Risk: attacker with device can use **UART**, **SPI flash dump**, possibly **JTAG** with *highest privilege*; dumping firmware from flash, extract credentials / keys, bypass OS protection via UART / JTAG, install persistent backdoors
	- Mitigate: disable / lock debug interfaces (UART, JTAG, etc), use secure boot (verify firmware signatures to prevent modifying firmware, though it does not prevent dumping and analysing firmware), encrypt sensitive data at rest (with appropriate key management, e.g. derived at runtime, bound to hardware (fuses, etc), stored in a secure element); these mitigations can be bypassed but an attacker would need more advanced techniques such as glitching attacks (voltage / clock fault injection), exploiting bootloader bugs, extracting signing keys, etc

## 4. Attacker personas (relevant to this lab)

| Persona | Capability | Typical goals |
|---------|------------|----------------|
| **LAN attacker** | On same network as router | Misconfig abuse, creds, command injection via web UI |
| **Physical attacker** | Brief or prolonged hardware access | UART shell, flash dump, bootloader abuse |
| **Firmware analyst** | Image from vendor or dump | Static analysis, hardcoded secrets, vuln research |

*This repo’s hands-on work* emphasises **physical + LAN lab** (UART, bridged VM, firmware dump), not internet-wide scanning.

## 5. Attack surface (by interface)

### 5.1 Physical / hardware

| Vector        | Present on WR841N?            | Project relevance                                      |
| ------------- | ----------------------------- | ------------------------------------------------------ |
| **UART**      | Yes (header/pads)             | Unauthenticated **root shell** in lab                  |
| **SPI flash** | Yes                           | Full image via **ROM programmer** → `binwalk` / Ghidra |
| **JTAG**      | SoC-dependent; not focus here | Optional deeper debug                                  |

### 5.2 Boot & pre-OS

| Vector             | Notes                                                                |
| ------------------ | -------------------------------------------------------------------- |
| **U-Boot**         | May be interruptible; env vars, `tftpboot`, memory commands possible |
| **Kernel cmdline** | Reveals **rootfs** type, **init**, **console**                       |

### 5.3 Network (IP)

| Vector                 | Notes                                                                               |
| ---------------------- | ----------------------------------------------------------------------------------- |
| **Open TCP/UDP ports** | `nmap` map to binaries in firmware                                                  |
| **Web UI**             | Primary **user input** surface; **command injection** via `system()`-style wrappers |
| **CVE databases**      | Correlate kernel/httpd versions with known issues                                   |

### 5.4 Software / filesystem

| Vector | Notes |
|--------|--------|
| **SquashFS rootfs** | Enumerate `/www`, `/lib`, `/etc`; encrypted configs → reverse **decrypt** in `.so` |
| **Processes** | `ps` / BusyBox — what runs as root, what listens |

## 6. Threat model summary (STRIDE-style mapping)

| Category | Examples on this device |
|----------|-------------------------|
| **Spoofing** | Weak or default creds; session handling in web UI |
| **Tampering** | Flash rewrite if attacker has physical access; malicious firmware |
| **Repudiation** | Less central for a home router lab |
| **Information disclosure** | UART logs, `/etc` files, decrypted XML configs |
| **Denial of service** | Crash services via malformed input; RF jam out of scope for IP router |
| **Elevation of privilege** | Root UART; kernel LPE if old kernel version |

## 7. Mapping methodology → attack surface

| Methodology step (`00-TP-Link-router-methodology.md`) | Surfaces exercised                                            |
| ----------------------------------------------------- | ------------------------------------------------------------- |
| Physical / OSINT                                      | BOM, UART, flash chip                                         |
| UART + runtime enum                                   | **Confidentiality** of logs/creds; **privilege** (root shell) |
| Network recon                                         | **LAN** service exposure                                      |
| Firmware + rootfs                                     | **Tampering** analysis, **info disclosure** in static data    |
| Reversing / `util_execSystem`                         | **Integrity** of input validation; **injection**              |


## 8. Terminology: “threat model” vs “attack surface”

- **Attack surface**: *enumeration* of entry points (UART, port 80, flash, …).
- **Threat model**: *who*, *what assets*, *trust boundaries*, and *how* those entry points chain into impact.

This file does both briefly.
