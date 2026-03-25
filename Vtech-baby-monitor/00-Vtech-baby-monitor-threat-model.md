# VTech BM2700 — threat model & attack surface

**Purpose**: Same *role* as [[000-TP-Link-router-threat-model]], but for an **MCU + RF** baby monitor: **no Linux, no IP stack, no traditional “network attack surface”.**

**Device class**: **2.4 GHz FHSS** digital baby monitor: **direct RF link** between camera and parent unit; **pre-paired** (factory binding) on this SKU.

## 1. Why this target

- Shows a **different embedded security profile** than a Linux router:
	- **Proximity RF** replaces **network capability**
	- **Pairing / identity** replaces **SSID + WPA2**.
	- **Physical access** (UART, flash) is often the **prerequisite** for deep RF analysis.
- Pairs with **TP-Link WR841N**: same *skills* (OSINT, hardware, UART, flash, reversing) applied to a **different architecture and threat landscape**.

## 2. Assets (what we protect)

| Asset                         | Notes                                                                                                                  |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Audio / video privacy**     | Stream over FHSS; impact if cleartext or weak encoding                                                                 |
| **Pairing / binding**         | Which camera ID the parent accepts; pre-pairing reduces user-driven pairing UX but shifts trust to **factory secrets** |
| **Firmware integrity**        | Single SPI NOR holds bootloader & flash image; tampering could alter RF behaviour or remove protections                |
| **Factory / test interfaces** | ATE / debug menus as possible attack surface if exposed                                                                |

## 3. Trust boundaries

```
  Camera unit  ═════ FHSS RF ═════  Parent unit
       │                                │
       └──────── physical access ───────┘
              (attacker with device)
```

- **No WAN/LAN boundary**:  there is **no IP** on this product.
- **RF boundary**: any attacker **within RF range** with suitable **SDR** might passively (or actively) interact with the link, depending on protocol design.
- **Physical boundary**: UART, flash dump, possible **SWD/JTAG** on test pads: strongest position for analyst (and for a thief with the unit) to **dump → reverse → understand RF/crypto**.

## 4. Attacker personas

| Persona | Capability | Typical goals |
|---------|------------|----------------|
| **Proximity eavesdropper** | SDR + antennas near home | Recover audio/video if stream weakly protected |
| **RF-active attacker** | Tx + knowledge of protocol | Jamming, replay (if protocol allows), impersonation |
| **Physical attacker** | Device in hand | UART fuzzing, flash dump, glitching (advanced) |
| **Supply-chain / insider** | Firmware before shipping | Weak pairing keys, backdoors |

*Lab status*: **Firmware dump not yet completed** (see [[04-extract-firmware]]). 

## 5. Attack surface 

| Vector                   | Notes                                                                                                            |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| **2.4 GHz FHSS RF**      | 21-channel hop pattern (from your notes); **SDR** for capture / reverse modulation                               |
| **SPI flash**            | **1 MB** class NOR — **firmware extraction** target; may hold **keys**, hop tables, pairing data                 |
| **UART factory console** | **ATE**, debug info, LCD settings — **command injection / buffer issues**?; also **info leak** via debug strings |
| **Test pads**            | Possible **SWD/JTAG** — full debug if enabled and not fused                                                      |
### RF (2.4 GHz FHSS)

- **Surface:** Over-the-air link between units; **~21 channels**, proprietary framing/modulation.
- **Questions:** Is the **payload encrypted**? Is hopping pattern **predictable**? Can pairing or sync be **replayed**? (Pre-pairing limits *user* pairing attacks but not necessarily **RF capture** or **ID spoofing** if the protocol is weak.)
- **Tools:** SDR (e.g. HackRF), **GNU Radio**, **Universal Radio Hacker**.
- **Realistic impact:** **Passive interception** -> demodulate/decode → **audio** (most plausible) to listen to audio, **video** (harder, depends on codec) to watch the video, **activity/metadata** to track when the device is in use
	- **privacy breach** and **info leak**
- **Unencrypted baseband**: FHSS **≠** crypto: FHSS (Frequency Hopping Spread Spectrum) is intended to reduce interception risk by rapidly changing frequencies, but FHSS does not equal cryptographic security.
- **If protocol is broken:** injection of fake A/V, **jamming** (DoS).
- **Historical note:** Many consumer baby monitors have shipped with **weak or no** over-the-air encryption; same class of risk applies until proven otherwise for this model.

### Firmware (SPI flash)

- **Surface:** **~1 MB** NOR (e.g. H25S80 class) — single image / regions; likely **keys**, hop tables, pairing tables, strings.
- **Process:** open device → identify flash → **dump** (clip / programmer) → `strings` / `binwalk` / **Ghidra**.
- **Look for:** Hardcoded secrets, weak crypto, **undocumented update / recovery** modes (common on embedded devices).

### UART (factory / engineering menu)

- **Surface:** Boot logs + menu items such as **ATE**, **Debug info**, **LCD setting** — not a Linux shell.
- **Risk:** Hidden commands, test modes, **memory** or factory paths; **fuzzing** (unexpected input, long strings) for crashes / info leak.
- **Bridge to RF:** Dump + static analysis explains **whether** and **how** the RF link is protected — physical access is often the prerequisite for credible RF attacks.

### Test pads (hardware debug)

- **Surface:** Unpopulated pads may be **SWD** or **JTAG**.
- **If live and not disabled:** full debug, memory, firmware read — stronger than UART for some tasks.

## 6. Threat model summary (STRIDE-style mapping)

| Category                   | Examples on this device                                                                 |
| -------------------------- | --------------------------------------------------------------------------------------- |
| **Spoofing**               | Fake camera frame if pairing weak; forged packets if no auth                            |
| **Tampering**              | Malicious firmware flash; RF injection if protocol allows that                          |
| **Repudiation**            | Low priority for consumer monitor                                                       |
| **Information disclosure** | **Passive RF** interception; UART debug output; strings in firmware                     |
| **Denial of service**      | **RF jamming**; crash via UART fuzzing (bad input)                                      |
| **Elevation of privilege** | Not “root vs user” — instead **debug mode** / **test commands** / **extracted secrets** |

## 7. Side-by-side with TP-Link

| Question | TP-Link (Linux router) | VTech (MCU + RF) |
|----------|------------------------|------------------|
| Default “remote” channel? | **IP** (LAN/WAN) | **RF** (proximity) |
| Primary static analysis target? | **Rootfs + `.so` libraries** | **Single firmware image / regions** |
| Primary live access? | **Shell + network tools** | **Test UART + RF capture** |
| Typical privacy impact? | Network pivot, cred theft | **A/V eavesdropping**, tracking |
