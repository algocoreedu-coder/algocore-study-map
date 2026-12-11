# CNIT 17600 · Unit 8 — Buses

Review both parts of Lecture 08. Follow the signals in a memory transfer, then use timing, encoding, and direction to compare bus and interface rates.

## Key Concepts

### 1. Bus signals and memory transfers

- A `bus` carries signals between components such as the CPU, memory, and I/O controllers. Connections can use wires or printed circuit board traces inside a system, or electrical or optical links between devices.
- An `address` selects a location or identifies a destination. `Data` carries the value. `Control` specifies the operation or coordinates timing, for example `READ`, `WRITE`, or `READY`. Some interfaces also supply power, such as USB through VBUS and ground.
- Apply the address-count rule from Binary 101. A fully decoded 12-bit byte address selects one of `4,096` locations. Count the data lines separately to find how many data bits one transfer carries.
- Use the `MAR` and `MDR` register roles from Unit 6 to trace the bus signals. The initiator supplies address and control. The target drives the data path in a read, and the initiator drives it in a write.

![Address, data, and control signals have different roles in a bus transaction.](../media/unit-08/bus-signal-groups.png "For each group, ask what it identifies, carries, or requests.")

### 2. Width, direction, and topology

- A `parallel` path carries several data bits in one transfer. A `serial` lane sends bits in sequence. In a parallel group, `skew` is a difference in signal arrival times. `Crosstalk` is interference from nearby signals. More traces and pins can make routing and timing harder.
- `Simplex` carries traffic in one direction. `Half-duplex` lets the endpoints take turns sending. `Full-duplex` supports simultaneous transmission in both directions. Specify direction separately from the data width.
- A `point-to-point` link directly joins two endpoints. A `multipoint` medium is shared by several endpoints. On an addressed shared path, the designated target recognizes its address or range and responds.
- Read the full specification. Check endpoint count and type, connector, distance, signal medium, width, address capacity, timing, direction, and expected throughput. Total conductors can include address, control, and power as well as data.

![Bus width, data direction, and topology are shown as independent characteristics.](../media/unit-08/width-direction-and-topology.png "Describe each property on its own when classifying a link.")

### 3. Timing, arbitration, and line use

- In a `synchronous` transfer, the receiver samples valid data on the agreed clock edge. In the `asynchronous` example, the sender presents data and raises `REQ`. It holds the data until the receiver latches it and raises `ACK`. The sender lowers `REQ`, then the receiver lowers `ACK`. The handshake coordinates the exchange without a shared bus clock.
- `Arbitration` grants a shared bus to an initiator, such as a CPU or DMA engine, according to a policy. Other requesters wait for another grant. The owner starts the transaction and address decoding selects the target.
- `Dedicated lines` provide separate signal groups for address and data. `Time-multiplexed lines` carry the address and data on the same conductors in different phases. A `packetized serial link` can carry its header and payload in sequence on the same lane group. The protocol tells the receiver how to interpret each part.

![A shared clock edge and a REQ/ACK handshake coordinate two otherwise comparable transfers.](../media/unit-08/clock-versus-handshake.gif "Find the event that tells the receiver when the data is ready.")

![Dedicated signal groups, multiplexed phases, and packet fields carry information in different ways.](../media/unit-08/dedicated-shared-packet-lines.png "Locate the address and payload for each representation.")

### 4. Peak rate and payload throughput

- Start with `transfers/s = clock cycles/s × transfers per cycle`. Then `peak bit rate = data bits per transfer × transfers/s`. Divide by eight for bytes per second. For a stated payload utilization, `payload throughput = peak byte rate × utilization`.
- Identify what the published rate counts. A rate in `GT/s` counts transfers, `Gb/s` counts bits, and `GB/s` counts bytes. Account for lane count, any specified encoding, and whether the figure describes one direction or both. Packet overhead, idle time, or device limitations can reduce useful throughput further.

![Transfers, bits, and bytes are compared at signaling, encoded, and payload rates.](../media/unit-08/rate-conventions.png "State the layer and direction before quoting or converting a rate.")

### 5. Interface families and rate conventions

- In the lecture's `USB` examples, USB 2.0 High-Speed is `480 Mb/s` with one direction on the signal pair at a time. USB 3.2 Gen 1×1 is `5 Gb/s` and Gen 2×1 is `10 Gb/s`, each using one lane per direction. Gen 2×2 is `20 Gb/s` using two 10 Gb/s lanes per direction. The legacy USB 3.0 name refers to the 5 Gb/s mode.
- `USB4 v1.0` can reach `40 Gb/s`, and `USB4 Version 2.0` can reach `80 Gb/s` in symmetric operation. `Thunderbolt 3` can reach `40 Gb/s` over USB-C. For a connection, check the mode supported by both endpoints and the cable. Display and data traffic can share link capacity.
- The storage examples are parallel `PATA/IDE` at `133 MB/s` burst for Ultra ATA/133, serial point-to-point `SATA` at `6 Gb/s` signaling, and `24G SAS` at `22.5 Gb/s per PHY` in the cited SAS-4 example. SATA 6 Gb/s gives `600 MB/s` after 8b/10b encoding and before other overhead.
- Each `PCIe` lane has separate transmit and receive paths. PCIe 1.0 uses `2.5 GT/s` and `8b/10b` encoding. PCIe 3.0 uses `8 GT/s` and `128b/130b`, and PCIe 5.0 uses `32 GT/s` and `128b/130b`. For ×1 and ×16 respectively, rates in one direction after encoding are `0.250 GB/s` and `4.00 GB/s` for 1.0, `0.985 GB/s` and `15.75 GB/s` for 3.0, and `3.938 GB/s` and `63.02 GB/s` for 5.0. These figures are before packet overhead.
- `HyperTransport` and `Intel QPI` illustrate chip-to-chip and processor links. Compare equivalent rate conventions. In the lecture, the HyperTransport figure comes from the stated path width and transfer rate. The QPI figure uses Intel's published convention.

