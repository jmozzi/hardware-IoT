# datasheets
there is no datasheet on the device, only user manuals give hints
datasheets are for individual chips/components
## MW1892D 
- no datasheet, likely produced by Chinese semiconductor vendor; no public release of datasheets/documentation
Next steps:
- trace the SPI flash -> dump firmware -> reveals real SoC vendor
- check boot messages on UART -> should expose chipset
## H25S80 
- datasheet here:
https://www.alldatasheet.net/datasheet-pdf/pdf/313032/EON/H25S80.html
VSS = GND
this chip is 3.3V only
![Screenshot|549](images/Pasted%20image%2020260317122438.png)
## ST7789 LCD controller
Sitronix
datasheet possibly this one
https://www.buydisplay.com/download/ic/ST7789.pdf?srsltid=AfmBOoqufZurvzZRPdiDRqAMt533IwfDSN549vWjxeTx14ldEqXU8qrq

## 8002 audio power amplifier
https://jarl-mie.com/01/image/tec2020/HXJ8002_Miniature_Audio_Amplifier_Datasheet.pdf
# user manual:
https://www.babyfactory.co.nz/content/manuals/bm2700userguidev3pdf-0971718001595468008.pdf?srsltid=AfmBOoqvVzfISFj3jOFVBykDPOfc3BTSjlafm9Psco6RuSDrxVfkRFHK

- no pair button: baby unit and parent unit are already paired
- power LED light on baby unit: on when baby unit is turned on and is pared to the parent unit; flashes when baby unit is not being viewed or when link to the parent unit is lost

user manual provides these technical specs:
- RF band: **2407.5–2475 MHz** (frequency span)
- Technology: **2.4 GHz FHSS**
	- -> radio
- Display: **2.4" LCD (resolution: 320×240 QVGA)**
- Video: **MJPEG**
	- video encoding: MJPEG
- Channels: **21**
	- This indicates the monitor **frequency hops across 21 channels** in the ISM band.
- Temperature sensor
- Infrared LEDs for night vision
- Crystal-controlled PLL RF synthesizer (clock)
https://aucomms.vtech.com/assets/data/products/%7BC6AA8C38-07E8-40CB-B326-8370B3D02445%7D/manuals/BM2700userguide.pdf?utm_source=chatgpt.com

looks like Vtech requested confidentiality, so no internal schematics are available
https://fcc.report/FCC-ID/EW780-2365-00
