# Prep
I connected to the device's UART debut / factory test console and got the following output during boot:

Remember: **Do NOT connect the +6V pin to your USB-TTL adapter.**

Typical UART connection to a UART-to-serial connector:
```
adapter RX → board TX  
adapter TX → board RX  
adapter GND → board GND
`````

Baud rates to try:
```
115200  
57600  
38400
```

Tools:
- pogo pins (spring loaded), can touch pads temporarily, with jig to hold them in place
- -> check voltage of UART, 3.3V or 5V, use USB-to-UART adapter that matches the logic level

# Summary of findings
### Hardware
- CPU: **MW1892D**
- LCD controller: **ST7789**
- Clock: **132 MHz**
- 1 MB of SDRAM
### Firmware features
- Firmware version / build ID: `V320PUFU7770`
- engineering console exposed via UART
- ATE (automated test equipment) factory test mode
- debug info command and LCD dynamic setting
- low-level microcontroller, no Linux
- buttons possibly connected to an ADC input
- performs a power-on self-test
- chip performs oscillator calibration.
- flash memory layout:

| Region                | Size          |
| --------------------- | ------------- |
| CTRL_FLASH_MAP        | 0x400 = 1 KB  |
| FLASH_USERSETTING_MAP | 0x1000 = 4 KB |
### RF system
- custom RF frontend: RF chip RF_PA1288 -> may be RF amplifier, or front-end module
- configurable capacitor network
- device likely has diagnostic RF commands

# Details
## just parent unit on
![Screenshot](images/Pasted%20image%2020260316131232.png)

### boot / board initialisation
```
board installer : installing charger --->ok.
board installer : installing adarray-key --->ok.
board installer : finish. total : 2
```
- means: firmware is running initialisation routine for board peripherals
- the "board installer" is not installing, it is **registering** hardware drivers
- it initialises two modules
	- `charger` -> battery charging circuit driver
	- `adarray-key` -> analog button array driver
Many embedded devices connect buttons through **resistor ladders into an ADC** instead of separate GPIO pins.

So this probably means:
- The parent unit has **buttons connected to an ADC input**
- Firmware loads the **button driver**

See [[003-ADC]] for more info.
### LCD initialisation
The firmware is initialising the LCD driver:
```
st7789_Horizontal screen
MCU_MPU
TE 1
lcd = st7789_Horizontal screen .init
```
The device display uses the **ST7789 LCD controller**, a common SPI TFT display controller.

|Field|Meaning|
|---|---|
|ST7789|display controller chip|
|Horizontal screen|screen orientation|
|TE 1|tearing effect sync enabled|
### Hardware register checks
The firmware is checking **internal registers or memory blocks**.
Looks like a hardware self-test
```
InitR24=7f, R2D=25
R24=0xFF, R2D=0x24
Block A Success !
Block B Success
Both of two block is pass !
```
Likely possibilities:
- internal SRAM test
- flash integrity check
- RF subsystem registers

Result:
**Both blocks passed.**
So this is **a power-on self-test**.

### RF subsystem initialisation
The firmware is bringing up the radio subsystem
```
Open_RF pass !!!!!!!!!!!
PU-CAP=0x40
BU-CAP=0xe0 0xe0 0xe0 0xe0
Key Open Success !
```

“Open_RF pass” means:
RF transceiver initialization succeeded.
The capacitor values likely configure the **RF tuning network**.

|Field|Meaning|
|---|---|
|PU-CAP|pull-up capacitor config|
|BU-CAP|buffer capacitor config|
These may tune the **RF oscillator or antenna matching network**.

### CPU / chip information
```
HP26
CLOCK_132
MW1892D
RF_PA1288
```
This means the CPU is running at `132 MHz` (`clock_132`): fixed clock config
- main chip `MW1892D` -> matches external inspection
- RF chip RF_PA1288 -> may be RF amplifier, or front-end module
- no idea what `HP26` is? -> some sort of custom firmware logging? 
	>  once I dump the firmware, look for ASCII string `HP26`

### Firmware version / build ID
`V320PUFU7770`
likely an internal product code
coudl be `V320` maybe `version 3.20`

### Engineering test console
```
Please key 'y' or 'Y' to execute ATE mode.
Please key 'd' or 'D' to display Debug Info.
Please key 'l' or 'L' to enable LCD dynamic setting.
```
I have access to the engineering console!
ATE = Automated Test Equipment mode
possibly allows
- RF testing
- camera testing
- speaker testing
- sensor tests
- radio calibration

