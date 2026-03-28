# Reversing with Ghidra (decrypt functions, key extraction)
Exapmle: TP-Link Router project (TCM course)

**Goal:**
- Reverse engineer shared objects (and binaries) you identified earlier.
- Example: decrypt config files (e.g. XML) and look for underlying vulns.

**Tools:**
- Ghidra (software reverse engineering framework)

**High-level steps:**
- search for function 
- check print functions/error messages for human readable stuff
- follow clues/figure out what certain variables are/do
- rename where you can
## Install Ghidra
`sudo apt install ghidra`
once done launch it with `ghidra`
## `file` and hexdump `hd`
as an example, lets look at binary `busybox` 

Run `file` on it:
![Screenshot](../images/Pasted%20image%2020250916182854.png)
- `ELF` is binary format for Linux

Read it with `hexdump`: `hd busybox | head`
![Screenshot](../images/Pasted%20image%2020250916183027.png)
- left row: address of locations
- middle: content (starts with magic byte), hex characters
	- are the instructions that tells computer what to do when it runs this binary
	- machine code that processor understands
- right: tries print out readable content
## Recap on various abstractions - compiling - decompiling
- C program - assembly code (human readable machine code) - machine code (binary)
- C gets compiled with compiler specific for the architecture and it will turn C into machine code (few steps) which is the executable we have
- decompiling binary/executable: translate that machine code back into assembly code/pseudo C code
	- tools: Ghidra, IDApro, prior to those tools, just use decompilers to do reversing
	- today's tools (Ghidra/IDApro) can take assembly code and (try) convert it back into a C representation (though not fully complete and exact)
		- strictly speaking, I think disassembly is from binary to assembly, and then decompile from binary/assembly to pseudo C code
		- **Loss of Information:** Because compilers strip away variable names, comments, and specific formatting during the original compilation, a decompiler must "guess" these details. This is why the result is "pseudo": not a perfect recovery
	- still good to know assembly ;)
## MIPS instruction formats
`https://max.cs.kzoo.edu/cs230/Resources/MIPS/MachineXL/InstructionFormats.html`
- **Registers**
    - `a0, a1, a2, a3` → MIPS convention: argument registers 0–3.
    - `s0, s1, s2, s3, s4` → callee-saved registers.
    - `v0` → return value register.
    - `t9` → often used as a function pointer register before `jalr`.
    - `gp` → global pointer (for accessing global/static data).
    These are giveaways for MIPS.
- **Instruction mnemonics**
    - `move` (pseudo-instruction for `addu reg, reg, $zero`).
    - `addiu` (add immediate unsigned).
    - `jalr t9` (jump-and-link via register → how MIPS does indirect function calls).
    - `sltu` (set on less than, unsigned).
    - `beq v0,zero,label` (branch if equal).
    - `lw` / `sw` (load word, store word).
    These are all classic MIPS32 instructions.
    
- **Stack usage**
    - `sw ra, local_4(sp)` saves the return address, this is standard MIPS function prologue.
    - Locals accessed via `local_xx(sp)` offsets; Ghidra is showing the stack frame layout.
# Set up Ghidra
## Start new project
- `file > new project > non-shared project > `
- give project a name eg `tp_link_wr841n`
- import file we want to decompile and reverse into our project
- `file > import file > selectSharedObjectFileYouWant`  (example from TP-Link router project: `squashfs-root/lib/libcmm.so`)
- next screen is for specs, `confirm` if correct
## Open/analyze 
- double click on imported shared object file and it'll open the code browser
- prompt: would you analyze it now? click `yes`
- next screen are analysis options:  just go with defaults, click `analyze`
### Program Tree windows
- shows **sections** of program
- `PEstudio` for reverse engineering malware shows this data as well
### Symbol Tree window
- gives details on imports, exports, functions, labels, classes, namespaces
- expand functions and see list of all functions, in the TP Link Router project we could see the function names!
- note: Ghidra "sorts" the functions by starting letter in folders
### Listing Window
- shows machine language of that binary
- and how Ghidra is able to map that machine language and its instruction sets into the actual assembly language 

