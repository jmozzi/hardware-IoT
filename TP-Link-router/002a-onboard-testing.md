**Notes:** for more info on how to do onboard testing, see [[001b-how-to-multimeter]]
# On board testing
There is a UART connection (4 pins `VCC`, `GND`, `Rx`, `Tx`) on the board, marked `D - UART` on the below screenshot:  

![Screenshot](images/Pasted%20image%2020250902095520.png)

- checked operating voltage: `9V` confirmed
- continuity checks: 
	- confirmed `GND` on UART interface
	- confirmed other pins not hard shorted aka candidates for serial lines
- DC voltage checks:
	- `TX`: confirmed `3.26V` and measured fluctuating voltage during boot up ( good indicator for transmission)
	- `RX`: confirmed `0V`, consistent with idle receive
	- `VCC`: confirmed operating voltage of UART at `3.3V`
