# UART - universal asynchronous receiver transmitter
## What is UART?
>UART =  asynchronous serial interface - point to point, not a shared bus, no clock signal
- UART is not a protocol, but a `hardware interface` that defines the method of serial communication (how bits are transmitted on wire):
	- defines bit-level transmission format: `start bit`, `data bits`, optional `parity`, `stop bit`
	- defines standardised way of sending/receiving serial data asynchronously (no clock)
## How does it work?
- `asynchronous` means **no shared clock signal for synchronising**
- no clock - how does it synch?
	- needs to agree on parameters like `baud rate` and `speed` we transmit at
	- there are also parameters like `parity`, `bit order` to check for transmission errors
## What is it used for?
- Development: used for debugging and programming during dev (connection between device's microcontroller and dev's debugger), hence UART is often called a `debug interface`
- Firmware: often used for firmware updates or 
- Comms: to interact with device through a serial console 
- IoT devices: used for low-level communication between microcontrollers, sensors, or peripherals within IoT devices. For example, a sensor may communicate with a microcontroller over UART to transmit data.
- In wireless IoT devices: UART might be used to interface with modules like Wi-Fi, Bluetooth, or LoRa transceivers.
## How does it physically look like?
- UART `headers` are usually 4- or 5-`pins` for serial communication that extend from the PCB (Printed Circuit Board). Sometimes it's just a `pad` or `through-hole`.  
UART pins:
- `Tx` = Transmit out (those voltage pulses translate into 1s and 0s)
- `Rx` = Receive (measures and looks for changes in voltage levels)
- `Gnd` = Ground (needed for serial comms to work, so that both devices know what "zero" looks like and can accurately measure those voltage changes, generally the high Volt is going to be `3.3V` or `5V`)
- `Vcc` = for supplying power, generally not used for hardware hacking, but if we needed to supply power we could hook up Vcc to the other Vcc pin (suppose that other device doesn't have its own power supply, eg a sensor)
> note: some devices are designed so that they can only receive data, so the transmit pin will not do anything and vice versa

- see [[002b-how-to-UART-live-enum-MPU]] to see ways to use UART
- see [[001c-how-to-logic-analyser]]
- see [[002a-how-to-USB-to-serial-adapter (UART)]]


## Headers
A **header** typically refers to a set of **pins** that extend from the PCB (Printed Circuit Board), or in some cases, it could just be a **pad** or **hole*. I can then connect to those headers with connectors.

- **Pins**: These are the metal pieces that extend from the board. They are what you would plug a `female` jumper wire, connector, or cable into.
- **Pads**: These are the flat copper areas on the board where pins or connectors are **soldered**. You may see pads instead of full pins on more minimalist designs.
- **Holes**: Some designs might use **holes** through which you can insert components or wires, but this is more common for `through-hole` parts.

## Debug interface
- refers to the overall interface, eg a header or connector, used for debugging or programming tasks on embedded systems
- examples
	- JTAG headers: common for low-level debugging
	- UART headers: used for serial communication, often to debug or interact with devices
	- SWD