What are the various columns:
- first column: magic number
- the left column:  *addresses*, aka address locations in that file
	- and next to it that hex in blue: machine language stored in that section; this could be various things:
		- *instruction* sets for the actual processor
		- or it could be *data*
- third column: *assembly language* that corresponds to that instruction from previous column
- and fourth column: 
	- if it's data is being stored -> we see the data 
	- if it's an instruction set, that is going to have variables passed to it -> I see those

## Decompile a function
see [[005-reverse-decrypt-function]] 
### Example function: `ftext()` 

- starts with setting up variables that are being used locally inside that function
![Screenshot](../images/Pasted%20image%2020250917105055.png)

- further down I see the address location column, hex (machine data) and assembly code
- and on the fourth column I see the variables or things that are being passed into those functions
![Screenshot](../images/Pasted%20image%2020250917105156.png)

- go back to start and click in this function () for Ghidra to decompile the assembly language into pseudo C code:
![Screenshot](../images/Pasted%20image%2020250917105518.png)

- now relate the assembly on the left to the C code on the right:
	- in above screenshot, the decompiled version has figured out what some of those variables are (bool, int, etc)
	- further down the pink, that's a function (`memset()`)
	- it shows us some (`if`, `else`)

### Reverse the encryption function
- use `search` to find any mention of `decrypt` etc
	- search>program text ... opens search box, enter `decrypt` and tick `functions, labels, comments`
	- click `search all` as it  gives list of all of them  
	
![Screenshot](../images/Pasted%20image%2020250917110349.png)

- look through these until I figure out it's `dm_decryptFile`
- double click and it'll take to me back to the listing's' respective spot
![Screenshot](../images/Pasted%20image%2020250917110647.png)

### Achieve goal: understand encryption and get key
#### check print functions and/or error messages: confirms DES encryption
- is there any print function or error message printed in plain human readable text
	- name of function is printed out `dm_decryptFile`
	- and an error `Buffer exceeded, decrypt buf size is %u, but dm file size is %u",param_3,param_1);`
		- here the first `%u` is replaced with whatever is in this parameter 3 score variable `param_3` and the second `%u` refers to `param_1`
	- there's another print: `cdbg_printf(8,"dm_decryptFile",0xbd6,"DES decrypt error\n");`
		- another error message? shows name of function and `DES decrypt error`
	- all of the above confirms we're doing decryption and that it's `DES`

DES is old -> search online
#### find key
- google DES encryption key length
	- short key of 56 bits, symmetric block cipher that operates on data blocks of 64 bits in size.
	- DES uses a 64-bit key (8x8 bytes)
	- we look for 64 bits in length or 8 bytes
- in Ghidra at the beginning line 6, variables are defined, and the array is initialised `undefined auStack_28 [8]` of length `8`
- and also in `memcpy()` line 9, there is also a length of `8` (here we copy data into that array)
	- the `&` in line 9, is a pointer, (get the actual data that's stored at that memory location)
		- double-click on this location to go to that section of data
	
![Screenshot](../images/Pasted%20image%2020250917142647.png)

and the data in here is 
- `47 8d a5 0f f9 e3 d2 cb`
- this looks like the decryption key hard-coded into the shared object file
	- so I can take this and decrypt the xml files I found earlier (see TP-Link router project for context)
### Rename variables for ease of read
- when code is compiled, all *names of variables are stripped/removed*
- Ghidra gives guesses, calls `undefined` if it doesn't know data type
- try figure out what a variable is there for and rename i:
	- the error message tells us what the variables are
		- `param_3`: buffer size
			- right-click and rename variable: `dec_buf_size`
		- `param_1`: dm file size, 
			- rename:  `dm_file_size` (the encrypted data length)
		- `auStack_28`: that's the key
			- rename: `enc_key`

