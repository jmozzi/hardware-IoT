# Decrypting config files (TP-Link WR841N)

## Prep
I *make a copy of the config files before trying to decrypt them*, so I leave the original dumped firmware untouched.
- in my course folder, `mkdir configs`, `cd` into that folder
- copy both config files over `cp <file1> <file2> .
## Decrypt the config files with `openssl`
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

-> in this case, correct cipher method is `des-ecb` , found by trial and error (cause there is a range of `des` options to chose from)

*Next step:*
Take a look, or pipe it to `grep` -> see what I can find
eg `cat dec_default_config.xml | grep Pass`
-> in this case - found nothing of interest
Try the same for `reduced_data_model`: nothing

-> None of them have anything of interest.