# Decrypting config files (after reversing)

**When:** You have recovered the algorithm and key (e.g. DES + 8-byte key from Ghidra). 

## Option 1: `openssl`

Command:
```
openssl enc -d -des-ecb -K 478DA50FF9E3D2CB -nopad -in default_config.xml > dec_default_config.xml
```
`enc` - standard command for encryption/encoding
`-d`    - for decrypting
`-des-ecb` - the cipher method
`-K`    - the key (the one we found eg during reversing)
`in`    - specify input file
`-nopad`  - openssl does not apply padding

`bad decrypt` error:
- for block ciphers: means something wrong with block size (padding)
- `openssl` by default handles padding automatically for both encryption/decryption
	- strips padding during decryption if padding was applied during encrytion
	- and the reverse, aka apply padding during encryption
	- `-nopad` means `openssl` will not apply any padding (and if data size/block size isn't correct, encryption will fail)

## Decrypt option 2: cyberchef and raw hex of file
- use as per usual
- put in the key as per above
- Mode: ECB
- if issues uploading the xml file, can try this:
	- change the file to raw hex input (use hexdump) and copy/paste that in
	- on terminal `hd reduced_data_model.xml ` but bit painful to get output that just shows raw hex (and not the column of memory and strings)
	- other option `xxd -p reduced_data_model.xml > reduced_data_model.txt` just prints out raw hex, and copy from this file and paste into cyberchef


