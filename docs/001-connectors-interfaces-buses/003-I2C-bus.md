https://www.youtube.com/watch?v=HE12-x7E7lc
- created to deal with drawbacks of [[001-UART-interface]] and [[003-how-to-extract-firmware-w-ROM-Programmer]]
- UART: clock built into transmit/receive lines, so devices have to agree ahead of time on config of comms
- SPI: many more wires, particularly a single CS per additional peripheral

# I2C - inter-integrated circuit
> two wire serial bus (multi device)
- 2 wires: SDA (Serial Data) line and SCL (Serial Clock ) line
- no CS, instead SDA (address signal) wire: tells controller and peripherals which device i strying to communicate
	- means up to 1008 devices can be connected to teh same two  lines and be able to communciate
	- why? due to 10-bit addressing (1024 possible addresses; but not every address is usable; 16 are reserved = 1008)
- start/stop signal to stop controllers/peripherals talkingover each other
![Screenshot](../images/Pasted%20image%2020250922115621.png)
