# CNIT 17600 · Unit 4 — Booting

Review the four parts of Lecture 04. Follow a PC from processor reset to a usable operating system, and use the last observable milestone to investigate startup failures.

## Key Concepts

### 1. Reset, firmware, and POST

- `Booting` begins with processor reset. On the PC model in this lesson, firmware prepares essential hardware, selects a boot option, and starts boot code. The loader prepares the kernel, then the operating system initializes and reaches a usable state.
- `Reset` gives the processor a defined initial state and a platform-specific entry point. The first instructions come from firmware. The `bootstrap` prepares the conditions for the next startup stage.
- `Firmware` is platform software stored in non-volatile memory, commonly motherboard flash on a PC. It starts before the OS loader. Some firmware services remain available to the OS when the platform supports them.
- `POST` stands for power-on self-test. Firmware initializes and checks essential hardware and reports diagnostic evidence when it encounters a problem. The order, checks, and meanings of LED or beep codes depend on the platform.

![The native UEFI PC starts at the reset entry point, runs firmware and POST, selects Boot0003, starts the loader, loads the kernel into RAM, hands off to the kernel, and reaches sign-in.](../media/unit-04/reset-to-sign-in.gif "Follow PC A from firmware in motherboard flash to sign-in. Watch when the processor switches from the loader to the kernel.")

- A dedicated `embedded controller` can prepare its known peripherals and start a control application or small OS from on-board flash. The sequence depends on the hardware and the requirements of the product.

### 2. BIOS, UEFI, and disk layout

- `Legacy BIOS` stands for Basic Input/Output System. In the PC L example, it reads initial boot code at logical block address `LBA 0` into RAM and starts it. The code can use BIOS services for operations such as reading another disk block or showing text before OS drivers are available.
- The `Master Boot Record (MBR)` in this example is in a 512-byte logical block. Bytes `0–445` hold bootstrap code and other fields. Bytes `446–509` hold four 16-byte partition records. Bytes `510–511` hold the signature `55 AA`. An extended partition can use one record and contain logical partitions.

![A 512-byte MBR at LBA 0 contains 446 bytes for bootstrap code and other fields, 64 bytes for four partition records, and the two-byte signature 55 AA.](../media/unit-04/mbr-512-byte-block.jpg "Check the byte ranges in the enlarged view. The bottom row shows how one record can describe an extended partition containing logical partitions.")

- `GPT` stands for GUID Partition Table. The example has a protective MBR at `LBA 0`, a primary GPT header at `LBA 1`, and a primary partition entry array. The backup array and header are near the end of the disk. The protective entry reduces the risk of overwrites by MBR-only tools, and the backup metadata supports checks and recovery of the partition layout.
- GPT uses 64-bit logical block addresses and GUIDs that identify the disk, partition types, and individual partitions. If an address is `n` bits wide, the theoretical address span is `2^n × logical block size`. The supported partition count and practical capacity depend on the disk layout, firmware, and OS.

![An example GPT disk shows the protective MBR, primary header and entry array, ESP, other partitions, and backup array and header.](../media/unit-04/gpt-disk-layout.jpg "Locate the primary and backup layout metadata at opposite ends of the disk. In this example, the FAT-formatted ESP contains the EFI application.")

- `UEFI` stands for Unified Extensible Firmware Interface. Platform firmware implements the interface. In native UEFI mode, firmware loads a configured EFI application, which can use UEFI services and protocols before the OS starts. In PC A's GPT example, the partition table locates the FAT-formatted `EFI System Partition (ESP)` and the selected entry gives the application path.
- Firmware mode describes how code starts. MBR and GPT describe how the disk records partitions. Check platform and OS support for the combination in use. A `Compatibility Support Module (CSM)`, when present, can provide a legacy path. A native EFI image must match a supported architecture and satisfy applicable security policy, such as Secure Boot.

![The left panels compare how BIOS and UEFI start boot code. The right panels compare how MBR and GPT record partitions.](../media/unit-04/firmware-mode-vs-partition-layout.jpg "Use the left panels to identify the startup mode and the right panels to identify the partition layout. Check platform and OS support for the combination.")

### 3. Boot sources and selection

- An internal SSD or HDD can start the installed OS. Supported removable media such as USB, optical disc, or SD card can start an installer or recovery environment. For any source, check firmware access, image availability, compatibility, and permission to start it.
- `PXE` (Preboot Execution Environment) is a firmware-supported network boot method. Firmware brings up a supported link, obtains network settings, locates a reachable boot service, and retrieves a compatible boot image. The image can start a deployment or remote environment if policy permits it.

![Internal, removable, and PXE network boot sources share four checks. Firmware can reach the source, the image exists, the image is compatible, and policy permits it.](../media/unit-04/boot-sources.jpg "Compare the three boot sources. For PXE, follow the network steps from link setup through retrieving the boot image.")

- A `Boot####` record identifies a UEFI boot option. `BootOrder` stores the normal sequence of options. The firmware can try later active options when an earlier one fails. Starting the selected image completes this stage and leaves kernel startup to the loader.
- `BootNext` gives one recorded option priority for a single startup. Firmware consumes the override for that startup and follows `BootOrder` if the override fails. The stored order remains in place for future ordinary boots.

### 4. Loader, kernel, and readiness

