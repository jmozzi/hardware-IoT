# Tracing function calls (TP-Link WR841N)
Trace functions to find injection points and check whether there is any sanitisation of user input.
Finding callers of `util_execSystem` and how they sanitise/escape user input (e.g. SSID/PSK or the character escaping seen in UART logs).
*How*: grep for individual words to find what is calling this string/function
![Screenshot](images/Pasted%20image%2020251002202005.png)
## Grep for `iwpriv` in `lib/`
- go to `/squashfs-root/lib` folder
- `strings -f * | grep iwpriv `
	- `-f` show where it is
	- `*` for all object files in this folder

- lots of results and we see this
![Screenshot|686](images/Pasted%20image%2020251002202303.png)  
formatting but we see the SSID being set
- open `libcmm.o` in Ghidra
- `search for strings` this time, `all blocks`, it'll find all the strings above the minimum length (set to 5)
![Screenshot](images/Pasted%20image%2020251002202506.png)
- lots of results:  
![Screenshot](images/Pasted%20image%2020251002202607.png)
## Narrow down the results
- narrow it down to exact string we're after: `iwpriv %s set SSID=%s` (see further up when we did strings command)
- use this to `filter` on the above result
![Screenshot|664](images/Pasted%20image%2020251002202731.png)
- double click and Ghidra will jump to that location
- brings us to where we have that data location  
![Screenshot](images/Pasted%20image%2020251002202830.png)
## Follow reference to other functions
- see on the right the `XREF` which is a reference to other functions
- unfortunately, all functions have lost their names in the compilation process
- double click on those functions to take a look  

![Screenshot|557](images/Pasted%20image%2020251002203021.png)  
- scroll further down  

![Screenshot|555](images/Pasted%20image%2020251002203046.png)  
Line 73: from previously reversing the `util_execSystem` function we know that the formatting is like this (see [[007-util_execSystem-command injection]]):
- the first parameter is the **command name ID** that we're printing
- next is that string that is going to be formatted into the actual command
	- that's `iwpriv` and the first parameter is `param_2` and the second parameter is `set SSID` and it equals the second parameter `auStack_158` (and that is the `SSID`)
-> now I know which variable is the `SSID`, so rename `auStack_158` to `SSID`
-> right click on that variable and click secondary highlight and highlight it to see other occurrences
## The sanitisation function
Line 72: we see this other function and it 's being passed 2 parameters, our `SSID` and `param_5`:
- the guess is that this is actually the **unsanitized** SSID
- rename `param_5` to `unsan_ssid`
- click on that function: this is the **sanitisation function**  

![Screenshot|555](images/Pasted%20image%2020251002203840.png)  
How this works:
- `for` loop, loops over the characters in the `SSID` string,
- it checks if ther eis a character with a *single quotation* (line 14)
- and then *escape* it with `0x5c` in line 15
- further down in line 20 onward:
	- moving around of variables; some temp variables; it's taking the initial parameter and then 
	- to the left and right of it puts the `0x27` which is a single quotation mark
looks like proper implementation of escaping
## HINT
If I don't want to trigger logs via the web interface, I can go to the entry point in Ghidra for `libcmm.so` and search for `util_execSystem`, and click on it to jump to the location. Scroll down to entry point of the function.  

![Screenshot|562](images/Pasted%20image%2020251002204631.png)  

I see all those other functions, aka 510 external references `XREF`
Click on `more` and there is the whole list.  
![Screenshot|564](images/Pasted%20image%2020251002204718.png)  

Check whether they call the `util_execcSystem`.
See whether it passes anything that could be a user input.
-> a way to look for command injection