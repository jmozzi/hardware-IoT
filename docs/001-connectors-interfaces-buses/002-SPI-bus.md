# What is SPI - serial peripheral interface
- `serial protocol` to read firmware off ROM
- serial = transmit data 1 bit after another on the same line
- peripheral = because this protocol usually does comms between microprocessor and another peripheral like ROM
- old protocol, still widely used
- check the datasheet for true pinout of ROM
> four wire serial bus (controller - multiple peripherals with chip selects)
### SPI vs UART
`UART`:
- we can send/receive data whenever we want
- we got log messages unprompted from processor when we connected via UART shell
- we could use the shell, but there wasn't any agreed upon timing
`SPI`:
- master-slave (ugh, ugly to still use those terms), better: `Controller/Host` - `Peripheral/Device`
- **SPI Controller** (microprocessor) initiates communication and generates the clock signal
	- it will send the address(es) or address range of the data that it wants to read
- **SPI Peripheral** (ROM) responds to the controller and transmits/receives data accordingly.
- SPI uses two data lines:
	- `data out`, `DO` means transfer 
	- and `data in` , `DI` means receive
- to make sure both devices stay in sync, we need two more signals: *clock for synchronisation*
	- `CLK` - clock (goes from controller to peripheral, both devices have a `CLK` pin
		- controller sets and controls the clock
	- `CS` - chip select (from controller to peripheral), both devices have a `CS` pin
		- controller controls the chip select; it tells peripheral that controller wants to talk to it, and that peripheral should be listening and responding
- Why CS? - to multiple peripherals
	- so the wire from `DO` could eg split off and go to two different peripherals, but we only want one to listen in, not both
	>  `CS` pin tells individual devices who has to listen to what

	- so, might need a few different `CS` pins on the microprocessor, but can use the same `DO` pin for various peripherals  
	![Screenshot](../images/Pasted%20image%2020250922112144.png)
- picture from THM AOC24