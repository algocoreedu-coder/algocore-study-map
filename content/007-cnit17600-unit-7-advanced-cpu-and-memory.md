# CNIT 17600 · Unit 7 — Advanced CPU & Memory

Review both parts of Lecture 07. Trace how processors overlap work, then use the memory and data-structure examples to follow addresses, bits, and pointer updates.

## Key Concepts

### 1. Pipeline timing and width

- The teaching datapath uses four one-cycle stages. `F` fetches the instruction, `D` decodes its operation and operands, `E` executes, and `W` completes the operation and records any result. The control unit coordinates transfers. The ALU gets operands from registers and can send a result back to them.
- The `front end` fetches and decodes instructions, with a buffer to queue work. The `back end` runs ready operations on suitable units, such as integer, floating-point, and load/store units. Independent operations can use separate units in the same cycle if their operands and resources are ready.
- `Latency` is the time for an individual instruction. `Batch throughput` is instructions completed divided by elapsed cycles, including fill and drain. In the ideal single-lane model, a full pipeline can finish one instruction per cycle, while each instruction still takes four cycles.
- With `n` independent instructions and no stalls, sequential execution takes `4n` cycles. A single lane takes `3 + n`. An ideal two-wide design takes `3 + ceil(n/2)` because each stage accepts up to two instructions per cycle. Convert cycles to time using the clock period.
- A `scalar` design can finish one instruction per cycle in the ideal model. A `superscalar` design can finish more than one. The lecture uses `subscalar` for a rate below one completion per cycle over the stated interval. Width describes capacity and the observed rate depends on supply, resources, and hazards.

![Front end and back end across pipeline stages, with scalar and superscalar timing examples.](../media/unit-07/pipeline-organization-throughput.png "Separate the time for one instruction from the rate at which completed instructions emerge.")

### 2. Dependencies and branch recovery

- A `data hazard` can occur when an instruction needs a result that an earlier instruction is still producing. In a read-after-write dependency, a consumer waits until it can read the producer's new value. Forwarding can bypass the register write when the result is ready, and scheduling can use otherwise idle slots for independent work.
- A `structural hazard` occurs when two operations compete for a resource with insufficient capacity. A `control hazard` occurs when the next instruction address is unresolved.
- A processor can wait for a branch, predict a path, or explore both paths when it has the resources. With a wrong prediction, it discards younger wrong-path work and redirects fetch to the resolved target. Only the correct path can retire. Some older ISAs define a delay-slot instruction that executes for either branch outcome.

![A predicted fall-through is replaced by the taken path after the branch resolves.](../media/unit-07/branch-mispredict-recovery.gif "Identify the instructions on the wrong path, then follow the redirect to the taken target.")

### 3. Multiprocessing and Flynn's taxonomy

- `Instruction-level parallelism` overlaps instructions within one core. `Thread-level parallelism` lets multiple cores run separate runnable threads. A shared-memory system can put several cores in one package or use multiple sockets. Private caches and different memory access times can coexist with a shared logical address space.
- In `primary–secondary multiprocessing`, a primary schedules and assigns work. Central control can simplify coordination and can become a bottleneck. Continued service after a primary failure requires a recovery design. `Symmetric multiprocessing (SMP)` uses eligible peer processors under the same scheduling rules. Shared memory, I/O, and locks can limit progress and require coordination.
- `Flynn's taxonomy` counts flows of control and operand streams. `SISD` has one instruction and one data stream. `SIMD` applies one instruction stream to multiple data streams. `MISD` uses multiple instruction streams for one data stream, as in the lecture's illustrative checks on the same samples. `MIMD` uses multiple instruction and multiple data streams.
- State the level being classified. A four-lane vector addition is SIMD at the operation level. A second core running a different task on separate data makes the system MIMD at the core level.

![SISD, SIMD, MISD, and MIMD are arranged by instruction and data streams.](../media/unit-07/flynn-taxonomy.png "Choose the scope of the classification first, then count instruction streams and data streams.")

![Instruction-level and thread-level parallelism, with primary-secondary and SMP arrangements.](../media/unit-07/ilp-tlp-and-smp.png "Identify work overlapping inside a core and work spread across cores.")

### 4. Address space and effective addresses

- Apply Binary 101's address-count rule to the wider models. For 32 address bits, byte addressing spans `4 GiB` and addressing four-byte words spans `16 GiB`. With 64-bit byte addresses, the theoretical span is `16 EiB`.
- An instruction field can specify a direct address or a displacement. In the teaching ISA, unsigned `1011₂` used directly selects `0x0B`. With base `0x1200`, the same field selects `0x1200 + 0x0B = 0x120B`.

