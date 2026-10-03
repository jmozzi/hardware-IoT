# FCC ID (generic OSINT)
- `fccid.io` - Federal Communications Commission ID:
	-  from the website: "The FCC gets its authority from Title 47 of the Code of Federal Regulations (47 CFR). 
	- FCC IDs are required for all wireless emitting devices *sold in the USA*. By searching an FCC ID, you can find details on the *wireless operating frequency (including strength), photos of the device, user manuals for the device, and SAR reports* on the wireless emissions."
	- `Grantee Code`: the first 3 - 5 characters identify the company that made the device
	- `Product Code`: the remaining letters and numbers identify the specific model of the device. This part of the code is created by the company
## Why use it?
- valuable OSINT tool
- to look up the device's internal hardware and design (if available)
	- manufacturer's can pay for confidentiality agreements and the sensitive documents are not publicly accessible
	- if public we get
		- high-res internal photos for:
			- chip identification (model numbers on chip), like MCU, CPU, flash memory, RAM chips
			- component tracking / find datasheets to research known vulns, pinout config and memory architectures
			- if I know which Flash memory chip (those hold the firmware), I can look up what tools are required to dump the firmware physically (via a reader)
		- user manuals, block diagrams, operational descriptions, test reports:
			- there might be software clues regarding the underlying OS (e.g runs on embedded Linux) or specific software protocols used
			- will state precise frequencies the device transmits on and type of modulation used
			- antenna design, placement and gain profiles
				- helps prep tooling
## FCC ID Search tool
https://www.fcc.gov/oet/ea/fccid 

# Other databases
- Korea KCC MSIP Certificiation `https://fccid.io/KCC.php`
- China (CMIIT ID) Certification  `https://fccid.io/CMIIT-ID.php`
- Brazil ANATEL Certification `https://fccid.io/ANATEL`
- Industry Canada Radio Equipment Certification `https://industrycanada.co/`
- Indonesia SDPPI Device Certification `https://fccid.io/ID/`
- Eurasian Economic Commision Cryptographic Tool Registration `https://fccid.io/EEC/`
- MAC Address Lookup `https://mac.lc/`
- Code of Federal Regulations `https://ecfr.io/`
- FCC Forms `https://omb.report/agency/3060`