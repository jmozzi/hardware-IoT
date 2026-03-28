# U-Boot console (interrupting the bootloader)

**Generic note** on the U-Boot CLI and interrupting boot. 
## Interrupting the bootloader
`https://github.com/u-boot/u-boot`

`https://source.denx.de/u-boot/u-boot`

`https://docs.u-boot.org/en/stable/build/index.html`

`U-boot` is a universal boot loader that includes CLI for interacting with the system during boot process.
It is also called `U-Boot console`.
Tasks I can do with it:
- booting OSs
	- loading kernels and `initramfs` images from various storage devices (SD cards, eMMC, NAND flash, network) and initiate boot process
- managing environment variables
	- setting, getting, and saving environment variables that control U-Boot's behavior and influence the boot process
- memory options:
	- dumping memory contents, writing data to memory, and testing memory
- device interaction
	- interacting with various hardware components and peripherals, such as MMC/SD cards, USB devices, and network interfaces
- debugging and development
	- providing tools and commands for debugging issues and developing new features
## Why use this?
- eg I couldn't get the firmware, but I have this UART shell, 
	- then you sometimes can dump the memory, read and/or write to it
## Side-Note: interrupt bootloader - `tlp`
As described above, sometimes you can interrupt the bootloader and get into a u-boot cli/shell that allows you options, eg either 
- load a different flash or 
- maybe even dump the flash 

How to do this:
- commands generally vary according to manufacturer (a bit similar to interrupting the BIOS)
- on TP-Link devices the command is:
	- `tpl` and you have to be super quick, right when you boot
	- unplug/replug is too slow to get your hands back onto the keyboard, so use reboot command: `reboot` and then type as fast as you can continuously `tpltpltpltpltpl` and hopefully it works
- the shell you will be dropped in is very stripped down, doesn't even have a help menu etc
- you can google 'u boot command line interface', you'll find their github and you find their commands in their `readme` section

For this router, the u-boot is locked down and the only command I can use (need to double check) is this `tftpboot`
- this is for recovery, if I was to render the device unusable: eg failed firmware update, installing incompatible software, improperly modifying the system (during rooting or jailbreaking) and I can still get into bootloader: then I can set up a trivial file transfer protocol `tftp` and put an image there to boot from
So I can type in `tftpboot` and I am telling U-Boot to use **TFTP** to **download files** from a remote server (like your Kali VM) into memory. The purpose here is to load files like a **kernel image** or a **boot script** that U-Boot can use to start the system. It will then try and boot, and if it can't find the new method, it'll just boot up the regular method.

> So, U-Boot CLI is a low-level shell that allows me to interact directly with the router BEFORE the OS (linux) loads.

- **TFTP** in U-Boot is a **network-based file transfer** mechanism that’s used to load images (like the Linux kernel) into memory during the boot process.
> this is different to the TFTP found on busybox, here I am ON the OS (Linux)
### Summary difference tftp in u-boot vs Linux
- **TFTP in U-Boot**: This is when you’re in **U-Boot** and using `tftpboot` to download files into memory during the boot process (before Linux starts). This is typically used to load a kernel or other boot-related files.
- **TFTP in Linux**: In this case, once Linux has booted and you're in the **BusyBox shell** via UART, you can also use TFTP to **transfer additional files**. For example, you’re transferring more **BusyBox utilities** from your Kali VM into the router’s memory, so that you have more tools available in your Linux environment.

# storage devices types
## SD card
## UFS 
Universal Flash Storage
- newer, faster storage tech for mobile devices
- built from NAND
- with more advanced controller 
- full-duplex data paths (read and write at same time)
- faster than eMMC
- better at multitasking
- common in mid to high end smartphones

## eMMC
embedded multimedia card
- it combines
	- NAND flash memory (where data is stored)
	- an embedded basic controller (handles mgt of memory, wear leveling, error correction etc)
	- not removable
- basically a fixed internal memory chip (like a built-in SD card)
- speed: slow to moderate
- found in: budget phones/tablets, chromebooks
- usually not upgradable
- can't multitask well
## NAND flash
- is the underlying tech behind `eMMC`, `UFC`, `SSDs`, and `USB` drives
- non-volatile
- stores data in memory cells using electrons
- comes in various types: SLC, MLC, TLC, QLC (based on how many bits per cell)
- it's like raw memory
- other devices wrap `NAND` with controllers to manage it
## SSD
Solid State Drive
- high speed for PCs and laptops, gaming, servers
- uses NAND
- with powerful controller 
- and interface 
	- SATA (older, maxes out at ~550 MB/s)
	- or NVMe (newer, faster, up to 7000+ MB/s)
- much faster load times than HDDs or eMMC

|Feature|eMMC|UFS|SSD (SATA)|SSD (NVMe)|NAND Flash|SD Card|
|---|---|---|---|---|---|---|
|Base Technology|NAND|NAND|NAND|NAND|- (Raw memory)|NAND|
|Controller|Basic|Advanced|Very advanced|High-performance|None|Basic|
|Speed|Slow|Fast|Faster|Very fast|Depends on use|Slow to moderate|
|Multitasking|Poor|Good|Great|Excellent|N/A|Fair (depends on class)|
|Upgradeable|No|No|Usually Yes|Yes|N/A|Yes (removable)|
|Typical Use|Budget phones|Premium phones|Laptops/PCs|High-end laptops|Used in all above|Expandable storage for phones, cameras, etc.|