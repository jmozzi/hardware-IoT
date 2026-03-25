**More info on logic analysers:** see [[001c-how-to-logic-analyser]]
# UART capture with logic analyser
To enumerate and explore boot/OS logs I could use the USB-to-serial adapter— here I am just trying out the logic analyser to get used to it.
## Connect and capture transmission with logic analyser
- black lead into `GND`, another lead into `CH0` on analyser  
![Screenshot](images/Pasted%20image%2020250902105304.png)

- attached `CH0` to `Tx` and `GND` to`GND` pins of UART interface to capture transmission during boot up:
- plugged in USB to logic analyser into computer
	- ensured USB pass-through from host to Kali VM (see [[001d-USB-passthrough]])
- in `PulseView`: `Demo device` → `Connect to Device` → `fx2lafw` (generic driver), see [[001c-how-to-logic-analyser]]
	- choose interfaces
		- select `USB`
		- then click `scan for devices using driver above`
		- and it brings up the analyser  

![Screenshot|337](images/Pasted%20image%2020250902105212.png)  

set up `PulseView`:
- set sample size to: `100M` samples
- frequency: `1 Mhz`

Capture:
- hit run on the `Pulseview` capture -> plug in router, let it run for a few seconds -> stop the capture -> save capture
## Measure baud rate
- UART config: need correct baud rate otherwise output **garbled**
- I measured the baud rate:
	- used marker tool and measured smallest symbol/smallest transmission bit (microseconds)
		- baud rate is 1 over that number, it tells me what that is in kilohertz, eg 111 kHz equals 111,000 baud rate
	- or google standard baud rates and try it out  

![Screenshot|357](images/Pasted%20image%2020250902105848.png)

- start bit (always 1 low pulse/symbol) and stop bits (always a high pusle/symbol)
- parity bit (rarely used); to perform bitwise maths on data being sent; either odd or even (catches single-bit errors only)
