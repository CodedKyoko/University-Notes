An embedded system is a computer *embedded* in a larger physical device (e.g. washing or vending machine).
- Computing is not the main focus of the device
- Application spesific
- Complexity hidden from user
- Design typically lead by engineers, not Computer Scientists

>[!Example] Examples
>A car is a common example of a device with embedded systems.
>Arduino's are a common example of a system that is designed to be embedded.
>
>Average home has 40-50 embedded proccessors
>Average car has 5-100 embedded proccessors
>
>98% of Worldwide processors are embdedded.

>[!Note] Design
>Optimise everything for **one application**
>- Only use hardware needed for the application
>- single bare metal program - no operating system
>- hard real time - guarantee when things will happen
>- reliability - formal certification
>- physical size
>- minimise power consumption
>- minimise cost

## Components

### Sensors

Capture physical/ chemical analogue quantitys
Convert to analogue electrical quantity (and then digital)

ie. switch, acceleromater, photosensetive diode, magnetomoter.

### Actuators

Actuate: "To put into *act*ion or motion"

E.g. Radio emitter, indicator lights, speakers, motors etc.

### Micro-controllers

A chip with enough additional components (such as memory and I/O) to run a single task without need of additional chips

MCU's are small, Low power, simple and such reliable, Low cost, low energy consumption (long battery life) (Often only Integer ALU)

MCU's are often Harvard Architecture (separate program and data memory).

MCU's contain counters, timers and watchdog timers.

## Analogue-Digital Conversion

- Most real world signals arrive as analogue voltages
	  (E.g. audio, radar, radio, touch, chemical)
- Converters are neccessary for digital logic to procces them.

Data rate = resolution * frequency = bits/word * words/ sec = bits/ sec

Nyquis rate: highest represented frequency = sampling frequency / 2
Common audio frequencies: 44.1 kHz(CD); 48kHz
Common audio resolutions:
8-bit(speech); 16-bit (65,536 levels; CD), 24-bit, 32-bit(studio edits).

## Arduino

Most well known embedded device

### Arduino Uno

- Open source hardware
- Based on Atmel AVR family micro controller, ATmega328:
	- 8-bit RISC, ~20MHz, 2-5V
	- I2C but, "stackable" sheilds
	- USB / FTDI bus to upload code
	- analogue and digital I/O ports
	- no OS
- Makes I/O easy
- Feels a bit like old times <3

### ATMega328

- No external memory or bus
- 32 user registers, 1kiB EEPROM, 2kiB SRAM, 32kiB flash
- 8 status bits, indirect addressing, stack
- I/O goes straight to chip. Onboard A/D conversion

### Ruggedino - Hardened Arduino

- More accurate clock
- Temperatures -10C-85C
- Protective cases - dust water
- Power surges
- Power variability tolerance
- Hardened for CompScis to break

### Arduino Pro Micro

- Smaller form factor
- Cheaper
- 8-bit, 16MHz
- 2.5kiB SRAM, 32kiB flash
- Cost ~5USD

## Embedded Communications

### Serial Port

- An ancient / classic form of point to point communication between 2 devices
- Core: 2 Wires (RX, TX), high/low voltages over time
	- Historically: up to ~20 optional control wires
- Various communication protocols - must agree
	- speed (75 - 115200b/s. Often 9600b/s)
	- data bits per charachters (usually 1 byte = 1 char)
	- parity (errror correction)
	- stop bits (char end syncs)
- Virtual serial ports
	- USB; Zigbee

### I${}^2{}$C Bus

- Inter-Integrated Circuit Bus
	- I.e. for connection 2 chips together
	- Very common in robotic gadgets, e.g. Razor IMU
	- Owned/ Licensed by NXP (formerly Phillips)
- Architectures
	- Just 2 wires; data + clock
	- 5V or 3.3V 100kb/s-3Mb/s modes
	- Multi-Manager, multi-worker, 7-bit licensed device addresses
	- Manager: generate clock, initiate comms
	- Worker: replies to manager
	- Basic message collision avoidance: only talk if the bus is free

### Practical I${}^2{}$C

- FTDI chip: (Future technologies Devices Internation LTD)
	- Standard way to access I${}^2{}$C from user code, e.g. robots
	- Run serial port over USB into FTDI, Converts to I${}^2{}$C
	- No extra device drivers needed - behaves as a serial port 
	- (3USD on Ebay)

### Controller Area Network (CAN) Bus

- A vehicle bus is a specialised internal communication network that interconnects components inside a vehicle 
	- e.g. automobile, train, ship, aircraft, robot
- CAN is a true serial bus
	- One public serial channel shared by all devices
- No standard Connectors as not for consumers
	- Usually just 4 internal wires 
	- Different voltages like USB

## Embedded Alternatives

### AVR without Arduino

1. Typically Arduino is great for prototyping
2. Then breadboard an AVR circuit
3. Then design a PCB
4. Upload it for fabrication (made like silkscreen t-shirts, then robotics perform Pick and Place)
5. Arrives in the Post
6. Sell on E-Bay
7. Grofit

### ESP32-S3

- Made by Espressif
- Cheaper, More powerful
- 32-bit Xtensa Instruction Set
- Compatible with Arduino software

### PIC's

- "PIC" Brand name of microchip technologies corporation USA (originally Peripheral Interface Controller)
- Large series of micro-controllers of different capabilities
- Used in many real products, similar to Atmel AVR

### Digital Signal Processors

- DSP's are specialised processor architectures for handling real-time signals:
	- Signal: Sequence of continuous valued data
	- e.g. guitar audio effects boxes, media players (codecs), radio comms, radar
- Typical Features:
	- Harvard architecutre
	- fixed point arithmetic 
	- Many extra ALU instructions for common DSP operations
		- Convolution, Fourier Transform, ARMA Filters, Ring buffering
- Long pipelines of multiple ALU operations, little branching, branchless loops

### Infineon TriCore/Aurix

- Popular in automotive ECUs (electronic control unit)
- Developed to automotive safety standards
- TriCore CPU architecture
	- 32-bit, RISC
	- some DSP features
- Aurix MCU's add e.g.:
	- 1MB program ROM
	- 96kB config ROM

### Raspberry Pi Zero

- System-On-Chip: Broadcom BCM2835
	- ARM11 (single core)
		- 32-bit RISC, ARMv6, ~1GHz
	- GPU, 1/2Gb RAM, USB, HDMI
- Costs 5USD!
- Arguably more "smart" than "embedded" - can run an OS

### Industrial Control

- Factory enviroments
- Must be
	- Almost indestructable
	- utterly reliably
	- simple as possible
- PLC Standards (1970s)

### Ladder Logic

- Used in Programmable Logic Controllers (PLC)
- Very Simple
	- even engineers can program it
	- transparent
	- verifiable
- Set of 
	- inputs
	- IF-THEN rules
	- outputs
- Hardware relay implementation

### Programmable Logic Arrays (PLA)

- Standardised, mass producible logic array
- Initially everything connected to everything else
- Customer blows fuses (once only) at selected points to produce the circuit they want
- e.g. Acorn's custom BBC micro ROM's - cheaper than doing own masks

### Field Programmable Gate Arrays (FPGA)

- Evolution of PLA
- Simple repeated blocks containing a few gates each, standard compute components
- Potential to connect everything to everything via interconnects
- Interconnect states as firmware - reprogrammable/reusable
- Lots of use in retro gaming, to "emulate" hardware

- 2 Main manufactures (XILINX + Altera (now owned by Intel) )
- Used for:
	- Embedded Devices
	- Prototyping ASICs before fabrication
- You can burn logisim designs onto FPGAs

