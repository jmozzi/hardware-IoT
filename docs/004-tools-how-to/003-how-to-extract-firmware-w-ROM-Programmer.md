# Extracting firmware with a ROM programmer (e.g. CH341A)

**When:** You have physical access to the flash chip (usually `SPI NOR`) and want a full firmware dump. 
**Example**: TP-Link-router project [[004-extract-firmware]]


Note: Most consumer router flash is `SPI NOR`.

# Check ROM pinout
## Check datasheet of ROM
things to note:
- voltage range
- package options: eg datasheet says I have 8 pins on ROM, so it'll be one of those 8 pin options, eg the `SOP`
- datasheet might give info on how to *read* the data
- datasheet will give you pin outs and explain them, eg `VSS` is ground
# Flash (ROM) programmer
- these tools are usually used to write firmware onto the flash ROM
- but can also do `reads` off the ROM
- flash programmers are versatile and can connect to different packages of chips
## How to wire it up
NOTE: Check voltage, why?
- orient red strip to top left, matching ROM alignment (in this test case)
- SOP8 or SOIC8 are generally the same layout than flash ROM, so the clip aligns

![Screenshot](../images/Pasted%20image%2020250913101654.png)
- plug in flash programmer into USB, ensure USB passthrough to VM [[001d-USB-passthrough]]
- do NOT power on router (it'll get power if needed via `VCC`)
**NOTE:** I find those clips pretty tricky to get onto the ROM properly. I tried with test clips, but mine were too big (not the grabber part, but the casing, so couldn't grab adjacent legs of ROM, need to buy different ones).  
Eventually I found these ones: 

==--screenshot-- and include whether they worked better?==
## Extract with `FlashROM` software
The open-source software to interface with this flash programmer is: `FlashROM`
- pre-installed in Kali, but can be downloaded with `sudo apt install flashrom `
- I need `-p` for programmer name
	- the help lists available programmer names and mine is `ch341a_spi` 
- and `-d <chipname>`
	- flashrom can usually identify these without us needing to specify
- `-r` to read flash and save to file (and I provide the desired output filename)
![Screenshot](../images/Pasted%20image%2020250913102340.png)

*Command*: 
```zsh
flashrom -p ch341a_spi -r tp_link_wr841n_extracted.bin 
```
I can give it any name after read `-r`; this is going to be the output file name
**troubleshooting**: if you get an error, you might not have the right permissions for the USB device aka `/dev` folder
-> use `sudo`

reading flash takes a few minutes
