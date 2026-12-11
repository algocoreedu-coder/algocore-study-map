# CNIT 17600 · Unit 6 — CPU & Memory

Review memory basics and CPU fundamentals from both parts of Lecture 06. Follow the paths that instructions and data take, then use the worked program to connect registers, memory requests, cache behavior, and CPU time.

## Key Concepts

### 1. CPU and memory hierarchy

- The `CPU` executes instructions. `Registers` hold active operands, addresses, instructions, and processor state. A `cache` holds copies of selected memory lines near execution. `Main memory` holds working instructions and data for active programs.
- A typical hierarchy runs from registers through L1, L2, optional L3, DRAM, SSD, HDD, and archival media. Layers nearer execution typically have lower access latency, less capacity, and higher cost per bit. Exact characteristics vary by system.
- For the archive end of the hierarchy, use Unit 11's distinction between human-mounted offline media and automated tertiary storage. Here, follow the data through the layers closest to execution.
- A saved file such as `readings.dat` is on persistent storage. The program works with the data the system makes available in RAM. A memory read can bring a line into cache and supply a value to a register. Saving a working result is a separate operation.
- `DRAM` stores charge and needs periodic refresh. Its density and cost make it common for main memory. `SRAM` holds its state while powered without periodic refresh and commonly serves low-latency caches. Both are volatile.

![A memory hierarchy places registers and caches above DRAM and persistent storage. Separate panels trace data from readings.dat to a register and compare DRAM with SRAM.](../media/unit-06/memory-hierarchy.jpg "Follow the saved file from the SSD to working memory, cache, and a register. A save is a separate operation back to persistent storage.")

### 2. Stored-program organizations

- A `stored-program computer` keeps encoded instructions in memory for the CPU to fetch. Loading a different instruction sequence changes the task the CPU performs. Data supplies the values those instructions operate on.
- In the classic `von Neumann` model, instructions and data share memory and an access path. Ready instruction fetches and data requests can compete for a single-transfer path.
- In `strict Harvard`, instructions and data occupy separate memories and address spaces, with independent paths. The same numerical address can select one instruction location and a different data location. Ready requests can overlap when both paths are available.
- In the `modified Harvard` example, separate L1 instruction and data caches, `L1I` and `L1D`, serve one address space. Their paths can join at a shared lower cache or main memory.
- The `memory wall` describes how memory latency and bandwidth can limit CPU progress. A shared-path bottleneck is competition for a specific resource. An operand access may also depend on information obtained during instruction fetch and decode.

### 3. Cache lines and locality

- A `cache line` holds an aligned group of adjacent memory locations. A `hit` finds the requested line at the level being checked. On a miss, the request can go to L2, optional L3, or DRAM. A lower-level hit can fill L1 in the teaching model. The requested value is selected by its offset within the line.
- `Temporal locality` is reuse of a recent address. `Spatial locality` is access to nearby addresses, including a sequential walk. A demand fill brings in the requested line. A prefetch requests a line ahead of its expected use.
- L1 is usually the first lookup and has the lowest cache latency. L2 is often larger. L3 is optional and often shared. Cache size, ownership, and the levels that receive a line on a fill depend on the design.
- With `inclusive` caching, the designated lower level holds every line in the upper level. With `exclusive` caching, the two levels have disjoint sets of lines. `NINE` means non-inclusive and non-exclusive, allowing both shared and level-specific lines.

![An aligned four-word line contains 0x21 at offset 1. The diagram also shows lookup order, demand fill, prefetch, and inclusive, exclusive, and NINE relationships.](../media/unit-06/cache-lines-locality-and-inclusion.jpg "Use the requested address to find its line and offset. For each inclusion policy, compare the example sets of lines in the two cache levels.")

- `Hit rate` is hits divided by lookups for a specified trace. In the serial one-cache model, `mean access time = lookup time + miss rate × additional miss penalty`. Every access pays the lookup time. The miss penalty is the extra time after that lookup.

### 4. CPU organization and memory transfers

- A physical `package` can contain several cores. Each core can provide one or more hardware contexts. The OS schedules software threads onto `logical processors`. In the lecture example, two cores with two contexts each expose four logical processors, with contexts on the same core sharing execution resources.
- The `control unit` fetches and decodes instructions and directs operations. The `ALU` performs integer arithmetic and bitwise logic. The `FPU` operates on floating-point values. The ISA defines which operations set flags. The `MMU` translates addresses and checks access, and interfaces connect the CPU to memory and I/O.

![Two physical cores expose four logical processors in the illustrated package. A second panel labels the control unit, ALU, FPU, registers, MMU, and interfaces to memory and I/O.](../media/unit-06/cpu-organization.jpg "Count the logical processors available to the operating system. Then locate the execution resources that the hardware contexts within each core share.")