![Address counts for wider models and direct versus displacement addressing examples.](../media/unit-07/address-space-effective-address.png "Calculate the effective address before using it to locate an operand.")

### 5. Memory technologies and transfers

- Use the DRAM and SRAM cell comparison from Unit 6. Here, compare how synchronous memory interfaces move data. `SDR SDRAM` transfers once per timing period. `DDR SDRAM` transfers on both data timing edges, as in the system memory families DDR4 and DDR5. `GDDR`, such as GDDR7 in the lecture, is designed for graphics bandwidth. Use the stated transfer rate and width to compute peak bandwidth.
- `Mask ROM` is fixed at manufacture. `EEPROM` is electrically programmable and commonly supports byte-level updates at its interface. `Flash` typically programs smaller units and erases larger blocks. `NVRAM` is the broader category of nonvolatile random-access memory. Compare the actual device and operation before assuming a write time. A small flash update can involve programming a page and later erasing a larger block.

![SDR, DDR, and GDDR transfers alongside ROM, EEPROM, flash, and NVRAM.](../media/unit-07/memory-transfer-and-nonvolatile-memory.png "Use the transfer rate and bus width to estimate bandwidth. Classify persistence separately.")

### 6. Memory cells and selection

- The `MAR` supplies the address. An enabled active-high decoder asserts one row select. In the two-bit example, `A1A0 = 10₂` selects `Y2`, where `Y2 = A1 ∧ ¬A0`.
- Each cell stores one bit. `Select = 1` and `Enable = 1` activate the cell in the teaching circuit. With `R/W = 0`, the write gate can store `D = 1` and change `Q` from `0` to `1`. With `R/W = 1`, a later read exposes the stored `Q = 1` to the MDR bit path.

### 7. Fixed-width bit operations and control flow

- A `logical shift` (`LSL` or `LSR`) discards an outgoing bit and fills the vacant position with zero. An `arithmetic right shift` (`ASR`) copies the original sign bit into the vacant high position in the two's-complement model. A `rotate` (`ROL` or `ROR`) wraps the outgoing bit to the opposite end. All retain the chosen width.
- In the four-bit shifter, each output has a multiplexer and all use control `S`. With `S = 0` the circuit shifts left, and with `S = 1` it shifts right. Follow the selected bit positions here. Unit 17 derives the output equations from gates.
- In the one-word instruction model, the sequential successor of `0x20` is `0x21`. A conditional branch at `0x20` sets PC to its target `0x30` when taken and to `0x21` otherwise. `CALL 0x40` from `0x20` saves return address `0x21` and sets PC to `0x40`. `RETURN` restores `0x21` to PC.

![Fixed-width shifts and rotations, with a multiplexer implementing one selectable shift.](../media/unit-07/shift-rotate-mux-shifter.png "Follow the bits that leave either end and identify the source of each replacement bit.")

### 8. Stacks, call frames, and queues

- A `stack` is last-in, first-out (`LIFO`). In the full descending model, `SP` points to the current top. `PUSH` decrements SP and then writes. `POP` reads the current top and then increments SP. Active membership follows SP.
- A `stack frame` may hold a call's saved registers and locals. Nested calls can create their own frames and release them in reverse order. The ISA, calling convention, and compiler determine which values are kept in registers or memory.
- A `queue` is first-in, first-out (`FIFO`). In the lecture's linear array, the head points to the next item to remove and the tail points to the next insertion slot. Enqueue writes at the tail and advances it. Dequeue reads at the head and advances it. The other entries stay in place.

![Branch targets, saved return addresses, and separate stack frames for nested calls.](../media/unit-07/control-flow-and-stack-frames.png "Follow the next instruction address at CALL, then identify what RETURN restores.")

## Class Example

### Count cycles and trace the dependent SUB

- Eight independent instructions take `32 cycles` sequentially, `11 cycles` with one pipeline lane, or `7 cycles` with an ideal two-wide pipeline. The eight-instruction case uses four pairs in the two-wide design. Each instruction still takes `4 cycles` from F through W.
- A four-instruction batch in one lane takes `7 cycles` and averages `4 ÷ 7 ≈ 0.57 instructions/cycle`. Once full, the ideal lane can sustain one completion per cycle with a continuing supply of independent instructions.
- With no forwarding, `ADD R1, R2, R3` executes in cycle 3 and commits R1 at the end of cycle 4. `SUB R4, R1, R5` samples operands at the start of Execute, so it waits in cycle 4 and executes in cycle 5. A suitable bypass can supply the new R1 when the producer's result is ready.
- If a branch predicts fall-through and resolves as taken, the front end squashes the younger fall-through instructions and resumes fetch at the target.

