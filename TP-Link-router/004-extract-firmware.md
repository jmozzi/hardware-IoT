# Firmware extraction from ROM (TP-Link WR841N)

**Notes**: see [[003-how-to-extract-firmware-w-ROM-Programmer]] for more details  
Firmware can also be downloaded from the vendor; but I wanted to extract it by reading the ROM chip with a ROM programmer.
# Check datasheet of ROM chip
I checked the ROM chip's datasheet to get the pinout, voltage range and pin options (eg 8 pins, `SOP`)  
![Screenshot|304](images/Pasted%20image%2020250915103455.png)  
and explanations:  
![Screenshot](images/Pasted%20image%2020250915103517.png)

# Extract firmware with flash programmer from ROM
- I hooked up the flash programmer (`CH341B`) and clips as per notes [[003-how-to-extract-firmware-w-ROM-Programmer]]
- extracted the firmware with `flashrom` software (preinstalled on Kali, otherwise `apt`)
- *Command*: 
```zsh
flashrom -p ch341a_spi -r tp_link_wr841n_extracted.bin 
```

