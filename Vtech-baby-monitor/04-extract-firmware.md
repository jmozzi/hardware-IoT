I had trouble connecting the ROM reader:


Tools commonly used:
- SOIC clip
- flashrom
- CH341A programmer

Typical interface:
```
CS  
CLK  
MOSI  
MISO  
VCC  
GND
```

# Problem solving via trial and error:
**Problem:** When I hooked up the ROM reader to the flash chip and inserted it into my computer, I couldn't get the USB passthrough to work:

![Screenshot](images/Pasted%20image%2020260317145057.png)

**So, I tried various scenarios:**
connect ROM programmer by itself 
- usb passthrough works
connect ROM programmer and connect `GND` to flash chip
- usb passhtrough works
connect ROM programmer and connect GND and 3.3-VCC
- it fails again

> mhh, looks like the entire board tries to be powered when I connect to 3.3 V pin, so I'm unintentionally powering the entire board but with not enough capacity as the ROM programmer output is too weak -> voltage collapses -> Rom chip resets -> USB disconnects

**Next solution to try:**
- I will try and lift the `VCC` leg of the Flash chip off the board
- and connect the cable to it while it's floating in the air
- how to do? 
	- heat with solder iron, lift with tweezers while hot (use flux)

## Next steps:
- gotta buy a very tiny, fine soldering tip ;) and better tweezers...
- try and lift the `VCC` leg of the Flash chip off the board