![Ideal four-stage timelines for eight independent instructions on a one-lane and a two-wide pipeline.](../media/unit-07/pipeline-one-lane-versus-two-wide.gif "Count the fill and drain cycles in both timelines. Compare throughput with the latency of one instruction.")

![The dependent SUB waits for ADD to produce R1, with a second trace using bypass.](../media/unit-07/raw-dependent-sub.gif "Locate when ADD produces R1 and when SUB needs it. That timing explains the stall.")

### Classify the operation and the system

- A vector ADD of `[2, 4, 6, 8]` and `[1, 3, 5, 7]` produces `[3, 7, 11, 15]`. One decoded ADD controls four data lanes, so the operation is SIMD. If another core runs an independent filter on a separate data stream, the two-core system is MIMD at that level.

### Check DDR bandwidth and select a row

- At `800 MHz`, DDR gives `1,600 MT/s`. A `64-bit` interface transfers eight bytes at a time, yielding a theoretical peak of `12.8 GB/s` using decimal units. Real throughput depends on the system and workload.
- Put `10₂` into MAR. The decoder selects row 2, so READ copies `0xA6` to MDR. With the same MAR and `MDR = 0x2D`, WRITE changes row 2 to `0x2D`. The address path stays the same and the data direction reverses.

![MAR selects row 2. The read transfers 0xA6 out and the write transfers 0x2D in.](../media/unit-07/decoder-row-read-write.gif "Hold the selected row fixed while comparing the direction of data through MDR.")

### Compare shifts, rotates, and mux outputs

- For eight-bit `10110001`, one-bit LSL gives `01100010`, LSR gives `01011000`, ASR gives `11011000`, ROL gives `01100011`, and ROR gives `11011000`. ASR and ROR happen to match for that input. With `10010110`, ASR gives `11001011` and ROR gives `01001011` because the old sign bit and the wrapped low bit differ.
- For the four-bit mux shifter with input `1011`, `S = 0` selects `[X2, X1, X0, 0]` and gives `0110`. `S = 1` selects `[0, X3, X2, X1]` and gives `0101`.

### Follow stack and queue pointers

- Start with `SP = 54` and top value `555`. Pushing `323` sets `SP = 53` and `M[53] = 323`. Popping returns `323` and restores `SP = 54`, so `555` is the top again. The old bits at 53 are outside the active stack.
- The queue starts with A, B, C at addresses 101–103, `H = 101`, and `T = 104`. Enqueue places D at 104 and sets `T = 105`. Dequeue returns A and sets `H = 102`, leaving B, C, D in order with T still 105.

![Push and pop update SP. Enqueue and dequeue update the tail and head of the illustrated queue.](../media/unit-07/stack-and-queue-pointers.gif "Track which pointer moves and which item is returned in each operation.")

## Common Mistakes

### Compare pipeline measurements at the same scope

- Count the start-up stages and the final completions for a finite batch. For a two-wide pipeline, round the group count up and state the no-stall assumptions. Check the clock period before comparing elapsed time across designs.
- Track when an operand becomes usable. A register written at the end of a cycle is available at the next cycle's start in the no-forwarding example. Check the branch's resolved path before counting speculative instructions as completed work.
- Name the scope in Flynn's taxonomy. One vector operation may be SIMD inside a system that is MIMD across cores. Extra cores can increase demand on an already busy memory interface.

### Keep address, data, and transfer units distinct

- An address identifies a location, and the location supplies a stored value. Capacity depends on the bytes per location. Use the specified offset interpretation when calculating an effective address.
- Keep clock frequency in MHz, data rate in MT/s, and bandwidth in bytes per second. For a memory update, check the device's programming and erase units.

### Trace the selected bit or pointer

- Check the fill source for a shift and the wrapped bit for a rotate. Track the old bit positions before applying a mux expression. Keep the width given in the exercise.
- State the stack and queue pointer conventions before updating them. POP returns the old top, and dequeue returns the old head. Bytes left in freed slots are outside the logical collection.
