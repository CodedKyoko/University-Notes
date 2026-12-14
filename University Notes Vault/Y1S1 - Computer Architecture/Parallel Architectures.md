>[!Note]
>For a long time it was belief that Computers where inherently Serial, Programs are written as a *series* of instructions.
>However, since the mid 2000's we've had to take Parallel Architectures more seriously, as our ability to improve clock frequencies level off.

# CPU

## SIMD

Single Instruction, Multiple Data

Take one instruction, and perform it upon multi peices of data.

- Use normal registers as sets of smaller chunks.
- Represent multiple related data items at once;
	- E.g. 64 bits = 4 * 16 bit numbers.
	- or 64 bits = 8 * 8 bit numbers.
- Operate on these with special instructions
	- E..g. ALU on each chunk
- Appeared in Cray supercomputers, 1960s

>[!Example] Today;
>Complex CISC SIMD Instrutions and dedicated registers such as;
>- MMX (MultiMedia eXtensions)
>- SSE (Steaming SIMD Extentions)
>  
>Moved from supercomputers to consumer PCs
>- 3D/4D Vectors especially useful for games, physics and graphics

>[!Example] Vectors
>- Add specialised very long (>word length) vector registers in CPU
>	- Load them up with data; via multiple load instructions to chunks, or special instructions to automate multiple loads.
>- Special instructions and ALU hardware to run SIMD instructions on them all
>- e.g. found in Intel/AMD Extensions. e.g. AXV256
>- And dedicated vector proccesing units
>	- e.g. NEC SX-Aurora TSUBASA, 16kibi-bit registers (eg. as 1024*16-bit)

## MIMD

Multiple Instruction, Multiple Data

### Shared Memory

>[!Example] Very Long Instructions Words (VLIW)
>- Multiple instructions in multiple data all in a single word (MIMD)
>	- e.g. single assembly instruction ADDABCFPMDEFINCGSFTH:
>		- "Integer add register  A to B, store result in C
>		  and floating point multiply D and E, Store in F
>		  and increment register G
>		  and bit-shift register H"
>		- All in a single instruction!!
>		- E,g, this might be a common part of a video codec computation

>[!Example] Multi-core CPU's
>- Old Days:
>	- Multiple chips containing CPU's (co-processors)
>- Today: All on one chip
>- Memory sharing
>	- All CPU cores see same address space
>- Cache coherency
>	- Some cache levels shared
>	- Others not
>	- Tricky to get writes right
>		  e.g. L1 Caches must notify each other on changes and refresh

>[!Example] Non Uniform Memory Access (NUMA) 
>NUMA Architectures
>- Single address space shared by processors
>- but access times differ according to processors and address
>	- unlike RAM - Random access means equal access times
>- e.g. processors in different boxes connected by bus hierarchies
>- must design programs around these times.
>
>In High Performance Computing (HPC/ Supercomputers)
>- Often implemented via RDMA:
>	- Remote Direct Memory Access
>	- I/O Based network + software
>	- Presents RAM-like interface
>
>>[!Example] LineShine
>>- Worlds most powerful public Super Computer in 2026 (TOP500)
>>- Location: National Supercomputing Centre, Shenzhen, China
>>- 13.3 Million LX2 CPUs, 1.55GHz (no GPUs)
>>- 2.2 exaFLOP/second performance (LINPACK). "exascale"
>>- 11.8PB RAM, in single shared 64-bit address space (DDR+HBM)
>>- 650PB secondary storage
>>- LingQI NUMA Interconnect, 1.6Tb/s
>>>[!Note] Used for...?
>>>HPC Weather and climate modelling (amongst other physical modelling tasks)
>>>- Discretize the domain, e.g. cells every 10km, 1 hour
>>>- Each cell has e.g. temperature, pressure, humidity, cloud, wind, rain
>>>- Neighbouring cells interact,
>>>- so are computationally connected.

### Distributed Memory

>[!Example] Cluster Architectures
>"Beowolf" Cluster;
>- Group of commodity PC's
>- No shared memory
>- Linked via ethernet
>- One manager node
>	- SSH in from outside
>- Other nods are workers
>- Run one program
>- Manager calls to workers to do parallel work
>- Heavy comms between manager an workers.

>[!Example] Grid Architectures
>- 100's of maintained individual PC's
>- Managers + Workers
>- No shared memory, little communication between nodes
>- Fast local network
>- Shared networked discs
>- Good for data science

>[!Example] Cloud Architectures
>
>>[!Example] Federated
>>- Like grids, but much weaker organisation.
>>- Original concept was for many people and organisations to pool resources.
>>	- Lots of consumer grade computers working together.
>>	- but not identical, maybe in different locations, unreliable and untrusted.
>>	- No shared memory, little communication between nodes.
>>	- Connected via the public internet
>>- Example Applications:
>>	- SETI@Home - Search for extra-terrestrial radio signals.
>>	- Bitcoin - virtual currency and trusted ledger
>>	- Matrix - Federated communication app
>>	- Torrents - For.. Downloading Linux ISOs...
>>- Unlike grids, programmers must consider:
>>	- Sending out multiple copies of jobs in case of computer failure
>>	- Checking for cheating, e.g. comparing results from multiple copies of jobs or proof-of-works
>>	- Motivating computers (owners) to participate - social benefit, fun, cash.
>
>>[!Example] Centralised
>>Nowadays most reliable clouds are provided like grids by big company compute centres, e.g. AWS, Google cloud, MS Azure.

# GPU

The GPU was first designed as a SIMD computer;

- Complex IO Module, 
	- PCIe bus connection to northbridge / PCH
	- Read and execute complex commands stored to its addresses
		- Drawing: Sent by Vulkan/ OpenGl/ DirectX libraries
		- Programs: Machine code programs compiled from e..g OpenCL, CUDA, PyTorch
