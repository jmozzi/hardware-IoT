# Multimeter intro (DMM)
- DMM measures:
	- **Voltage (V)** – electrical potential difference; measured in parallel
	- **Resistance (Ω)** – how much a component resists current
	- **Current (A)** – flow of electric charge; measured in series
	- **Battery testing** 
- turn dial to desired section/measure
## How to connect the cables:
- `black` plugs into `com` which stands for `common reference/ground`
- the `red` one can either go into
	- **V/Ω/mA** port:
		- I used this one so far
		- protected by  a fuse in `mA` range
	- **`10A`** port:
		- used for **high current measurements (up to ~10 A)**
		- has a **separate, higher-rated fuse** as large current would blow the smaller `mA` fuse
- `fuses`
	- are accessible at the back where the batteries are, so easy to replace if blown
	- protect the multimeter’s internal circuitry from overload

# Continuity and voltage checks
 Remember:
- Always check continuity **with power off**.
- Always check voltages **with power on**.
Summary of why we need those checks:
- Confirms `GND`.
- Confirms voltages, traces and confirms pins.
## Power ON - verify operating voltage
- Test voltage on input jack with multimeter:
	- set DMM to `20 V` DC, plug in test device, put probes on pins on jack
	- should be `9 V`
- How does this work?
	- in voltage mode the DMM is a *listener* not a *driver*
	- has very high input resistance, does not inject power, just samples the difference in potential (that's why my probe can sit on `VCC` and the circuit won't notice) 
> Input resistance is very high and I basically measure in parallel and the DMM draws negligible current (don't want any current to flow and alter the circuit)
### Check voltage drop across a component
- plug in test device
- set DMM to `20 V`
- touch two leads of e.g. an LED light with my probes
- result may be around `1.95 V` (as this is the typical LED forward voltage)
Why would I do that?
- verify component is working as expected
- confirm power distribution on the board (which subsystems are powered when, identify active vs inactive sections, map power rails)
	- LED drop roughly 2 V, with a supply of 5 V, then the remaining 3 V must be dropped elsewhere -> resistor?
## Power OFF — continuity checks 
- **this checks the resistance path**
- do I have continuity between both probes of DMM
	- so, if I touch them together I get the beep = continuity
	- meaning there's a path of electricity from one to the other probe, **aka electrical current is flowing** (more precise: detects a low-resistance path)
Why are continuity checks important?
- to find out where currents are flowing
- particularly if I don't have a schematic
- or to trace vias (signal disappears down a via, and I can trace where it comes through on the other via)
- to beep out ground (GND) or find pins that are hard short to ground

### Find / confirm GND
- set `DMM` to continuity
- test device *OFF*
- I touch one probe to suspected `pin`, the other to a known `GND` 
	- *beep* -> current flows, that pin is either `GND` or pin is hard short to ground
		-  for suspected UART pins: if there is a beep with `RX`/`TX` pins _do not connect adapter_ (so USB-TTL adapter won’t be damaged or the line won’t be permanently stuck low and unreadable), see [[002a-how-to-USB-to-serial-adapter (UART)]]
	- *no beep* -> that pin is candidate for `Tx`, `Rx`, or `VCC` (in case of UART) or other pins
#### What really is GND?
- defines `0`V so other voltages have meaning; it is a reference point for all voltages in the circuit
- big sheet of copper that all components tie into, acting as common return path for current
- So when I clip my black probe or UART GND wire to the target’s GND pin, this says:
> “Both of us agree: this is zero. Measure everything relative to this.”
- Inside the device, the **UART GND pin** is literally just a trace that goes straight into the **main ground plane** of the PCB.
- Every connector (UART, JTAG, Ethernet, USB) needs a ground pin so external devices can align with the board’s reference.
- Current **only flows** when there’s a **closed loop** — a complete path for current to travel from a higher potential (voltage) to a lower potential (usually GND).
- So in a board:
	- You have **VCC (+)** providing power
	- You have **GND (-)** acting as return
	- When a component (like a resistor or LED) connects between VCC and GND, **current flows through it**
> Without GND, **there’s no complete circuit**, so **no current can flow**.
### Confirm/map physical pins on board to MCU pins
- Set `DMM` to continuity.
- Assume I know from the datasheet which MCU (microcontroller unit) pins are UART `Tx`, `Rx`.
- I want to find out which pin on a header/test pad corresponds to those `Tx`, `Rx` MCU pins.
- I put one probe on MCU `Tx` pin, the other probe on pin on header or connector.
- If there is a beep, then the header pin is physically (via PCB trace) connected to the MCU's `Tx` pin.
#### How does the continuity check really work?
The `DMM` itself provides a tiny internal voltage (ca `0.3-3 V`, depending on model).
- It then measures whether current flows between probes.
- If current flows easily (low resistance, typically <30–50 Ω), the meter beeps.
The `DMM` is “powering” that test path with its own little internal battery:
- If `Tx` was hardwired to `GND`, it would not be able to go high, which it needs to do to signal (`Tx` needs to swing up and down between logic levels aka 0 - 3.3 V).
- If `Rx` was hardwired to `GND`, it would also always see `0` and will never correctly read incoming data.
- If `VCC` (power) was hardwired to `GND`, you would have a *short circuit* when powering up and this could damage the board; instead it should *supply* a fixed voltage rail (3.3 V or 5 V, etc).
- The `GND` pin is the only one we want tied directly to Ground, aka have a direct connection to the board's ground plane.

## Power ON — DC voltage checks
- set `DMM` to DC volts
- *turn device on*
- *black* probe to `GND`, *red* to each `candidate pin`
Typical idle voltages:
- `Tx` (target → host) idle ≈ **3.3 V** or **1.8 V** (logic HIGH); fluctuates during boot (means transmission)
- `Rx` (target ← host) idle also normally `HIGH`, but may be pulled low during reset/boot or be input-only and read `0 V` when idle (sitting low), expected if nothing is transmitted into it. 
- `VCC`: near 3.3 V / 5 V and stable → VCC
- `0 V` on a pin that had no continuity to ground usually means a pull-down, driver pulling low, or unpowered/disabled UART block.
> DC voltage checks safe to test on:
- any signal pin (Tx, Rx, GPIO (general purpose in/output) etc)
- any power rail (VCC, 3.3 V, 1.8 V, etc), *but* don't bridge VCC and GND (fat probe tip) -> short circuit (kills board)
	- careful with tiny pins (QFN, BGA breakouts): it's easy to slip across multiple legs; safer to use test pads or vias if available
	- obviously stay away from devices with mains input
> Generally, (on IoTs) it's safe because the DMM is high *impedance* aka it draws almost no current, so it won't load or disturb the circuit and it will just read the voltage, not do damage.

