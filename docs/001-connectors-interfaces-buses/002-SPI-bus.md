# What is SPI - serial peripheral interface
- `serial protocol` to read firmware off ROM
- serial = transmit data 1 bit after another on the same line
- peripheral = because this protocol usually does comms between microprocessor and another peripheral like ROM
- old protocol, still widely used
- check the datasheet for true pinout of ROM
> four wire serial bus (one controller - multiple peripherals possible via `chip select` (see below))
## SPI vs UART
### `UART`:
- I can send/receive data whenever I want
- I received log messages unprompted from processor when I connected via UART shell
- I could use the shell, but there wasn't any agreed upon timing
### `SPI`:
- master-slave (ugh, ugly to still use those terms), better: `Controller/Host` - `Peripheral/Device`
- **SPI Controller** (microprocessor) initiates communication and generates the clock signal
	- it will send the address(es) or address range of the data that it wants to read
- **SPI Peripheral** (ROM) responds to the controller and transmits/receives data accordingly
- SPI uses two data lines:
	- `data out`, `DO` means transfer 
	- and `data in` , `DI` means receive
- to make sure both devices stay in sync, we need two more signals: 
	- `CLK` - `clock` (goes from controller to peripheral), both devices have a `CLK` pin
		- controller sets and controls the clock
	- `CS` - `chip select` (from controller to peripheral), both devices have a `CS` pin
		- controller controls the chip select; it tells peripheral that controller wants to talk to it, and that peripheral should be listening and responding
- Why CS? 
	- we can connect to multiple peripherals and save on wires
	- one `DO` line,one `DI` line and one `clock` line for all connected peripherals
	- dedicated `CS` lines for each peripheral
	>  `CS` pin tells individual devices who has to listen to what

	- so, I might need a few different `CS` pins on the microprocessor, but can use the same `DO` pin for various peripherals  
	![Screenshot](../images/20250922112144.png)
- picture from THM AOC24