# Console logging as a map to code (UART)

**Generic technique:** Watch UART console output while using the device (e.g. web UI). Logs often print function names and shell commands; use them to find the corresponding code in the firmware.  

## What the logs are
Actions in the web portal (or other UI) produce continuous log output on the UART console. Those logs often contain **function names** and **commands** used behind the scenes. Menu options in the portal correspond to code paths; user inputs may be **injection points** (e.g. command injection, buffer overflows).
**Workflow:** 
- Go through menus/buttons
- note which function names and commands appear 
- then locate those symbols in the extracted firmware (e.g. `strings` in `/lib`, then reverse in Ghidra) 
In a normal web penetration test, I might use Burp to break validations (e.g. `; echo "hello"`). Here the goal is to **reverse those functions** using the names seen in the logs.

## Examples (TP-Link WR841N)
Function names I see and relate to functionality in web portal:
- `util_execSystem`: seems to be making system calls (runs shell commands to the system)
- on login on web portal:
	- `aes_getKey failed #Msg: aes_getKey isn't OK !! no Aes Key and Iv now`
		- what does it mean? defaulting to no encryption? or some sort of preset key?
- Quick setup on web portal:
	- `rsl_sendAppWlanCfg`
		- this was also during 'quick setup'
		- 
	- `util_execSystem`
		- when doing 'quick setup' functions in web portal
		- shows how our SSID is set: `aol_wlan_ra_setWlanBasicCfg` to call this command `iwpriv ra0 set SSID` and it also shows *individual character escaping* of the SSID
		- same for pre-shared key (aka our password): `aol_wlan_ra_setSec` and command running is `iwpriv ra0 set WPAPSK='p''a''s''s'`
- System Tool section on web portal (think command injection/ injection points)
	- 'Diagnostics' section: allows us to put in IP address/Domain to run a ping command: When I try it out and ping my VM (192.168.0.100), I see in the logs it's done like this:
		- `util_execSystem`: `oal_startPing cmd is "ipping -c 1 -s 64 -w 1 192.168.0.100 -I 192.168.0.1 &"`
		- `ipping` is one of the binaries in busybox
		- so the logs show us what command is being run by the system call
		- I check if there is some validation: input `;echo "hello"` and it pops up an error in the web portal and there seems to be some validation
**Next step:** Locate these functions in the firmware (e.g. `strings -f /lib/* | grep "util_execSystem"`) and reverse them