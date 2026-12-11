# CNIT 17600 · Unit 9 — I/O

Trace an I/O operation from the device through its controller to the CPU or RAM. Identify how the driver addresses the controller, how it learns that an event needs service, and what moves the payload.

## Key Concepts

### 1. I/O paths, registers, and buffers

- The CPU runs `driver` code that configures and communicates with an `I/O controller`. The controller interprets requests, coordinates timing, and exchanges data or signals with the device. Input carries data toward the system. Output carries data or commands toward the device.
- A `command register` specifies the operation. A `status register` reports conditions such as ready, complete, or error. A `data register` provides an access point for the payload. A `buffer` holds data temporarily while the producer and consumer operate at different speeds.
- An I/O design specifies how to address the device and register, learn that service is needed, coordinate speeds and control signals, and carry the expected traffic. A buffer can absorb a short burst if it has free slots. It eventually fills when the producer keeps outpacing the consumer.

### 2. Interconnect tiers and register access

- Core links connect the CPU, main memory, and high-bandwidth devices. Peripheral links attach interfaces such as USB and SATA. A `bridge` or `hub` routes transactions between segments. Traffic from several devices can share an upstream link.
- In the legacy two-bridge design, the CPU reaches the `Northbridge` over the front-side bus. The Northbridge connects to main memory and to graphics through AGP or PCIe. A hub link connects it to the `Southbridge`, which serves interfaces such as USB, SATA, and PCI. An optional Super I/O controller can provide legacy ports over LPC.
- In the `Intel X299` example, DDR4 DIMMs use the Core X CPU's memory channels, and processor PCIe lanes connect directly to the CPU. USB, SATA, and chipset PCIe attach to the `platform controller hub (PCH)` and reach the CPU over `DMI 3.0`.
- `Memory-mapped I/O` assigns controller registers locations in the address space used by load and store instructions. For example, the driver can read `STATUS` at `device base + 0x04`. `Port-mapped I/O` uses a separate I/O address space and architecture-specific operations, such as `IN` on x86.

### 3. Programmed I/O and notification

- In `programmed I/O (PIO)`, CPU instructions move each unit of payload. In the lecture's byte-oriented input trace, the driver checks `STATUS`, reads a ready byte from `DATA`, and stores it in RAM.
- In a `busy-wait polling` loop, software repeatedly reads the ready bit while the device prepares data. This consumes CPU time. With `interrupt notification`, the driver enables an event and the CPU can run other work until an eligible interrupt request (`IRQ`) leads to service.
- Identify the notification method and the payload mover separately. An IRQ can notify the CPU that a byte is ready, then CPU instructions in the interrupt service routine (`ISR`) can copy the byte by PIO. A DMA-capable controller can also send an IRQ after moving a block.

### 4. Interrupt entry, service, and return

- An external `IRQ` comes asynchronously from a device or timer. A `synchronous exception` is tied to the current instruction, such as a fault caused by an illegal instruction. An explicit `system call` is a program's request for a kernel service, such as reading a file.
- In the lecture's precise-interrupt model, the CPU completes the current instruction and checks for eligible external IRQs at the boundary. A `mask` can block delivery. `Priority` ranks eligible requests. Interrupt entry saves the resume state, and the `ISR` handles the event. Return restores the interrupted `context`, including the resume PC and any saved registers the computation needs.
- In `vectored dispatch`, an interrupt vector or identifier selects a service entry. For a `shared IRQ`, a common handler can read candidate devices' pending status after entry to identify which ones need service. Ordinary polling starts when software initiates a status check on a known device.
- With `nesting` enabled, an eligible higher-priority IRQ can suspend an ISR. Its return restores the context it suspended. A `timer interrupt` gives the OS scheduler a chance to continue the current runnable task or switch to another by saving and restoring task context.

### 5. DMA setup, transfer, and completion

