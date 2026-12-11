# CNIT 17600 · Unit 11 — Storage

Choose a storage medium by access pattern and update needs. Explain how a device locates data, then calculate what a disk array can store and which member failures it can survive.

## Key Concepts

### 1. Storage roles and flash updates

- Start at the working-memory layer from Unit 6 and classify the longer-term copies by how they become available. `Online secondary storage` is attached and accessible to the running system. `Offline storage` needs to be connected or inserted. A `tertiary archive` can select and mount media on demand, for example in a robotic tape library. The same USB drive serves offline storage when unplugged and becomes available online when connected.
- In an SSD, the host supplies a logical block address (`LBA`). The controller's flash translation layer (`FTL`) maps it to NAND. NAND typically reads and programs pages and erases groups of pages called erase blocks. The controller tracks valid, stale, and free pages. The solid-state design reduces mechanical noise and improves shock tolerance. Heat depends on the device and workload.
- For an update, the controller programs an erased page, commits the new mapping, and marks the old page stale. `Garbage collection` moves valid pages and updates their mappings before erasing the old block. `Wear leveling` distributes program and erase cycles across blocks to spread wear on NAND with finite endurance.

![Working memory, online secondary storage, offline copies, and tertiary archives are arranged by access path.](../media/unit-11/storage-roles-and-availability.png "Choose a storage role by how a requested copy is made available.")

![The flash translation layer maps logical SSD addresses to NAND pages within erase blocks.](../media/unit-11/ssd-ftl-pages-erase-blocks.png "Compare the page used for programming with the larger unit used for erasing.")

### 2. Magnetic disk geometry and timing

- In an HDD, a spindle turns magnetic platters. An actuator positions the head over a circular `track`. One angular segment of the track holds a physical block in the lecture's geometry. A `cylinder` groups the tracks at the same radius across recording surfaces. The head writes by changing magnetization and reads by sensing magnetic patterns. Drive firmware maps host LBAs to media. In `512e`, eight 512-byte logical blocks fit in one 4,096-byte physical sector.
- At radius `r`, tangential speed is `2πrf`, with `f` in revolutions per second. `CAV` holds RPM fixed, so the outer tracks move faster under the head. The simple CAV layout in the lecture assigns equal bits per track. `CLV` varies RPM to maintain linear speed, with a higher RPM nearer the hub. `Zone bit recording (ZBR)` uses a fixed RPM and gives the outer zones more sectors per track.
- An uncached read consists of `seek` to the track, `rotational latency` while the sector approaches, and `media transfer` as the sector passes. With `f = RPM ÷ 60`, the average rotational wait is `1 ÷ (2f)` seconds for uniformly distributed arrival angles. One sector takes `1 ÷ (Nf)` seconds with `N` equally spaced sectors on that track. The lecture model excludes queue and host-interface time.
- Contiguous sectors can share the initial positioning cost. Scattered reads can repeat it. A buffer hit can serve data already held by the controller. On a traditional physical sector, sync and identification fields help locate and verify the record, and data `ECC` checks and can correct some read errors. Separately, the file system organizes file, directory, and allocation metadata above the device's numbered block interface.

![Platters, tracks, sectors, heads, and cylinders are labeled on an HDD diagram.](../media/unit-11/hdd-tracks-sectors-and-cylinders.png "Locate the requested sector, then distinguish physical geometry from the logical interface.")

![CAV, CLV, and zone bit recording compare spindle motion and data layout.](../media/unit-11/cav-clv-and-zbr.png "Identify what stays constant in each model and what changes with track radius.")

### 3. Optical and tape media

- An optical pickup focuses a laser on the information layer. A photodetector senses changes in reflected light, and the drive decodes transitions. `ROM` media carry a manufactured pattern. `R` media record permanent marks. Compatible `RW` media allow state changes in the recording layer.
- A raw CD-ROM Mode 1 sector has `12` sync bytes, a `4`-byte header, `2,048` user bytes, and `288` trailing bytes. The trailing fields allocate `4` bytes to error detection, `8` reserved bytes, and `276` bytes of error-correction parity. Usable capacity is based on the user bytes.
- DVD and Blu-ray use denser marks and can add layers. Lecture examples include DVD at `4.7 GB` for one layer on one side, `8.5 GB` for two layers on one side, or up to `17.0 GB` across both sides. Blu-ray examples are `25 GB` or `50 GB`, and BDXL examples include `100 GB` and `128 GB` on compatible drives and media.
- A tape drive first mounts the cartridge and positions the tape. It can then stream long runs of blocks. This suits large backup sets with infrequent retrieval. In the lecture's LTO-10 examples, native `30 TB` and `40 TB` correspond to `75 TB` and `100 TB` of original data at an assumed `2.5:1` compression ratio. Actual capacity for a workload depends on how well the data compresses.

![An optical pickup and sector layout illustrate how recorded marks and layers affect capacity.](../media/unit-11/optical-media-sector-capacity.png "Count the user bytes available to the application at the stated boundary.")

![Contiguous and scattered access patterns are compared alongside native and compressed tape capacity.](../media/unit-11/access-patterns-and-tape-capacity.png "State the access pattern and the compression assumption before comparing media.")