- These are Church-complete computers themsleves
	- SIMD on a massive scale, e.g. 20,000 cores
	- Easy scalability via Moores law for density
- Can be present on
	- PCIe plug in video card (AMD Radeon 9070XT)
	- Chip on Mainboard (Nvidia 9400)
	- Sharing CPU Silicon (e.g. Apple M1)

## SIMD

Single Instruction, Multiple Data <- This time for the GPU

>[!Warning] Old Name: Graphics Processing Unit
>I/O Module (The GPU) accept primitive shape descriptions to to render e.g. 3D triangles internally, per pixel shader compilation based on this set of shapes, Then allowes the users own shader programs to customise the rendering.

>[!Example] New Name: General Parallel Unit
>Per pixel image processing
>- Graphics Shaders
>- Machine Vision
>
>General Parallel Proccesing
>- Physics Simulation
>- Neural Networks (AI/ LLM's)

>[!Example] Khronos Standard Terminology
>One **Host** (e.g. your PC)
>- May have multiple **computer devices** (e.g. PCIe GPUs)
>	- Made of mulitple **compute units**.
>		- Containing multiple **processing elements**
>		- and maybe some shared registers and caches.
>
>- A **Kernel** is a usually small, program of instructions run in SIMD
>	- E.g. per pixel graphics shader; per-neuron machine learning update
>- A work group is a group of parallel kernel executions (**work items**, aka threads)

>[!Example] GPU Tensor Cores
>
>- Common use of GPU is matrix multiplication (matmul)
>- Conventional GPU SIMD runs ${}N^2{}$ tasks, each O(N)
>	- Software libraries implement this or faster algos
>	  2026-11-24: Ai Proof that matmul is ${}O\left( n^{\frac{9}{4}} \right){}$
>- Large matmuls can be written recursively
>	- as matmuls of their submatrices
>	- software libraries can distribute this over CUs
>	- Bottleneck became inter0CU comms
>- GPU tensor cores
>	- Specialise - remove non matmul components
>	- add dedicated digital logic to optimise matmul comms
>	- called with dedicated instructions

## SPMD

Single Program, Multiple Data

- Early GPU's where purely SIMD - Instructions run in Lockstep
- Masking is a simple way to give the appearance of branching SIMD

>[!Example] GPU Branching
>
> - Via Masking;
> 	- Compare instruction set flags (predicates)
> 	- Mask some instructions as conditional (predicate guards)
> 	- Treat as NOPs if flag not raised
> 	- Retains SIMD lockstep
> 
> - Modern GPU's extend to SPMD, allowing branches!
> 	- Split workgroups into **subgroup's** on branching (aka, waves, warps, wavefronts)
> 	- Run different sungroups on different CU's in parallel, each in SIMD lockstep
> 	- Or.. On a different CU, in series
> 	- Programs can fragment if too much nested branching, try to avoid this.

## Scaling

>[!Warning] GPU Connectivity - PCIe
>
>- Before 2016, linking GPUs together had to be done via PCIe
>- Most basic form of communication was to pass data via the system bus and CPU
>	- This is slow
>- PCIe provides features which can be used to speed up:
>	- While PCI was a bus PCIe is a switched network
>	- PCIe controllers can be perform DMA within PCIe
>	- Used from 2010 by Nvidia (Fermi Architecture)
>	- And from 2013 as RMDA with other video devices (video input, network cards)

>[!Example] GPU Scale Up
>
>GPU scale up networks are direct GPU-GPU interconnects which completely bypasses standard PC I/O infrastructure.
>
>e.g. NVidia NVLink
>- Not included in consumer GPU's - only in AI/ Data centre targeted products
>- NVLink 1.0 (2016, Pascal)
>	- GPU's have 4 Duplex 20GB/s ports
>	- Can connect directly to one another
>	- Max of 5 GPUs fully connected
>	- or 2 GPUs connected via all 4 ports
>- 2.0 (Volta) - 6 links
>- 3.0 (Ampere) - 12 links, add NVSwitch
>- 4.0 (Hopper) - 18 links
>  
>>[!Example] NVidia GB300 NVL72
>>- Filled 48U rack product, comprising:
>>	- 18 GB300 NVL72 Compute Trays (1U rack units) each containing
>>		- 4x B300 GPUs
>>			- 288GB each
>>			- GPU ports have 18 lanes each
>>		- 1 Grace CPU
>>		- 9 NVLink switch trays (1U rack) each containing 
>>			- 2x NVLink switch ASICs of 72 Ports
>>			- Power and Cooling Units
>>- 2x9x72 switch ports are used to swtich 18x4x18 = 1296 lanes of 72 GPUs
>>- Total GPU RAM 20TB
>>- Cost roughly 5 Million
>>- Used for AI

>[!Example] GPU Scale Out
>Add Fibre optic between Racks

# CPU-Less Digital Logic

Scrap programs, go to full digital logic

- Engineers never got hung up on serial programs in the first place
- They work with circuits in which every object is "alive"
- No CPUs or Instructions
- e.g. a guitar distortion digital processing circuit.

>[!Example] Neural Network Architectures
>Minos-2.
>No concept of a program, everything is a nueral proccessor.
>>[!Note] NPU's
>>Google Tensor Proccesing Units, 2026
>>- TPU 8T (AI Training):
>>	- 2016 GiB RAM
>>	- 12.6 PFLOPS
>>- TPU 8I (AI Inference)
>>	- 288 GiB RAM
>>	- 10.1 PFLOPS
>>
>>AMD Taalass HC1 (2026)
>>- Hardcoded AI models on the NPU's digital logic.



