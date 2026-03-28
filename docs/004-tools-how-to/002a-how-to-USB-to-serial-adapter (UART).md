# USB-to-serial adapter (UART console access)
**When:** You have identified UART pins (e.g. via logic analyser or multimeter) and want to connect to the device console from your PC/VM. 

**Content**:
- what is a USB-to-serial adapter and when to use it
- what are terminal emulators and why do we need them
- how to connect the USB-to-serial adapter

# What is a USB-to-serial adapter?
- USB↔Serial (`TTL`) — means: a USB dongle that lets you talk UART at low logic levels (not ±`12 V` `RS-232`).
- *only for UART* console I/O (`TX`→adapter `RX`, `RX`→adapter `TX`, `GND` common). 
- it basically turns the device’s TTL-level UART pins (TX/RX/GND, sometimes RTS/CTS) into a serial port you can use on your computer.
> - Always measure VCC & IO idle voltages first (see [[001b-how-to-multimeter]]).
> - Connect GND first. Do NOT connect `VCC` unless intentionally powering the target.
> - Never connect a 5 V TTL adapter to a 3.3 V / 1.8 V target. 
> - If in doubt, use a level shifter or series resistor (e.g., 10–100 Ω) on TX/RX. see #link 
> - Don’t drive a pin that’s hard-shorted or actively driven low.

![Screenshot](../images/Pasted%20image%2020250920213325.png)
## Typical uses
- see live transmissions
- interact with console, read console output
- capture activity for later correlation (activity in web UI and see what the device logs on UART -> map functions to binaries)
- debug commands: some devices expose hidden debug menus or root shells via UART
- bridging to other tools: advanced workflows can use the adapter for scripting (Python `pyserial`) to fuzz or automate serial commands
## What is TTL
TTL = Transistor-Transistor-Logic
- **RS-232 serial** (the kind with big DB9 connectors) uses **±12 V** swing:
    - Logic 1 ≈ −12 V
    - Logic 0 ≈ +12 V
- **TTL-level serial (UART)** uses the same _protocol_ (start bit, data bits, stop bit), but voltages are lower and unipolar:
    - Logic 1 ≈ Vcc (often 3.3 V, sometimes 5 V, 1.8 V, etc.)
    - Logic 0 ≈ 0 V (GND)
That’s why you can’t just plug an old RS-232 cable straight into a router’s UART pins — the voltages are wrong and you could fry it. A **USB↔TTL adapter** (FTDI, CP2102, CH340, etc.) converts:
- **PC USB** ↔ **low-voltage UART** (1.8V/3.3V/5V)

# Terminal Emulators
A **terminal emulator** is software that lets you interact with text-based systems (like shells or serial consoles). It's called an emulator because it mimics old physical terminals. When you connect to a router via UART, you use a terminal emulator to **view its logs and maybe even get a root shell**. The key tool you're interacting with is **your computer's terminal software**, not the UART hardware directly.

When you plug a **USB-to-UART adapter** into your PC and connect to something like a router or embedded board, you're dealing with **raw serial data**. A terminal emulator:
- opens the serial port (e.g., `/dev/ttyUSB0`)
- configures the baud rate (e.g., 115200)
- lets you see boot logs, enter commands, etc.
You're not using a regular "shell" on your computer — you're watching and interacting with the **console output of the router itself**, like a live window into its brain.
## So the key components are:
1. the **UART interface**: on the router (usually a 3-pin or 4-pin serial header: TX, RX, GND, and sometimes VCC)
2. **USB-to-UART adapter**: converts signals so your computer can receive them via USB
3. **terminal emulator software**: something like `screen`, `minicom`, `picocom`, or `PuTTY`, which shows the serial output and lets you interact with it
## `Screen` terminal emulator
We're using commands for the `screen` terminal emulator program for Linux/unix
You're **not interacting with UART or the router directly** when you press `Ctrl-a` — you’re controlling the **terminal software on your PC**.
- `Ctrl-a` is the command prefix in `screen` which enters command mode in `screen`.
- `[` (left square bracket) puts you into **copy/scrollback mode** in `screen`.
- Once in that mode, you can scroll using arrow keys or PageUp/PageDown.
- To **exit copy mode**, press `Esc`.
### Screen commands
check `man sreen`
or use in-terminal help: `Ctrl-a ?` in `screen` gives you a list of keybindings.
## Alternative Emulators for Serial/UART comms 
Used to connect to routers, microcontrollers, etc.

