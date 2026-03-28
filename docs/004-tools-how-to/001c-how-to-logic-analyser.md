# Logic analyser (UART/SPI capture and decode)

**When:** You want to confirm UART pinout/parameters or capture boot traffic before attaching a USB-serial adapter; or probe SPI flash when datasheets are missing. 

# What is a logic analyser?

**Logic analyser (Saleae / LA probes)**: 
- captures & decodes digital buses (SPI/I²C/UART/JTAG/SWD) for protocol analysis and timing
- connects to communication pins on a circuit or PCB and captures *raw digital signals* and decodes them (if we identify correct protocol in use, and parameters)

![Screenshot](../images/Pasted%20image%2020250920195609.png)
# Why use logic analyser on UART?
*Goal*:  
- use logic analyser to **confirm transmission of boot up and other logs** during boot up
- **signal monitoring & debugging & timing analysis**:
	- see timing of digital signals (high/low) across channels in real time, measure timing between signals
	- identify errors or issues in signal timing, glitches, or incorrect logic behavior in circuits like microcontrollers, buses, and communication protocols
	- Identifies issues like `skew`, `jitter`, or `noise` in high-speed circuits that can cause unreliable behavior.
- **protocol decoding & pinout discovery**:
	- analyze communication protocols (UART, I2C, SPI, CAN, etc); can measure correct baud rate, interpret data frames etc
	- RE: understand unknown protocols or communication between chips, trace and deduce pinout of unknown components
- check out ROM and **figure out pinout**
> in real world situations, the visual inspection and/or measuring with a `DMM` might provide enough information to skip ahead to connecting a USB to UART adapter to the device.
# Logic analyser & UART
## Connect logic analyser to UART interface
**On logic analyser:**
- black lead into `GND`, another lead into `CH0` 
**On test device (eg router)**
- (*not plugged in*), connect `CH0` to `Tx` and the other to `GND`
## Connect logic analyser to computer
- logic analyser uses `sigrok.org `(`PulseView`), can download via `apt`
- plug in USB cable to logic analyser and computer
	- make sure you're passing through USB from host to Kali VM see [[001d-USB-passthrough]]
- `PulseView` comes pre-loaded with `FX2LAFW` firmware (runs on `Cypress FX2LP USB` chips which are commonly used in many USB logic analysers); *allows you to use the analyser without needing to manually load firmware or deal with complex setup*
- When you connect the logic analyser, **`PulseView`** expects the **`FX2LP USB device`** (the analyser) to run this firmware so it can communicate with it. This firmware handles the communication between the analyser hardware and your software, essentially acting as a "driver" for the device.
- go to `Demo device`, drop down menu, then `Connect to Device` > then choose the driver from drop down menu: `fx2lafw` (generic driver)
- choose interfaces
	- select `USB`
	- then click `scan for devices using driver above`
	- and it will bring up the analyser
## `PulseView` set up
- set sample size (capture length) to: `100M` samples or whatever sample size suits your project
- sample rate/frequency: `1 Mhz` (again adjust if needed)
	- this is how many times per second the logic analyser measures the signal

How do I know which sample rate/frequency to set?
- apparently there is a rule of thumb: **Sample rate ≥ 2 × highest signal frequency**
	- this is called **Nyquist theorem** which says: to reconstruct a signal, you need at least **twice the frequency** of the fastest event.
	- For digital signals (logic HIGH/LOW), the “frequency” is really the **fastest edge I want to capture**.
	- For UART, I²C, SPI: **sample 5–10× faster than bit rate** (bit rate is baud rate)
	- bit rate = bits per second, `bps`
	- baud rate = symbols per second, `Bd`
- **Set sample size** = sample rate × duration

Example UART at 115200 baud
- Bit duration = 1 / 115200 ≈ 8.68 µs    
- To reliably capture edges, you want ≥5–10 samples per bit
- Required sample rate ≈ 5 / 8.68 µs = ~575 kHz → safer to round up: 1–2 MHz

| Bus / Protocol            | Typical Bit Rate / Frequency | Samples per Bit (recommended) | Suggested Sample Rate |
| ------------------------- | ---------------------------- | ----------------------------- | --------------------- |
| **UART**                  | 9600–115200 baud             | 5–10                          | 0.05–2 MHz            |
| **I²C**                   | 100 kHz / 400 kHz            | 5–10                          | 0.5–4 MHz             |
| **SPI**                   | 1 MHz–10 MHz                 | 5–10                          | 5–100 MHz             |
| **General GPIO / pulses** | 1 Hz–1 MHz                   | 5–10                          | 10 × highest freq     |
## Capture
have test device ready to be plugged in just after I hit `run` on the `pulseview` capture
- just let it run for a few seconds, stop capture
- save capture
*Next step:* decoding
## Decoding
### Set up
- open the capture in `Pulseview`
- press `decoder` icon/button
	- choose `UART` to decode for UART comms

