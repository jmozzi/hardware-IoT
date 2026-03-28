# Transferring files between VM and device (TFTP)
**When**:
I want to transfer either tools to my target (if I find a writable directory) or pull files off the target for further investigation.
This assumes the target device has `tftp`. In embedded systems this is _usually_ provided via `busybox`, which often includes a `tftp` applet. But that’s not guaranteed.  
Example scenario: I am performing live enumeration via the UART interface and I have found the `busybox` binary but it is very restricted. Luckily it has `tftp` and I can use this to upload a full-featured `busybox` binary onto the target.

See [[002d-busybox]]
## Summary
- Ensure the VM and target device have **network reachability (L3 connectivity)**. The simplest setup is placing them on the same subnet (e.g. `192.168.0.x`), which can be achieved via bridged networking: [[002j-bridged-mode]].
- Check available binaries in `/bin` (e.g. `busybox`). If tools are missing, transfer them via `TFTP` from the VM to the device.
- Exfiltrate interesting files (e.g. `/sbin/init`) to the VM via `TFTP` for analysis and reversing.
- For network-based interaction (e.g. `nmap`, reverse shells, TFTP), the target device must have an active network interface and IP connectivity to the VM.
	- Bridged mode is one way to achieve this when the target is on an existing LAN (e.g. router environments).
	- UART access alone does not provide network connectivity; it is used for initial access and enumeration. Network services must be enabled separately on the device before tools like TFTP can be used.

## Details

### Device → VM
On VM:
- Kali has a built-in `TFTP` server `atftpd`.
- Check config for source/destination folder: `nano /etc/default/atftpd`.
- Default folder: `/srv/tftp`.
- Start the server: `sudo atftpd --daemon` (runs in background).

On device (UART shell):
- Find file of interest, e.g. `/sbin/init`.
- Upload to VM: `tftp -l /sbin/init -p 192.168.0.100` (from device: `-l` = local file, `-p` = put; `-g` = get, `-r` = remote file).

Back on VM:
- File appears in `/srv/tftp` (e.g. `init`).

### VM → device
- Example: full `busybox` binary. Download the correct architecture (e.g. MIPS little-endian) into `/srv/tftp` on the VM.
- Put VM in bridged mode and connect USB-to-serial for UART shell (see [[002a-how-to-USB-to-serial-adapter (UART)]]).
- One terminal: UART shell (`sudo screen /dev/ttyUSB0` or your serial device).
- Other terminal: TFTP server (`sudo atftpd --daemon`).
- On device: use a writable folder (e.g. `/var/tmp`), create `_tools`, then e.g. `tftp -r busybox-mipsel -g 192.168.0.100` to pull the binary; make it executable with: `chmod +x busybox-mipsel`.

### Troubleshooting
If you see `server error: (2) Access violation`:
- check folder permissions in your server with `ls -l` for `/srv` folder
- owner should be `Nobody`, if you need to change it do `sudo chmod 777 -R tftp` and ownership `sudo chown nobody -R tftp`
- the other tip could be: run the command from the folder you are in, so maybe `tftp -l init -p 192.168.0.100` if you are in folder `sbin`
- now it works

# Network connectivity and tftp
Note: `tftp` requires an IP stack, network interface (`eth0`, `wlan0`, etc), routing between VM and target. UART connection via serial adapter does nto give me network conenctivity (it gives me a shell, boot logs, command execution, but no IP connectivity itself). UART connection is just a serial byte stream (`/dev/ttyUSB0`), not a network interface.
So the scenario described in this note works for all devices that have a network interface such as:
- router
- IoT device, such as baby monitor that has ethernet or Wi-Fi
- device is connected to a network
- VM can reach taht network
- then these things could work:
	- tftp
	- netcat
	- reverse shells
UART: is the initial access vector, not the transport layer
Typical flow:
- connect via UART
- get shell
- enumerate (ifconfig, ip addr, route)
- discover IP address, active interface
- then use network based transfer like tftp, netcat, http

Scenarios;
A - Device connected to my LAN
- Device: `192.168.0.50`
- VM (bridged): `192.168.0.100`
B - Device creates its own Wi-Fi
E.g. baby monitor / IoT AP mode:
- Device SSID: `Device-XYZ`
- VM connects to that Wi-Fi
C - Device NOT connected to any network
- Only UART access
- No Ethernet/Wi-Fi active
- --> tftp will not work
	- in that case I must use: UART file transfer (slow, painful); or enable networking manually, if the device has network capability in the first place (network interface and driver support); 

## Bring networking up manually:
Only works if the device has network interface and driver support.
If the device has a Wi-Fi chip or ethernet PHY, then possibly it works
If the device has no network hardware at all, then impossible
```
ifconfig wlan0 up
ifconfig eth0 192.168.1.50
```

or connect to Wi-Fi
```
wpa_supplicant ...
```
Once network is up → now TFTP becomes viable.
### What counts as network capability in IoT?
A device needs all three layers:

(1) Physical hardware
- Wi-Fi chip (very common in IoT)
- Ethernet PHY (physical layer chip) + magnetics (common in routers)

(2) Driver support in firmware
- Kernel module or built-in driver

(3) Userspace tools
- `ifconfig`, `ip`, `wpa_supplicant`, etc.

So, via UART, if I get a shell, I should try: 
```
ifconfig -a
ip link show
dmesg | grep -i wlan
```

On a computer, we'd have a NIC, on embedded devices, it's usually integrated into the SoC:
```
[ SoC ]
 ├── CPU cores
 ├── RAM controller
 ├── Ethernet MAC
 ├── Wi-Fi interface (sometimes)
 └── peripherals (UART, SPI, I2C)
        ↓
[ Ethernet PHY chip ] → RJ45 port
```

 MAC vs PHY

- **MAC (Media Access Controller)**
    - inside the SoC
    - handles packets
- **PHY (Physical layer chip)**
    - external chip
    - converts signals to/from the cable

So yes:

> The “network card” in routers is usually **split between the SoC (MAC) and an external PHY chip**, not a PCIe card like in a PC.


But sometimes:
- pads for Ethernet exist but not populated
- Wi-Fi chip present but disabled in firmware