- The `OS loader` prepares boot information and places the kernel image in RAM. The processor is still executing loader code at this point. At `handoff`, the startup processor begins executing at the prepared kernel entry point.
- The running `kernel` initializes core facilities such as memory management, scheduling, and required drivers. User-space initialization then starts services. PC A counts as ready for user interaction when its sign-in prompt is available. Other services can continue starting in the background.
- Diagnose by the last confirmed milestone. A POST diagnostic points to early firmware or hardware preparation. A firmware report of no usable option points to selection. A missing kernel reported by the loader points to the loader phase. Kernel output without sign-in places the investigation in kernel or user-space startup.

![A stage-by-stage chart links firmware and POST, boot selection, the OS loader, the kernel, and user space to their roles and diagnostic evidence.](../media/unit-04/startup-stages-and-evidence.jpg "Find the last confirmed milestone, then look for the nearest POST code, firmware report, loader message, kernel log, or service log.")

## Class Example

### Trace legacy BIOS and native UEFI

- PC L uses legacy BIOS. After firmware preparation and disk selection, BIOS reads `LBA 0` and starts its MBR code. In the illustrated chain, that code locates the active partition, starts the partition's boot-sector code, and that stage starts the OS loader.
- PC A uses native UEFI. Its internal SSD option is `Boot0003`. Firmware follows the configured path `\EFI\OS\loader.efi` on the FAT-formatted ESP, loads the compatible x64 EFI image into RAM, and starts it. That EFI application acts as the OS loader. It prepares and starts the kernel, then the OS proceeds toward sign-in.

![PC L uses legacy BIOS to start code from LBA 0 and the partition boot sector. PC A uses native UEFI to start the configured EFI application from the FAT ESP.](../media/unit-04/legacy-bios-vs-native-uefi.gif "Trace both paths to the OS loader. In the PC A example, Boot0003 points to the internal SSD and its configured EFI application.")

### Calculate block spans and GPT array size

- With 32-bit LBAs and 512-byte blocks, `2^32 × 512 B = 2^41 B = 2 TiB`. With 4,096-byte blocks at the same address width, the span is `16 TiB`. With 64-bit LBAs, the corresponding theoretical spans are `8 ZiB` and `64 ZiB`.

![A matrix compares theoretical address spans at 32 and 64 bits with 512-byte and 4,096-byte logical blocks.](../media/unit-04/address-width-and-block-size.jpg "Read across a row to keep the same address width. Since 4,096 is eight times 512, the theoretical span also increases by a factor of eight.")

- One GPT entry array with 128 entries of 128 bytes occupies `128 × 128 B ÷ 512 B per block = 32 blocks`. In this example the primary array spans `LBA 2–33`. If `N` is the final LBA, the backup array spans `N − 32` through `N − 1` and the backup header is at `N`.

### Follow PC A's boot choices

- The active normal order is `Boot0003` for the internal SSD, `Boot0007` for USB, then `Boot0009` for network boot. With a usable SSD loader and no override, `Boot0003` starts first.
- If the SSD loader is missing and the USB is absent, the firmware tries `Boot0003 → Boot0007 → Boot0009`. A usable network image can start after those two failures.

![One BootOrder case starts the internal SSD. A second case advances past the missing SSD loader and absent USB to a usable network image.](../media/unit-04/boot-order.gif "Compare where the two cases stop. The second case reaches Boot0009 after Boot0003 and Boot0007 fail.")

- With `BootNext = Boot0007`, the firmware tries USB first. If the USB image is usable, it starts. If the USB is absent, the firmware returns to the head of `BootOrder` and can start the usable SSD at `Boot0003`. The next ordinary startup begins with the stored order.

![BootNext tries Boot0007 once. The USB is absent, so Boot0003 starts from BootOrder. Boot0003 also starts at the next ordinary startup.](../media/unit-04/boot-next.gif "Track the one-time override across both startups. The stored BootOrder sets the order for the second startup.")

### Locate a startup failure

- In case A1, the EFI loader reports a missing required kernel image and stops. Firmware selection and loader execution are confirmed. Record the exact message and check the reported image location. To continue, the loader must find the required image, load it into RAM, and hand off to the kernel entry point.
- In case A2, kernel output appears and sign-in remains unavailable. The output confirms handoff and at least some kernel execution. Record the latest kernel or service message to narrow the investigation to the remaining startup work.

![Case A1 stops when the loader cannot find the kernel image. Case A2 reaches kernel output and stops before sign-in.](../media/unit-04/locate-startup-failure.gif "Compare the last confirmed milestone in each case. Use the loader message for A1 and the latest kernel or service message for A2.")

## Common Mistakes

### Identify the function of each disk structure

- Use `BIOS` or `UEFI` for the startup mode and `MBR` or `GPT` for the partition layout. A GPT disk's protective MBR serves a partition-protection role. The ESP is the partition containing EFI files, while the GPT header and entries describe the layout.
- Keep address width and logical block size in the calculation. At the same address width, 4,096-byte blocks give eight times the span of 512-byte blocks. Treat backup GPT metadata as a copy of the partition layout.

### Track selection and execution separately

- A visible device and a usable image are separate checks. Look for the configured file or network image and verify compatibility and policy. `BootNext` affects a single startup, and later ordinary attempts follow `BootOrder`.
- Keep image loading, kernel handoff, and system readiness as distinct milestones. Kernel code in RAM tells you where the image is. Kernel output proves some execution occurred. On PC A, the sign-in prompt is the readiness criterion.

### Use evidence before naming a cause

- Match POST codes to the specific platform and note the exact stage that produced an error. Use the loader message, kernel log, or service log closest to the last confirmed milestone to choose the next observation.
