# Extracting filesystem from firmware (TP-Link WR841N)
Find out which sections of the firmware are possibly encrypted. Then extract.
# Is it encrypted/compressed?
## Check extracted firmware with `strings`
- run `strings`; if gibberish, then it is compressed/encrypted
- I can see the bootloader, but the kernel and file system seem to be encrypted/compressed or just compressed

![Screenshot](images/Pasted%20image%2020250916112028.png)
## Check extracted firmware with `binwalk`
### Sections
- run `binwalk` with no options: `binwalk <binary>`
	-> identifies different sections of the firmware

![Screenshot](images/Pasted%20image%2020250916112057.png)

There is:
- the bootloader with starting location of `0xD510`
- the kernel (`LZMA compressed data`),  and `LZMA` is the compression algorithm, starting location `0x10400`
- the filesystem, `squashfs`
### Entropy
`binwalk -E <binary>` 
gives clues to encrypted/compressed areas:  

![Screenshot](images/Pasted%20image%2020250916112119.png)

- the more random it is, the closer the entropy is going to be to `1`
- -> file is either encrypted or compressed, because those encryption/compression algorithms will make the bits appear very random
In the graph I can see the different sections of the firmware:
- the bootloader is not encrypted
- then there's the Linux Kernel (fully compressed) and then there's a little bit of a header (start of the filesystem) followed by `squashfs` filesystem, compressed with `squashfs`
- remembering back to the `mount` info I found during the live enumeration, there were two more sections `config` and `radio` [[003-UART-shell-live-enum#partitions and mem location of RFS]]
	- the `config` is going to be of interest, because it holds the `SSID` and the password
- so `binwalk` did not pick up those 2 last sections, but my enumeration caught it
### Extract `squashfs` file system
`binwalk -e <binary>`   

![Screenshot](images/Pasted%20image%2020250916112221.png)  
*note: it didn't extract U-boot*
the next two is the kernel (`10400` is uncompressed)
- `file 10400` results in `data` aka binary file
- `strings -n 12 10400 | head` to show top 10 strings, confirms it's the kernel 
 
![Screenshot](images/Pasted%20image%2020250916112318.png)
