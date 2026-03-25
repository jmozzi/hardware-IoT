# Enumerating the extracted root filesystem (TP-Link WR841N)
Reversing will focus on `/lib`. Use the list of function names from live enumeration, see [[003-UART-shell-live-enum]].
## Search for `oal_wlan_ra_setWlanBasicCfg`
- relate UART shell/log messages to binary/shared object file 
	- search `/lib` for it `strings -f * | grep "oal_wlan_ra_setWlanBasicCfg"`)
	- *Result*: it's in this library `libcmm.so`

![Screenshot|589](images/Pasted%20image%2020250917111513.png)  
> if we find a vuln, we know how we can trigger it -> via the Quick setup in the web portal, cause that's how we found that function (with the help of uart shell and watching the logs while performing the functionality)

**Next steps:** [[007-util_execSystem-command injection]]
## Check `.xml` files in RFS folder
- Look for `.xml` files: `find -name "*.xml"` in the extracted rootfs (confirms configs from live enum). See [[003-UART-shell-live-enum]] (check out the `config` / `xml` files).
- Can't read the files (gibberish) -> encrypted  
![Screenshot](images/Pasted%20image%2020250917111619.png)  

- if files are encrypted: in `/lib` try find decrypt functions for those `xml` files `strings -f * | grep ".xml"`
	- *looks like `libcmm.so` is calling `/etc/default_config.xml` and `/etc/reduced_data_model.xml`, probably  contains  the decrypt function*
![Screenshot|911](images/Pasted%20image%2020250917111735.png)  

 *NEXT STEP:* reverse engineer that decrypt function 