- In `direct memory access (DMA)`, the driver configures the operation with the source or device command, DMA address, transfer count, and direction. A DMA engine or DMA-capable controller issues the payload transactions between the device and RAM. The controller reports completion through status or an IRQ, and the driver checks the result.
- The device needs a valid, reachable mapping for the intended range. The transfer must stay within the authorized addresses and count. Arbitration or interconnect scheduling coordinates traffic when the CPU and other devices use shared resources.
- `Buffer ownership` determines when the CPU or device may access the buffer. For a device-to-RAM transfer, confirm success and check that the transfer moved the expected amount of data when applicable. Follow the platform's synchronization or unmapping rules before software consumes the data. These rules include cache handling where required.
- DMA reduces the CPU's per-unit copying work. Setup and completion still require software, and the transfer still uses the memory path. Compare transfer size, setup cost, and interconnect traffic when reasoning about elapsed time.

## Class Example

### Follow an eight-sample input burst

- With eight free slots, the controller can queue eight samples while the CPU is busy. After three reads, five slots remain occupied and three are free. The driver reads the documented ready bit in `STATUS` before taking the next sample from `DATA`.
- On the X299 board, a USB measurement device reaches the CPU through the PCH and `DMI 3.0`. A processor-attached PCIe card uses the CPU's own PCIe lanes. Identify where the device attaches before tracing the route.

### Trace an IRQ and return to Program A

- Program A executes a sequential four-byte instruction at `0x0100` that leaves `R1 = 0x002A` unchanged. The eligible IRQ is accepted after that instruction completes. The saved resume PC is `0x0104`. The live PC becomes `0x0800`, the ISR entry address.
- The ISR temporarily uses `R1 = 0x0063`. On return, `R1` is restored to `0x002A` and Program A continues at `0x0104`.
- In the separate nested example, B and C are eligible handlers with higher priority than ISR A. B interrupts ISR A and returns to its saved position. C arrives after ISR A resumes and also returns to ISR A. The original program resumes after ISR A finishes. Each return restores the context that the corresponding interrupt suspended.
- The printer example applies the same notification idea. The driver fills a buffer with a print chunk. The CPU can do other work while the printer consumes it. A ready IRQ tells the driver to check the queue and send another chunk if data remains.

### Trace a DMA disk read into RAM

- The driver requests one `4 KiB` block at `LBA 120`, with direction `disk → RAM` and destination `0x8000`. The controller moves the `4,096` bytes. The last byte address is `0x8000 + 0x1000 − 1 = 0x8FFF`.
- For two consecutive 4 KiB blocks starting at `LBA 240`, the source blocks are `240` and `241`. The length is `8,192` bytes. A destination starting at `0xA000` ends at `0xBFFF`. After the completion IRQ, the driver checks status and follows the required DMA synchronization before the CPU reads the result.
- Moving one 4 KiB block by PIO with four bytes per step takes `4,096 ÷ 4 = 1,024` device reads and `1,024` RAM stores, or `2,048` CPU payload accesses. With DMA, the controller moves the block and the CPU handles setup and completion.

## Common Mistakes

### Label the I/O path and the two choices

- Use `STATUS` to decide whether the device is ready, `COMMAND` to request work, and `DATA` to access the payload. Count occupied slots and free slots separately when tracing a finite buffer.
- For X299, trace DMI only for traffic routed through the PCH. Identify the register access method independently of the physical route.
- Answer two questions for each case. How did software learn about the event, and what moved the data? An ISR that reads each byte from `DATA` is interrupt-driven PIO.

### Track the live PC, saved PC, and buffer state

- Keep the ISR entry PC and the saved resume PC as separate values. In a nested trace, restore the most recently suspended context first. With a shared IRQ, read pending status in the handler to find the source. With a vectored IRQ, use the vector to select the service entry.
- Calculate the inclusive last byte as `start + length − 1`. Check that a completion IRQ corresponds to a successful transfer of the expected data, then make the buffer available to the CPU according to the platform's ownership rules.
- Keep the PIO access size in the calculation. The example uses four bytes per read and store for the 4 KiB comparison. Its access count measures CPU payload work. Elapsed time also depends on the rest of the operation.