|Key|Function|
|---|---|
|y|enter factory test mode|
|d|dump debug info|
|l|LCD diagnostic mode|
This console means the device likely contains **diagnostic RF commands**.

If ATE mode exposes RF settings you might be able to:
- change frequency
- force transmit
- enable test packets
That is **very useful for SDR analysis**.

#### RF shutdown
because I forgot to plug in the baby unit, the firmware shut down the radio and I got no results when trying to press `y`.

![Screenshot](images/Pasted%20image%2020260316154740.png)

`preamble error` might mean:
The device uses a **packet-based digital RF protocol**.
cause `y` or `d` or `l` might trigger code that touches the RF subsystem; and somehow the connection between baby and parent unit didn't connect right
Maybe The parent unit is trying to receive packets but the baby unit is not transmitting.
A **preamble error** means the receiver expected the preamble pattern but did not detect it correctly.
#### Purpose of the preamble
The preamble is a repeating bit pattern used so the receiver can:
• lock onto the signal  
• synchronize the clock  
• adjust gain and frequency  
• detect that a packet is starting

Common patterns look like:

```
1010101010101010  
or  
0xAA 0xAA 0xAA
```

Alternating bits are used because they are easy for the receiver to lock onto.

## with both units on:
- note the gibberish first line; maybe different baud rate needed to see this... or did I miss it? 
![Screenshot](images/Pasted%20image%2020260316160414.png)
![Screenshot](images/Pasted%20image%2020260316160454.png)
### Clock tuning stage

```
tuning2 done  
CLKTUN=1478  
t=81CF476
```

This suggests the chip performs **oscillator calibration**.
Embedded radios usually calibrate their crystal oscillator at boot so the RF frequency is correct.

`CLKTUN` likely means:
Clock tuning value = 1478
That value adjusts the internal PLL or oscillator.
### SDRAM initialization

```
PU sdram tuning over  
0x1000 TotalSize=0x100000
```

This tells us something about system memory.
`0x100000` bytes = 1,048,576 bytes
So the system likely has **1 MB of SDRAM**.
This is typical for low-cost video devices.

### Flash memory layout
This is a very useful reverse-engineering clue:
```
sizeof(CTRL_FLASH_MAP)=0x400  
sizeof(FLASH_USERSETTING_MAP)=0x1000
```
That means the firmware defines **specific regions in flash memory**.

| Region                | Size          |
| --------------------- | ------------- |
| CTRL_FLASH_MAP        | 0x400 = 1 KB  |
| FLASH_USERSETTING_MAP | 0x1000 = 4 KB |

These probably store:
- device configuration
- pairing information
- user settings
- RF calibration
This becomes important if you later dump the flash.

### The new lines at the end
These are new and interesting:
```
PU mode  
Start PU Normal Mode  
dbg log init (u8_StartTest=1)
```
Interpretation:

|Line|Meaning|
|---|---|
|PU mode|Parent Unit mode|
|Start PU Normal Mode|leaving test boot and starting normal operation|
|dbg log init|debug logging system started|

So the boot process transitions from **initialization → normal runtime mode**.
After:
```
dbg log init (u8_StartTest=1)
```

nothing else prints because the firmware is now **running its main loop**.
something like:
```
while(1) {
    process_buttons();
    process_rf_packets();
    update_display();
}
```
So the UART appears frozen but actually the system is just **running quietly**.

## pressing d while baby unit off
usb plugged into computer
started screen
baby unit not plugged in
attach cables to uart pads
turn on parent unit
spam with `dddd`
![Screenshot](images/Pasted%20image%2020260317094431.png)

- means the firmware is **continuously measuring audio level from the baby unit** and printing the result.
- Inside the parent unit firmware there is almost certainly code like:

```
energy = calculate_audio_energy(samples);  
printf("Sound Energy = 0x%x\n", energy);
```
“Energy” in audio DSP typically means:
- sum of squared audio samples
- envelope level
- voice activity detection metric

So the device is probably doing:
1. Receive RF audio packets
2. Decode audio
3. Measure amplitude
4. Print energy value

Since your **baby unit is OFF**, the value stays:
`0x0`
because **no audio frames are arriving**.

THIS MEANS:
- firmware has debug logging enabled

## pressing d while both units on
nothing new, seems to just log, no interactiveness