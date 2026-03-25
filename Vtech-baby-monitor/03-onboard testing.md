I performed continuity checks, and voltage checks to see which two pins or pads on the board are electrically connected.

Continuity helps me find that path which indicates that pins sit on the same signal line or which microcontroller pin receives a signal from another pin.

Voltage checks are important, so I don't accidentally run 5V instead of 3.3V.

## GND (power off, continuity)

| Check | Result |
|-------|--------|
| UART GND | Confirmed |
| Flash GND | Confirmed |
| Board GND pads | Confirmed (various) |
| Test points | TP109, TP28, TP410, TP27 |

## UART — voltage (reference GND)

| Point | Voltage |
|-------|---------|
| TX | 1.74 V |
| RX | 1.74 V |
| +6 V rail | 6 V |
| USBDM | 0.22 V |
| USBDP | 0.24 V |

## Other pads — voltage

| Voltage | Pads / test points |
|---------|-------------------|
| 3.15 V | TP12, TP15, TP13, TP17, TP26, TP18, TP35, TP34, TP16, TP22, TP407 |
| 0.22 V | TP19, TP41, TP7 |