for ease of working
- pull UART to top
- keep `D0`
- can delete all other channels

It will say `no channels assigned to this decoder`
- click on it
- choose the receive line `Rx` (remember we are connected to transmitter, but we are receiver)
- select `D0` for `Rx`
### Set correct decoding parameters
Set parameters: most IoTs are using the defaults, so try leave them as they are
- Baud rate
- Data bits
- Parity
- Stop bits
- bit order
- data format
	- this is the only one we want to change from `hex` to `ASCII` as that's what it's probably going to be
#### Baud rate (bit rate)
- *speed of transmission*, also called bit rate
- amount of `symbols per second` that we are sending
- both *transmitter & receiver have to agree on that same baud rate*, otherwise output is garbled 
#### Calculate / measure baud rate
- use marker tool and measure smallest symbol/smallest transmission bit (microseconds)
	- baud rate is 1 over that number, it tells us what that is in kilohertz, eg 111 kHz equals 111,000 baud rate
- or google standard baud rates and try it out
#### Look up baud rate
`https://en.wikipedia.org/wiki/Serial_port#Speed`
#### Stop and start bits
- data packets at this level are called `frames`, remember networking ;)
- `frame` is from and including `start bit` to and including `stop bit`
looking at pulses:
- before transmission high pulse, so we can fail low, it's called `idle time`
- `start bits` are always *1 low pulse/symbol*
- `stop bits` *will always be a high pulse/symbol*
	- and either stay on `idle` after that or start another `start bit`
	- *some devices have more than one stop bit*, reason: creates more time for processing
- and the data, the 8 bits you see, represents letter `f` in ASCII
#### Parity bit
- `parity bit`: rarely used, not used in our case
	- to perform *bitwise math on the data that is being sent*
	- we choose our parity bit to be either even or odd
		- **Even parity**: The parity bit is set so the *total number of 1s (including the parity bit) is even*.
		- **Odd parity**: The parity bit is set so the *total number of 1s is odd*.
	- and the bitwise operation will result in either even or odd depending on what the parity bit is set to
	- If one bit flips due to noise (say it becomes `10010010`), the number of 1s is now 3 → **parity error detected**.
		- **Catches single-bit errors** effectively.
		- **Won’t detect two-bit errors** (even number of flipped bits still matches parity).
#### Bitwise operation behind parity bit
A parity check uses **bitwise XOR (exclusive OR)** operations to compute the parity.
- XOR of bits accumulates the number of 1s:
    - `1 ⊕ 0 = 1`
    - `1 ⊕ 1 = 0` (so, every pair of 1s cancels out)
- So, XOR all bits together:
    - Result `1` → odd number of 1s
    - Result `0` → even number of 1s

This is how you can **compute or check parity** using simple bitwise logic.
#### Least significant bit sent first
- in our case the transmission sends the LSB first and the MSB last

![Screenshot](../images/Pasted%20image%2020250822092255.png)

Note: the first line has `LSB` first (yellow), that's how UART sends (LSB first) `00110110`
but the 'green' line if you were to show that not in ASCII but in binary instead, that is displayed as MSB first `01101100`


# Logic analyser to ROM with ROM clips
## use logic analyser if no datasheets available
- find `GND` and `VCC` pin with DMM
- if I connect flash ROM clip to ROM, red wire gives correct orientation
- router pcb NOT powered on yet, plug in USB, do pass through
- use PulseView again, select correct firmware, - change frequency to `16MHZ`, set samples to `500M`
- turn on capture (`run`) and turn on router, let capture run for ca 15 seconds

Identify signals:
`CS`: goes from high to low when turned on (*pulled low to do any read/write*)
`clk`: regular oscillating signal
`mosi`: cause controller first sends out signal, peripheral responds (`miso` the response)
- MOSI starts with `03` which the documentation said, was the `read`
- and then later `07A0` address and after that data from peripheral and it's writing out
mhhh, but how do I get from that to knowing which pin does what?? particularly if I use the ROM clip
#reserach


![Screenshot](../images/Pasted%20image%2020250913095433.png)

