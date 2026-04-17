- `strings -n 10 <extracted firmware>`    -> if gibberish, then it's encrypted/compressed
- `binwalk <extracted firmware>`                  -> identifies different sections of the firmware
- `binwalk -E <extracted firmware>`           -> shows Entropy 

![Screenshot](../../TP-Link-router/images/20250916112119.png)

The more random it is, the closer the entropy is to `1`; meaning the file is either encrypted or compressed, because those encryption/compression algorithms will make the bits appear very random.
In the graph I can see the different sections of the firmware.

- `binwalk -e <extracted firmware>`              -> extracts the filesystem