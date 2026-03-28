- `strings -n 10 <extracted firmware>`    -> if gibberish, then it's encrypted/compressed
- `binwalk <extracted firmware>`                  -> identifies different sections of the firmware
- `binwalk -E <extracted firmware>`           -> shows Entropy 
![Screenshot](../images/Pasted%20image%2020250916112119.png)
the more random it is, the closer the entropy is to `1`; meaning the file is either encrypted or compressed, because those encryption/compression algorithms will make the bits appear very random and in the graph we can see the different sections of the firmware

- `binwalk -e <extracted firmware>`              -> extracts the filesystem