### 4. RAID layouts and recovery

- A `RAID` controller presents logical storage across multiple members. `Striping` places different chunks across drives. `Mirroring` copies data. `Parity` stores a recovery relation across chunks. Use throughput for data per second and latency for time to complete a request.
- With `N` equal drives of capacity `S` and no overhead, RAID 0 stripes `N × S` across at least two drives and tolerates zero failures. A two-drive RAID 1 mirror holds `S` and can serve data after one member fails. Comparing three replicas by vote is a separate policy that assumes copies of the same version and at most one bad copy.
- RAID 5 rotates one parity chunk among the members. It needs at least three drives, gives `(N − 1) × S`, and tolerates any one member failure. RAID 6 uses two distinct distributed parity relations. It needs at least four drives, gives `(N − 2) × S`, and tolerates any two member failures.
- RAID 10 stripes across mirror pairs. It needs at least four drives and an even count. Usable capacity is `(N ÷ 2) × S`. Recovery depends on every pair retaining at least one copy. In historical layouts, RAID 2 interleaves bits with Hamming-code check bits, RAID 3 uses fine-grained striping with dedicated parity, and RAID 4 uses block striping with dedicated parity.

![RAID layouts compare capacity and which member failures can be tolerated.](../media/unit-11/raid-capacity-failure-tolerance.png "Separate usable capacity from the recovery behavior for a particular failure pattern.")

## Class Example

### Follow LBA 42 through a flash update

- The old mapping is `LBA 42 → A:P2`. The controller programs the new count `15` to the erased page `B:P1`. Until the mapping is committed, the diagram still points to `A:P2`. Once it commits, a read of `LBA 42` returns `15` from `B:P1`. The controller can reclaim the stale page when it reclaims its erase block.

![An SSD updates LBA 42 by writing a new page, changing its mapping, and later reclaiming an erase block.](../media/unit-11/lba-42-flash-update.gif "Follow the LBA through the mapping change and identify when obsolete pages can be reclaimed.")

### Estimate magnetic and optical reads

- At `7,200 RPM`, the spindle makes `120` revolutions per second. In the lecture's model, an `8.00 ms` seek, `4.167 ms` average rotational wait, and `0.0167 ms` transfer for one of `500` sectors give about `12.183 ms` in total. Add the unrounded components before rounding the final result.
- A nominal `74-minute` CD-ROM at `75 sectors/s` contains `333,000` sectors. At `2,048` user bytes each, the Mode 1 payload is `681,984,000 bytes ≈ 650.4 MiB` before file-system overhead.

![Seek time, rotational latency, and transfer time combine in one 7,200 RPM read example.](../media/unit-11/magnetic-disk-read-timing.gif "Calculate the three components for the stated access assumptions before adding them.")

### Choose a medium for each copy

- Keep today's editable loan records on an online SSD or HDD. Distribute a fixed offline edition on a read-only optical disc when recipients have compatible drives. Use tape for long monthly backup runs that are retrieved infrequently. A robotic library can mount a requested cartridge on demand.

![A robotic tape library retrieves and mounts a cartridge, positions the tape, and then streams data.](../media/unit-11/tape-mount-position-stream.gif "Separate the time to reach the requested data from the sustained streaming rate.")

### Choose and recover a disk layout

- With four `2 TB` drives and a requirement for at least `6 TB` and any one member failure, RAID 5 gives `6 TB`. Its XOR example stores `1011 ⊕ 0110 = 1101` as parity. If the first chunk is missing, `1101 ⊕ 0110 = 1011` reconstructs it from the surviving data and parity in that stripe.
- With four `3 TB` drives, RAID 5 gives `9 TB` and RAID 10 gives `6 TB`. For mirror pairs D0–D1 and D2–D3, losing D3 and then D1 leaves both pairs represented. Losing D3 and then D2 removes both copies of one pair. To recover an earlier `loan.csv` after deletion, restore the version from an independent backup.

![A RAID 5 stripe stores XOR parity and reconstructs data from one failed member.](../media/unit-11/raid5-parity-rebuild.gif "Trace the parity calculation and identify which surviving values recover the missing block.")

![Two failed drives in RAID 10 can belong to different mirror pairs or to the same pair.](../media/unit-11/raid10-failure-patterns.gif "Use the specific pair membership to decide whether every data block still has a surviving copy.")

## Common Mistakes

### Count the right unit at the right layer

- Use host LBAs for commands, NAND pages for reads and programs, and NAND erase blocks for reclamation. For HDD timing, convert RPM to revolutions per second and keep seek, rotational wait, and transfer in the same units. For optical capacity, count user bytes per sector.
- Distinguish physical sector layout from logical addressing and file-system allocation. Check the access pattern before using an average seek or rotational wait for every block in a contiguous read.

![A checklist separates bytes, units, storage layers, and performance assumptions.](../media/unit-11/storage-units-layers-assumptions.png "Name the unit and layer beside every quantity in the worked storage examples.")

### Match capacity and failure assumptions

- Compare native and compressed tape capacities under the stated compression assumption. For RAID, check which members fail before rebuild as well as how many fail. An array preserves the current logical state, including a deletion. An independent backup preserves a recoverable earlier state.
