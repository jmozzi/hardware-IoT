# Firmware extraction and analysis (binwalk, strings, entropy)

**When:** You have a raw firmware image (e.g. from a flash dump or vendor download). 
## Summary
- You are working with a **raw binary image** from device storage (flash). It usually contains bootloader + kernel + rootfs, often **compressed or packed**; flash dumps are typically packed to save space or hinder analysis.
- **binwalk** scans for embedded files and common formats (gzip, LZMA, SquashFS, etc.) and can extract them; it also helps detect encrypted regions.
- Use **strings** and **binwalk -E** (entropy) to see what is plaintext vs compressed/encrypted before extracting. Gibberish = probably encrypted or compressed

## Run `strings` to see unencrypted vs encrypted
`strings -n 10 <filename>`

once you see gibberish that's probably encrypted/compressed
bootloader often not encrypted/compressed, because has small RAM

## Unpack/extract the firmware with binwalk
### Look at sections
run `binwalk` with no options on the binary and it will show you the sections
it may not extract U-Boot. 
For that, see [[#how to extract manually]] below.
### Look at entropy (encryption/compression hints)
`binwalk -E <binary>` 

check entropy for hints to encrypted/compressed areas:
- the more random it is, the closer the entropy is going to be to `1`
- -> encrypted or compressed, because those encryption/compression algorithms will make the bits appear very random
### Extract SquashFS root filesystem
with `binwalk -e <binary>`

Things I could do:
- compare this linux kernel with the open source release and check out the modifications that may have been made and whether they've introduced any vulns

## Analyse extracted files
- Run `file` on extracted blobs to identify kernel, filesystem, etc.

## How to extract manually
If binwalk does not extract everything (e.g. U-Boot or custom partitions), you may need to use offsets/sizes from `binwalk` or from live enum (e.g. `/proc/mtd`) and `dd` or a hex editor to cut out firmware/filesystem regions.

### Extract U-Boot
Why? 
When other sections are encrypted or compressed, reversing U-Boot can reveal decryption logic and keys so I can decrypt the rest.