- At the start of fetch, the `PC` holds the instruction address. The `IR` or `CIR` holds the current instruction. The `MAR` holds the address for an active memory access. The `MDR` or `MBR` holds the value transferred to or from memory. In the teaching CPU, the `ACC` is an implicit operand or result for some instructions. General-purpose registers can hold operands, addresses, or intermediate results. Register widths are measured in bits and depend on the architecture.
- With `n` address bits, the simple model can address up to `2^n` locations, numbered from `0` through `2^n − 1`. Capacity equals location count times bytes per location. Six address bits give 64 locations, holding `64 B` when byte-addressed or `256 B` when each addressed word contains four bytes.
- For `READ`, place the address in MAR, select the location through the decoder, and copy its value to MDR. For `WRITE`, put the destination address in MAR and the value in MDR. The WRITE operation transfers that value to the selected memory location.

![A six-bit address selects one of 64 memory locations. The READ moves 9 from address 0x11 to MDR. The WRITE moves 15 from MDR to address 0x12.](../media/unit-06/memory-read-and-write.gif "Follow the address from MAR to the decoder. Compare the direction of the value transfer through MDR in READ and WRITE.")

### 5. Fetch, decode, execute, and write-back

- In this one-instruction-at-a-time model, `fetch` copies the instruction at PC into IR via MAR and MDR. `Decode` interprets the opcode and operand forms. `Execute` reads operands, computes a pending result, or prepares a store. `Write-back` applies the result and sets the PC for the next fetch in this model.
- The `opcode` identifies the operation. A direct address such as `0x11` in `LOAD 0x11` selects a memory location. `R3` selects register contents, `#6` supplies a literal, and `[R2 + 0x01]` forms an address one addressable unit beyond the address in R2.
- After a sequential instruction in the word-addressed model, PC advances to the next instruction address. A taken branch sets PC to the target. Actual processor designs can update these registers at different points in execution.

![A register table distinguishes PC, IR, MAR, MDR, ACC, and general-purpose registers. Operand examples show a direct address, literal, register, and computed address.](../media/unit-06/registers-and-operands.jpg "In LOAD 0x11, trace the address into MAR and the value 9 into MDR. In the separate branch example, compare the target and fall-through addresses.")

- Count logical memory requests by purpose. An instruction fetch, an operand read, and a result write are distinct events. Cache hits can serve requests near the core, and cache policies affect the traffic that reaches DRAM.

### 6. Instruction sets and CPU time

- An `ISA` defines the software-visible instruction encodings, registers, addressing, and effects. A `microarchitecture` implements that contract. Two CPUs can run the same machine code if both support its required ISA features. Changing cache size is an implementation example. Adding a software-visible opcode changes the ISA.
- `RISC` designs tend toward regular encodings and an explicit load/store model. Regular formats help decode instruction boundaries and fields. `CISC` traditions offer richer instruction forms, and some operations can use a memory operand directly. Richer operations can shorten a sequence, and supporting more forms adds design work. More registers can reduce memory traffic.
- Teaching examples include x86-64 and IBM z/Architecture in the CISC tradition, and Arm A64 and RISC-V in the RISC tradition. A64 is the instruction set in Arm's AArch64 execution state. RISC-V specifies base ISAs such as `RV32I` and `RV64I` along with named extensions. Use the actual processor and workload to judge runtime.

![A diagram shows one instruction set implemented by two microarchitectures. Adjacent panels compare RISC and CISC traditions and illustrate memory-operand and load/store forms.](../media/unit-06/instruction-sets-isa-risc-cisc.jpg "Compare a change in cache size with a change in the available opcodes. Then trace how both illustrative instruction sequences update M[X] from 9 to 15.")

- `CPU time = executed instruction count × average CPI ÷ clock rate`. Multiply instruction count by average cycles per instruction to obtain total cycles. Divide by cycles per second to obtain time. Compare the same task on each implementation.

## Class Example

### Compare instruction and data paths

- Suppose an instruction fetch and a data access are both ready. A classic von Neumann model with one transfer per slot requires two slots. A strict Harvard model with two available independent paths can serve both in one slot. With split L1 caches, two L1 hits can overlap, while two misses can compete for a shared downstream path.

![Instruction and data requests take two slots on the illustrated shared von Neumann path. They can take one slot on two available Harvard paths or on two hits in split L1 caches.](../media/unit-06/instruction-and-data-paths.gif "Compare the paths for two L1 hits and two L1 misses. On a miss, the split paths can meet at a shared lower level.")

### Trace cache reads and access time

