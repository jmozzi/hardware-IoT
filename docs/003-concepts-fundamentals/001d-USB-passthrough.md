# USB passthrough guide
**When**: 
- I plug in a USB and want it to be passed through to my VM.

**How**:
1. **Quick Check on USB Devices:**
    - Run `lsusb` in Kali to list connected USB devices.
    - If you don’t see the device, connect it like this:
2. **Connecting USB Devices - VMware:**
    - In `VMware`, navigate to:  
        `VM > Removable Devices > [Select your device] > Connect (Disconnect from Host)`
    - This will attach the device to the virtual machine and disconnect it from the host system.
3. **Connecting USB Devices - Virt-Manager:**
    - Open **Virt-Manager** and go to:  
        `Add New Hardware > Choose 'USB Host Device' > Select the device from the list of available devices > Save`
    - This will pass the USB device through to the VM.

### Additional Tips:
- **Ensure Device Visibility**: After following the steps above, check again with `lsusb` on Kali inside the VM to ensure it shows up.
- **For USB-to-UART Devices**: If you're passing through a USB-to-UART device (e.g., for serial communication), make sure to configure the correct permissions for `/dev/ttyUSB*` devices inside the VM.