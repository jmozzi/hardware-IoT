# `util_execSystem` and command injection (TP-Link WR841N)

**Goal:** Find and assess command-injection surfaces (user input → wrapper → `system()`/`exec()`). 
## Recap and goal
- During UART live enum, logs showed a repeated call by `[ util_execSystem ]`,  see [[003-UART-shell-live-enum#Prompting console messages]]
- Appears to be a log from a function in a shared object library -> so `util_execSystem` is **likely a function** in a shared library (`.so` file)
- Appears to be a system call (c function provided by kernel allowing user-space programs to request services from the kernel (e.g., reading/writing to files, executing commands, managing processes); dangerous for command injection if function uses user input --> check input validation / sanatisation).
- **`util_execSystem` is not a syscall** directly. It is a **user-space function** that **wraps** system calls (like `exec()` or `system()`) for ease of use. But the function it calls maybe eventually interacts with system calls like `fork()`, `execve()`, or others to run shell commands or programs.
- `util_execSystem` is part of `libcmm.so` from earlier (search `/lib` for it `strings -f * | grep "util_execSystem"` )

**Goal**: reverse the function `util_execSystem` to check:
- confirm it makes use of system calls
- potential for command injection aka check whether there are any validation/sanitisation mechanisms or not

I already saw individual character escaping in live enum ([[003-UART-shell-live-enum]], example: system tools on web portal). 
**So what’s the point?**
- learn how to look for command injection vulns in general
- [[008-tracing-function-calls]] traces how that character escaping is implemented.

## Steps
### Find the function in Ghidra
- Open library `libcmm.so` in Ghidra.
- Find the function by using the search feature and search for `util_exec`.
### Look for printable strings (`printf`)

![Screenshot](images/Pasted%20image%2020250930093011.png)  
Line 24: confirms we are in the right spot and gives us 2 variables
- function name being printed is: `util_execSystem`
- formatted variable `%s` which is passed the `param_1`
- and then `cmd is` and then another formatted variable which is `__s`
This matches the logs and the format we see there:
- function name (`util_execSystem`), variable ( eg `oal_wlan_ra_setSec`), then `cmd is` and then we pass in the string that is going to be run  
![Screenshot](images/Pasted%20image%2020250930093357.png)  

Rename the variables:
- `param_1`: rename to `cmd_id` 
	- this is setting eg in the above example what I saw a `oal_wlan_ra_setSec` in the logs
- `__s`: rename to `cmd_string`
	- this is the string that's being passed and is actually run

Then scan through the code and see whether anything sticks out (based on experience, I guess).
### Look for sys calls
Check if there's a user input that's passed in.  

![Screenshot](images/Pasted%20image%2020251001074638.png)  
- if yes, check out the variable that's being passed in `acStack_230`
- high-light it for better tracking (shows other places where it pops up) 

![Screenshot](images/Pasted%20image%2020251001074731.png)  
- it shows up being initialized as an array type `char` and set with character length `512`
- underneath in line 16, I see that the `cmd_string` is actually a pointer
- and in line 18, we are setting `cmd_string` pointer to the address of this `acStack_230`
- rename the `cmd_string` to `cmd_string_ptr` to reflect that it's a pointer
- and rename `acStack_230` as `cmd_string` as that's what's being run  

![Screenshot](images/Pasted%20image%2020251001074833.png)  
### How does `cmd_string` relate to the function and any validation?
How do I relate this `cmd_string` to what's actually being passed into the function (see line 2)  
![Screenshot](images/Pasted%20image%2020251001075304.png)  
And is there any validation performed on user input?

The next spot where I see `cmd_string`  is in line 22, `memset()`
- it looks at the address of `cmd_string_ptr` (which is the address of `cmd_string`)
- and it fills that address with `0` up to `0x200` location, basically zero-ing out what is in that address location

In line 23, `vsnprintf` is called, this is where the `cmd_string` is being set (see line 28)  

![Screenshot](images/Pasted%20image%2020251001080237.png)  

 `vsnprintf` is a standard C function and it works like this:
- in line 24 there's the `cdbg_printf` function which says: print out the string and format and print it to the terminal
- `vsnprintf` is similar, but instead of printing to the terminal, it stores/copies it into another string, so that we can call that string; basically it's a **string formatting function**
- for standard functions look at the documentation https://www.ibm.com/docs/en/i/7.4.0?topic=functions-vsnprintf-print-argument-data-buffer
#### `vsnprintf` function
![Screenshot](images/Pasted%20image%2020251001080748.png)  
- `char *target-string`:
	- first the location where it'll store the formatted data, in this case a pointer to the `cmd_string`, -> so we format the string and put it into this `cmd_string`
- `size_t n`:
	- actual allowed size of input that we can copy into this target string (prevents buffer overflow), in this case `0x1ff`, that's `511` in decimal
- `const char *format`:
	- that's the string that's actually going to be formatted, in this case `param_2`, this is what's going to be passed in (in this case it is  the pointer that is pointing to the string that we're going to format)
	-> let's rename `param_2` to `unformat_string`
- `va_list arg_ptr`:
	- this is a list **argument pointer**: `va_list` is special type of list in C that is filled with arguments, bit like linked lists; the first argument points to the next and the last says the list is done; 
	- what that means in this case with `&local_res8`: we don't have to specify how many variables we'll be passing in to the function, instead we can have an unspecified amount; eg if the `unformat_string` would take 3 or 4 or 5 variables, we don't have to specify that; instead we can just pass in this `va_list arg_ptr` as the start and it will go through that list (and that's what `&local_res8` is, but it's not just a pointer, but also the very first format variable)
	- and in line 20, that `local_res8` is `param_3`, so let's rename `local_res8` to `va_ptr_format_var`
	- and rename `param_3` to `str_format_var_1`  
![Screenshot](images/Pasted%20image%2020251001082040.png)  
![Screenshot](images/Pasted%20image%2020251001082017.png)  
- then we have the next variable which is `param_4`, in line 21
	- looks like it's not being used; but look at calls of the `util_execSystem` function, the `param_4` is actually the second and last variable that's part of the *format variable list* ... see [[008-tracing-function-calls]]
	- rename `local_resc` to `va_end_format_var` and `param_4` to `str_format_var_2`
#### recap of vsnprintf function
- we pass in this pointer `cmd_string_ptr` to an address location where we want to copy the formatted string
- we specify how many characters we will allow to copy over -> buffer overflow protection
- then we pass in a pointer to an unformatted string (`unformat_string`)
- and in that `va_ptr_format_var` we are passing in this kind of linked list to the actual formatting variables and that's the `str_format_var_1` and `str_format_var_2`
### So, is there validation on `cmd_string`?
- no
- so line 24 `cmd_string_ptr` is pointing to the address location of the command string `cmd_string`, line 19, 
- so whatever the line 24 `vsnprintf` puts out is going to be equal to the `cmd_string`, see line 29, and we just run that.
- that means no validation  inside the `util_execSystem` function
- what about the character string escaping we saw? 
	- that might happen, inside whatever is calling this `util_execSystem` function; see  [[008-tracing-function-calls]]
	- there we will see how that sanitisation is done by functions that call this `util_execSystem`