![A PCIe rate calculation combines transfers per lane, encoding efficiency, and lane count.](../media/unit-08/pcie-lanes-and-rates.png "Calculate one direction on one lane before multiplying by the active lane count.")

![Storage and chip interconnect examples use rate conventions specific to each interface.](../media/unit-08/storage-and-chip-links.png "Compare rates only after checking what each quoted rate measures.")

## Class Example

### Trace a read and write at one address

- The CPU puts byte address `0x0020` in MAR, presents it with READ, and memory selects that location. Memory returns `0x5A` to the CPU, which receives it in MDR. The stored byte remains `0x5A`.
- To update the same location, the CPU supplies `0x0020`, WRITE, and `0xC3` from MDR. The value travels from the CPU to memory and the location now holds `0xC3`.

![Bus address, control, and data signals shown during a read and a write at 0x0020.](../media/unit-08/read-write-one-address.gif "Keep the address fixed and follow the data's direction in both transfers.")

### Follow parallel timing and bus ownership

- The byte `10110010` takes one transfer on eight parallel data lines in the model or eight bit times on one serial lane. If D7's new value has reached the receiver and D5 still carries its old value at the sampling edge, the receiver can read `1, 0` while the intended new pair is `1, 1`.
- On the shared-bus example, the CPU and DMA engine request access. The CPU starts a transfer when granted ownership. The DMA engine waits and can start its transfer after the CPU releases ownership and the arbiter grants DMA a turn.

![The same byte travels on eight parallel lines or one serial lane, with a skew example.](../media/unit-08/parallel-serial-and-skew.gif "Compare the transfer counts and identify why skew matters at the sampling point.")

![CPU and DMA requests are granted turns on a shared bus.](../media/unit-08/shared-bus-arbitration.gif "Follow request, grant, and release to see which participant may drive the lines.")

### Calculate peak and useful throughput

- A `32-bit` path at `50 MHz` with one transfer per cycle carries `1.6 Gb/s`, or `200 MB/s` peak. At `75%` payload utilization it carries `150 MB/s` of useful data.
- The logger's `64-bit` path at `25 MHz` with two transfers per cycle also runs at 50 million transfers/s. It moves eight bytes per transfer, giving `400 MB/s` peak and `300 MB/s` at the same utilization.
- For one PCIe 3.0 lane, `8 × 128/130 ÷ 8 ≈ 0.985 GB/s` in one direction. PCIe 3.0 ×16 and PCIe 5.0 ×4 each provide about `15.75 GB/s` in one direction after encoding and before packet overhead.

![A worked trace converts transfers into bits and bytes, then applies utilization.](../media/unit-08/peak-and-useful-throughput.gif "Keep payload throughput and the theoretical peak in the same units before comparing them.")

### Check the common mode and direction

- In the logger example, the USB device supports Gen 2×2, the host supports Gen 2×1, and the cable supports the common mode. The stated common mode is `Gen 2×1 at 10 Gb/s` nominal signaling. Link overhead and idle time reduce the rate available to the file transfer.
- With the stated HyperTransport 3.1 path, `6.4 GT/s × 16 bits ÷ 8 = 12.8 GB/s` raw in each direction. The two directions can sum to `25.6 GB/s` aggregate. For its 6.4 GT/s QPI example, the lecture quotes `12.8 GB/s` per direction and `25.6 GB/s` combined under the published QPI convention.

![USB endpoints and cable capabilities determine the common mode.](../media/unit-08/usb-common-mode.png "Read support at both ends and on the cable before selecting the operating mode.")

## Common Mistakes

### Label each signal and path

- Start with the address, operation, and value as separate fields. During a read, the value comes from the selected target. During a write, the initiator supplies it. On a shared bus, arbitration selects who starts the transaction and address decoding identifies who responds.
- Specify width, direction, and topology on separate axes. For a serial or parallel rate comparison, use each link's transfer rate and protocol. On a parallel path, sample when all participating bits are stable.

### Keep the rate conventions visible

- Compare rates in the same units and at the same stage. `Gb/s` becomes `GB/s` by division by eight. The signaling rate, the rate after encoding, and the useful payload rate describe different quantities.
- Compare per-direction capacity with per-direction capacity. When two directions are rated at `12.8 GB/s` each, `25.6 GB/s` describes their combined capacity. For USB, read the supported mode on both endpoints and the cable before using the quoted rate.