If you don’t like `screen`, some tools have easier scrollback:
- `minicom`: scroll with `Shift + PgUp`
- `PuTTY` (on Windows): scroll normally with scrollbar
- `tmux`: modern alternative to `screen`; scrollback is easier
- `picocom`: very minimal, usually no scrollback
- `Tio`: modern and user-friendly UART tool (`sudo apt install tio`)

| Tool      | Platform    | Notes                                             |
| --------- | ----------- | ------------------------------------------------- |
| `screen`  | Linux/macOS | Lightweight, minimal; supports serial connections |
| `minicom` | Linux       | Friendly for serial; menu-based config            |
| `PuTTY`   | Windows     | Widely used for SSH and serial                    |
| `Tio`     | Linux       | Modern, auto-detects serial devices               |
| `picocom` | Linux       | Very lightweight and simple                       |
## Emulators for Local Shell or SSH 
These are terminal emulators used to run a shell on your own machine or connect over SSH:

|Tool|Platform|Notes|
|---|---|---|
|GNOME Terminal|Linux (GNOME)|Full-featured GUI terminal|
|iTerm2|macOS|Popular replacement for macOS Terminal|
|Windows Terminal|Windows 10+|Modern, supports tabs, PowerShell, WSL, SSH|
|`xterm`, `alacritty`, `kitty`, `terminator`, etc.|Various|Alternative terminal emulators|
# How to connect USB to serial adapter
## On test device
- test device *unplugged*
- test device Ground -> USB-UART Adapter Ground (Black Wire if possible)
- no need to use `VCC` as they both will be powered by their own power supply (router through the jack and USB through this USB portion, aka the plug that plugs into pc USB port)
- cross `Tx` and `Rx` wires
- use female to female jumper cables to make the connection, colours don't matter
- connect the adapter to your computer
> make sure you test the correct connections before you connect it to your computer; make sure you check voltage on whatever we're testing, cause if you connect your computer to a higher voltage, you can damage the internals of your computer
![Screenshot](../images/Pasted%20image%2020250920212640.png)
## On computer
- Ensure USB passthrough to VM if needed: `notes-methodology/001-concepts-fundamentals/003-USB-passthrough`.
- find device name:
	- Linux: everything's a file; plug sth in and it shows up in `/dev` folder as file
	- in order to interact with the device through the terminal (aka our usb to uart adapter), we have to figure out the *name* of that device file with `ls -l /dev/serial/by-id`
	- can also look at `sudo dmesg` (diagnostic message); good for hardware detection; prints out log messages from kernel, including:
		- bootupmessages
		- *hardware events (plugging in USB device)*
		- error/warning messages related to system hardware or drivers
	- here we see the device name `../../ttyUSB1`
### Use `screen` to connect to it
- we use tool `screen` to connect to it; it is a screen manager with terminal emulation, that means 
- the only parameter we need is the baud rate, we don't need the others as we use the defaults for those
- screen opens the device file to talk to the adapter which is physically wired to the target device (router)
- `sudo screen /dev/ttyUSB1 115200`
- then plug in the router
- if the output you see is garbage, then some of your serial parameters are wrong and you need to figure out what went wrong (quite likely baud rate is wrong)
- if everything goes right you see the boot up and eventually `dropbearkey` until eventually we just get the normal logs which means boot is done
#### Useful screen commands
```
#start it (UART, device name, baud rate)
screen /dev/ttyUSB0 115200

# exit safely
Ctrl+A
K
y

# detach without killing (detaches from session)
Ctrl+A
D
# reconnect later
screen -r

# if screen session contains a shell, type
exit
# or press
Ctrl+D



```
### Drop into a shell and enumerate
- just press `enter` (if no auth you might just drop straight into a root shell)
- and try `whoami`
- and it might say `whoami: not found`
	- in embedded systems, size matter, so they won't include any of those binaries that's why it's not here
- if you get kicked out of the terminal emulator by a log or something, just press `i`
- check `ls` and `pwd` and we see the root file system
- note: you can't scroll up, need to enter `copy mode` with `ctrl+a+[` and `Esc` to exit that mode

