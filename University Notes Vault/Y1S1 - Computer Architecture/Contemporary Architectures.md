# Metrics

## CPU Time

- CPU time is the time the CPU spends executing our program - Does *NOT* include time spent waiting for I/O, OS, etc

>[!Note] CPU Performance Equation
>$$
>CPUtime = \frac{time}{cycle} \times \frac{cycles}{instruction} \times \frac{instructions}{task}
>$$
>
>How fast a task is executed =  Clock Speed \* How many cycles per instruction \* Number of instructions per task

Instructions per seconds

- MIPS: Millions of instructions per second
	- ${}=sockets \times \frac{cores}{socket} \times clock \times \frac{instructions}{cycle}{}$
	- Meaning depends on architecture
	  
- FLOPS: Floating point operations per second
	- ${}=sockets \times \frac{cores}{socket} \times clock \times \frac{FLOP's}{cycle}{}$

## Energy (Watts)

| Wattage | Device                               |
| ------- | ------------------------------------ |
| 1W      | Arduino                              |
| 2W      | Smartphone, Raspberry Pi<br>         |
| 3W      | Wi-Fi router<br>                     |
| 20W     | LED                                  |
| 100W    | Desktop PC, TV, Monitor              |
| 500W    | Home GPU (RTX5090)                   |
| 1kW     | Horse, Lawnmower, washing machine    |
| 3kW     | Kettle                               |
| 5kW     | Home solar panels                    |
| 20kW    | Electric Car                         |
| 100kW   | Rack of GPUs (NVL72)                 |
| 3MW     | Traditional data centre (CPU only)   |
| 70MW    | Boeing 747 cruising                  |
| 100MW   | Current 1000-rack GPU compute centre |
| 1-3GW   | Planned GPU compute centers          |
| 4GW     | Drax Power Station                   |
## Benchmarks

A benchmark is a task or suite of tasks designed to be representative of what users do to give an estimate of performance

- Synthetic Benchmark:
	- WHETSTONE:
	  Emphasis mathematical/ trigonometric function speed
	- LINPAK:
	  Linear Algebra Package
	- DHRYSTONE:
	  Less emphasis on floating point operations than above
- Real World Benchmarks:
	- PHERONIX:
	  Test suite of a mix of Linux games, media, office apps, defined by large international community

## Amdahl's Law (1967)

- Potential speedup of a complete system due to speeding up one component by factor of N
- Consider a program such that a fraction f is sped up 
  -> a fraction (1-f) is left alonn
- T: original Total execution time

$$
Speedup = \frac{Old Run Time}{New Run Time} = \frac{T(1-f)+Tf}{T(1-f)+\frac{Tf}{N}}= \frac{1}{(1-f)+\frac{f}{N}}
$$

## Goodhart's Law (1975)

"When a measure becomes a target,
It ceases to become a good measure."

- As with all measures, benchmarks can be gamed!
- Worst case:
	- Pre-compute answers to known benchmark
	- Cache them
	- Detect benchmark being used
	- Spit out awnser in O(1) time
	- Some compilers even have flags to do this !


# Desktop Architectures

## The Fall of Computer Building

- 1980s: Computer builders ruled:
	- Everyone had the Same CPU's (e.g. 65022)
	- Differentiate by computer design
		- Memory, IO devices, ROM libraries (OS, compilers)

- Since 1990, we instead have PC's based on:
	- ISA designers
	- ISA implementors
	- Operating system defines the platform
		- Maintained for selected ISAs
		- Abstracts away all the hardware from the user
	- Builders are now just brands
		- Guarantee quality of sourced cheap commodity parts
		- Standard PC computer design originating from IBM
		- Most manufacturing done in unbranded factories
		- (Except Apple, still using the 1980s model.)

## x86 architecture

- 50 Years old in 2028
- a family of CISC architectures
- found in desktops, laptops, servers
- derived from model numbers of first few generations of processors
- Three generations(16, 32, 64-bit)
- Lots of instructions (3000+)
- epic backward compatibility
	- Machine code from 1978 is still executable!	  

>[!History]
>
>>[!Note] 1956:
>>
>>1956: WilliamSshockley and others awarded Nobel Prize in Physics for transistor invention at Bell Labs, NJ.
>>Shockley relocates to Palo Alto, California, to live near his mum, starts Shockley Transistor there.
>>
>
>>[!Note] 1957:
>>
>>Gordon Moore, Robert Noyce and the "traitorous eight" quit Shockley, found Fairchild Semiconductor.
>>Such behaviour was unheard of, considered disloyal and unethical
>>
>
>>[!Note] 1960s:
>>
>>Fairchild commercialises the integrated circuit (chip) One customer - huge demand and subsidies for ICs from US government for Cold War military Many Fairchild staff leave to start competing chip companies and get rich - creation of Silicon Valley
>>
>
>>[!Note] 1968:
>>
>>Gordon Moore, Robert Noyce quit Fairchild and found intel (Integrated Electronics)
>>
>
>>[!Note] 1969:
>>AMD (Advanced Micro Devices) founded by Jerry Sanders, to clone Intel products

### Classical Era


| Year | Architectures   | Bites | Typical Clock | ISA                                       |
| ---- | --------------- | ----- | ------------- | ----------------------------------------- |
| 1971 | Intel 4004      | 4bit  | 740kHz        |                                           |
| 1975 | AMD Am9080      |       |               | Clone of 4004                             |
| 1978 | Intel 8086      | 8bit  | 5MHz          | First x86: IBM AMD cross license enforced |
| 1982 | Intel 80186     | 16bit | 6MHz          |                                           |
| 1982 | Intel 80286     | 16bit | 8MHz          |                                           |
| 1982 | AMD am286 16bit | 8MHz  |               |                                           |
### Clone Wars

| Year     | Architectures  | Bites | Typical Clock | ISA                       |
| -------- | -------------- | ----- | ------------- | ------------------------- |
| 1985<br> | Intel 386      | 32bit | 16MHz         | 32 bit introduced         |
| 1989     | Intel 486      | 32bit | 50MHz         | +Pipelined +FPU           |
| 1991     | AMD am386      | 32bit |               | clone of 386              |
| 1993     | Intel Pentium  | 32bit | 75MHz         | +superscalar              |
| 1995     | AMD am486      | 32bit |               | clone of 486 - last clone |
| 1995     | Intel P5       | 32bit | 150MHz        | +MMX SIMD                 |
| 1995     | Intel P6(i686) | 32bit | 200MHz        | +SSE SIMD                 |
| 1996     | AMD K5         | 32bit | 133MHz        | Pentium Like              |
| 1995     | Cyrix Cx5x86   | 32bit | 140MHz        | Pentium Like              |
| 1996     | Cryix 6x86     | 32bit | 140MHz        | Pentium Like              |
| 1997     | AMD K6         | 32bit | 300MHz        | 3D NOW - SIMD rival       |
| 2001     | VIA C3         | 32bit | 500MHz        | Pentium Like              |
| 2001     | AMD Athalon    | 32bit | 2GHz          | First to reach 1 GHz      |
### 64 Bit branding era


| Year | Architectures         | bites | Typical Clock | ISA                                                                                   |
| ---- | --------------------- | ----- | ------------- | ------------------------------------------------------------------------------------- |
| 2000 | AMD amd64             | 64bit |               | AMD overtakes intel by defining amd64 ISA, used through the era, beating intels IA-64 |
| 2001 | Intel IA-64           | 64bit |               |                                                                                       |
| 2003 | AMD Hammer 2-3 GHz    | 64bit |               | First to implement amd64                                                              |
| 2006 | Intel Core            | 64bit | 2-3GHz        | First dual core, hyper thredaing                                                      |
| 2007 | AMD 10th              | 64bit | 3.5GHz        | Dual core                                                                             |
| 2008 | Intel Tick Tock cycle | 64bit |               | Tick = die shirnks<br>Tock = new architecture + more cores                            |
| 2008 | Intel Sandy Bridge    | 64bit | 3.5Ghz        | First nueral net branch predictions                                                   |
| 2012 | AMD Piledriver        | 64bit |               |                                                                                       |
| 2013 | Intel Haswell         | 64bit | +SSE4.2       | Confusing brand names                                                                 |
| 2017 | Intel CoffeeLake      | 64bit | 3.5GHz        |                                                                                       |
| 2017 | AMD Zen               | 64bit |               | Up to 32 cores                                                                        |
| 2020 | AMD Zen 2             | 64bit | 3.5GHz        | Fix meltdown/ spectre                                                                 |
| 2020 | Intel Ice Lake        | 64bit | 3.5GHz        | Fix melt down / spectre                                                               |
| 2024 | Intel Lunar Lake      | 64bit | 3.5GHz        | Core Ultra, nueral proccesing, remove hyper threading                                 |
| 2026 | Intel Panther Lake    | 64bit | 3.5GHz        | Lower energy usage                                                                    |
| 2026 | AMD Zen 6             | 64bit | 3.5GHz        | NPU                                                                                   |

### Boot Proccess

- Power up
	- x86 CPUs still start up in 8086 "real mode" (1MiB) for compatibility!
	- CPU Hardwired to start with program counter
	- x86 program counter hardwired to initialise to 0xFFFFFF0
	- This is at the top of the 1MiB space - an annoying place

- Bootloader (e.g opensource coreboot)
	- Memory-Map a boot subroutine to 0xFFFFF0 in ROM firmware
	- Switches x66 into modern x64 mode
	- Initialise northbridge, southbridge and RAM controllers
	- Call another ROM firmware program in 64bit address space

- BIOS: (e.g. opensource tiancore)
	- UEFI standard (Unified Extended Firmware Interface)
	- Flashable firmware ROM containing executable subroutines
	- Mounted on the bus, in the address space
	- display pixels and chars, input chars from keyboard, FAT file system
	- functions for graphical menus and options. e.g. overclock, boot device selection
	- Similar to 1980's 8 bit operating systems
	- Functions to check standard file system locations for programs to run
	- (Could stop here and write programs on the UEFI)

- OS Loader: (e.g. opensource Grub2)
	- Usually the main program run by the bios
	  
>[!Warning] Controversies:
>
>- Secure Boot
>	- Part of UEFI standard, lobbied for by closed source OS maker
>	- Locks UEFI down to boot only one preinstalled OS
>	- Knowing architecture and help fix this *bug* and install a *better OS*
>
>- Undocumented Intel MINIX3 layer (since 2008)
>	- Intel Management Engine
>	- Full hidden operating system
>	- includes sockets, web server
>	- automated updates, full remote access.

# Smart Architectures

## Smart Devices

- General purpose computers built into devices
- Easily re-programmable by users, e.g. by installed "apps"
- Usually run an operating system
- Often evolve from embedded systems

e.g.
- Smartphone
- Smart TV
- Smart watch
- "Smart router"
- Smart fridge

Small size, low power consumption.

## Quantitative RISC Design

- Count frequencies of actual instruction use
- Then reduce instruction set to optimise most common needs

## RISC-V Open Source ISA

- Fully Open Source ISA
	- Design team includes author and original designer of RISC, David Patterson
	- Supported by Google, AMD, Microsoft, NVIDIA, IBM, HP, Oracle, etc...
	- 32, 64, and 128bit versions
- RISC style instructions
	- Separate Memory Access from the ALU
	- Specify Output Registers (vs accumulation)
	- Improves pipelines/branch-prediction/OOE
- Base instruction set + optional extras
- Uses byte addressing

>[!Example]
>```riscv
>;Memory
>l rdest, addr ;load
>s rsrc, addr ;store
>
>;Arithmetic
>add rdest, ra, rb
>sub rdest, ra, rb
>addi rdest, ra, int
>and rdest, ra, rb
>or rdest, ra, rb
>
>;Branching
>beq r1, r2, pc
>bne r1, r2, pc
>
>;Subroutines
>jal rpc, dest; jump and link
>```

### Base Register Set

- x0-x32 integer registers
- +standard names/conventions for their uses,
- e.g. argument passing
- +control, status registers, stack pointer
- +32 optional fp registers

#### Extension Sets

- Define optional additional instructions / registers eg.
	- I : Basic Integer add / subtract / shift / bitwise logic
	- M : Integer multiplication and division
	- F,D,Q : Single, double, quad precision floating point
	- B : bit twiddling
-  and more...

- to specify a particular ISA: RV64IMF

### RISC-V Implementations

- RISC-V is an open ISA, not an implementation
- May be implemented by many people, hardware, licences, styles etc
- Boards:
	- Desktop mainboards,
	- e.g. Milk-V
	- Embedded/Arduino size:
	- e.g. HiFize, ESP32-C5
- OS support:
	- Debian, FreeRTOS versions

>[!Example] LowRisc Ibex core
>
>- Open source hardware 32 bit RISC-V implemnetation
>- Managed by LowRISC in Cambridge, UK
>- Written in SystemVerilog
>
>**Small and Efficient**
>
>- 2 stage pipeline
>- Harvard architecture
>- 32 user registers (as per RISC-V spec)
>- control/status registers (CSRs)
>- Interrupts
>  
>**Configurable at build time**
>
>- RV32IMC, RV32E, bit-manipulation (B)
>- operational writeback pipeline stage
>- Single-cycle or multi-cycle multiplier
>- I-cache, branch target ALU, debug triggers
>  
>**Security-Oriented**
>
>- Machine and User modes
>- Physical memory protection (PMP)
>- ECC protected register file
>- Scrambled I-Cache
>- Used in openTitan silicon root of trust

>[!Example] BOOM Core
>- Berkley Out of Order Machine, RV64
>- Managed by Berkley University, California US
>- Open source Implementation
>- Written in chisel
>  
>  **Big, complex out of order processor**
>  
>  - 10 Stage pipeline
> 	Fetch, decode, register rename, dispatch, queues, register read, execute, memory, writeback, commit
>- Von Neumann architecture
>- With separate I and D cache
>- Instruction queues, dependancies
>- Dispatch to multiple ALUs, FPU's AGU's (address generation units)
>
>**Configurable at build time (Rocket Generator)**
>
>- Many RISC-V Extentions
>- Branch predictors
>- Number of registers, execution units, queues

