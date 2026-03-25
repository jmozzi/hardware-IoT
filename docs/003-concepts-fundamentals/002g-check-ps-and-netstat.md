# Checking processes and network connections (ps / netstat)

**When:** You have shell access (e.g. UART). Use full Busybox if stock `ps`/`netstat` are limited.  

- **Processes:** e.g. `cd /var/tmp/_tools && ./busybox-mipsel ps`
	- Note process owner (e.g. everything as `admin`/root → least-priv concern).
	- Flag non-standard binaries (e.g. vendor daemons) for later analysis.
	- Example (TP-Link WR841N): `httpd`, `cos`, Dropbear; `admin` runs most processes.
- **Sockets:** `./busybox-mipsel netstat -h` for help; `./busybox-mipsel netstat -aep` for listening/connected sockets and owning processes.
	- Look for unexpected listeners or bound interfaces.