- The word-addressed model uses four-word lines. Word `0x21` is at offset 1 in the aligned line `0x20–0x23` and holds `6`. A demand fill copies that line and returns the selected word. An L2 hit can provide the line after an L1D miss.
- Start with an empty L1D that holds both lines, with demand fills, no prefetch, and no eviction. The reads `0x21, 0x22, 0x21, 0x25` give `miss, hit, hit, miss`. The second read uses a nearby word, the third reuses the first address, and the fourth fills the line `0x24–0x27`. The hit rate is `2 ÷ 4 = 50%`.

![Four L1D lookups at 0x21, 0x22, 0x21, and 0x25 result in miss, hit, hit, miss, giving a 50 percent hit rate.](../media/unit-06/cache-read-trace.gif "Watch the two L2 responses fill whole four-word lines. Compare the neighboring-word hit at 0x22 with the repeated-address hit at 0x21.")

- In the separate timing example, a lookup takes `2 ns`, a miss adds `24 ns`, and the miss rate is `25%`. Mean access time is `2 + 0.25 × 24 = 8 ns`. A miss takes `26 ns` in total in this example.

![In a separate timing example, three hits take 2 ns each and one miss takes 26 ns, for a mean of 8 ns across four accesses.](../media/unit-06/mean-access-time.gif "Count the 2 ns lookup on every access. The 24 ns miss penalty is added only on the miss in this example.")

### Trace A = B + 6

- Start with `PC = 0x01`, `ACC = 0`, `M[0x11] = 9` for B, `M[0x12] = 0` for A, and `M[0x21] = 6`. Each instruction or data word occupies one addressed location.
- Fetch sets `MAR = 0x01`, reads `LOAD 0x11` into MDR, and copies the instruction to IR. Execute then reads B through `MAR = 0x11` and `MDR = 9`. Write-back sets `ACC = 9` and `PC = 0x02`.
- At `0x02`, fetch `ADD 0x21`. Execute reads `6` through MDR and the ALU produces a pending 15. Write-back sets `ACC = 15` and `PC = 0x03`.
- At `0x03`, fetch `STORE 0x12`. Execute sets `MAR = 0x12` and copies `15` from ACC to MDR. Write-back sets `M[0x12] = 15` and `PC = 0x04`. The trace has three fetch reads, two operand reads, and one logical write.

![LOAD reads 9, ADD reads and adds 6, and STORE writes 15 to address 0x12. The teaching model counts three fetch reads, two operand reads, and one logical write.](../media/unit-06/trace-a-equals-b-plus-6.gif "Track PC, MAR, MDR, and ACC through each instruction. At the end, check the value at 0x12 and count the three kinds of memory requests.")

### Compare CPU time for the same task

- The lecture's illustrative memory-operand operation `ADD [X], #6` and the equivalent load/add/store sequence each change `M[X]` from 9 to 15. The instruction counts differ, so calculate CPU time using the executed count, CPI, and clock rate together.
- At `2 GHz`, one cycle is `0.5 ns`. P uses `120 × 2.5 = 300` cycles and takes `150 ns`. Q uses `180 × 1.2 = 216` cycles and takes `108 ns`. Q completes this task sooner because it needs fewer total cycles at the same rate.

![At 2 GHz, implementation P uses 300 cycles and finishes in 150 ns. Implementation Q uses 216 cycles and finishes in 108 ns.](../media/unit-06/cpu-time-and-total-cycles.jpg "Compute total cycles from the executed instruction count and average CPI. Use the clock rate to compare time for the same task.")

## Common Mistakes

### Separate storage, cache, and active values

- Both DRAM and SRAM lose contents when power is removed. A value in a register or RAM becomes part of a saved file through a save operation. Classify tertiary and offline storage by how the medium becomes available.
- Align the line before counting hits. A miss can fill neighboring words for later accesses. Use the stated cache starting state and count the cache lookup even on a miss in the serial timing model.

### Track addresses and transferred values

- Keep MAR's address separate from MDR's value. In `LOAD 0x11`, `0x11` selects the location containing 9. The `#6` notation instead supplies a literal operand. Interpret addressable capacity using the number of bytes per addressed unit.
- Check when the model updates PC and applies a result. In the separate branch example at `0x03`, the target is `0x08` when taken and the fall-through address is `0x04`. Count logical CPU requests separately from the resulting physical memory transfers.

### Check the actual limits on performance

- Split cache paths can still share lower levels, and an operand request can depend on decoding an instruction. Logical processors within one core can share execution resources.
- Compare the same workload using total cycles and clock rate. Count executed instructions rather than source lines, and use CPI for that execution. A design label alone gives too little information to establish CPU time.
