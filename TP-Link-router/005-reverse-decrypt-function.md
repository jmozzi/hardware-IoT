# Reversing the decrypt function (TP-Link WR841N)
**Notes**: more info on [[004a-how-to-Ghidra]]

## Find decrypt function with Ghidra
- I create a new project and name it:  `file > new project > non-shared project > tp_link_wr841n`
- I import the Shared Object File that I want to check: `file > import file > squashfs-root/lib/libcmm.so `
- to analyze double click on imported shared object file to open; click `analyze`
- to search for decrypt function: `search > program text` enter '`decrypt`' and tick functions, labels, comments, click `search all`  
![Screenshot](images/Pasted%20image%2020250917112237.png)  
- look through these until figuring out it's `dm_decryptFile`
- double click and it'll take me back to the listing to the respective spot  
![Screenshot](images/Pasted%20image%2020250917112313.png)  
## Figure out encryption method
How is this encryption working? 
-> Check print functions and error messages and it confirms it's `DES` encryption
## Find the encryption key
Google DES encryption key length:
- DES uses a 64-bit key (8x8 bytes including 1 bit for parity), so only 56 bits is actually used in encryption rounds; the other 8 bits are parity bits (1 bit per byte)
-> *look for 64 bits in length or 8 bytes*
- in Ghidra at the beginning line 6, variables are defined: `undefined auStack_28 [8]` array of length `8`
- and also in `memcpy()` line 9: length of `8` (here we copy data into that array)
	- the `&` in line 9, is a pointer, (get the actual data that's stored at that memory location)
	- double-click on this location to go to that section of data: `47 8d a5 0f f9 e3 d2 cb`
> this looks like the decryption key hard-coded into the shared object file: `478da50ff9e3d2cb`

*Next step*: use the key to decrypt the `xml` files

![Screenshot](images/Pasted%20image%2020250917145152.png)

