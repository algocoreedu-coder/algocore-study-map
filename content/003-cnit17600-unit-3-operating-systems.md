# CNIT 17600 · Unit 3 — Operating Systems

Review the six parts of Lecture 03. Follow an editor saving note.txt while a background task runs, then use the same system to connect kernel design, scheduling, and system services.

## Key Concepts

### 1. OS purpose and service requests

- An `operating system` is system software that provides services to programs and users. It accepts requests and reports results or errors, manages program execution, and coordinates access to CPU time, RAM, storage, devices, and external interfaces.
- Applications execute ordinary instructions on the CPU within their permitted resources. They request protected operations through an OS interface, commonly a `system call`. Abstractions such as file names hide device-specific details.
- The `kernel` supplies essential privileged mechanisms. The wider OS includes interfaces, services, and tools that may run in user space. Essential kernel code and state remain available during operation, while some components load dynamically or on demand.
- The `bootstrap` starts the OS, as traced in Unit 4. In a `bare-metal` design, firmware or startup code can start the device program directly. Program code, firmware, or libraries then provide services such as storage access, device polling or interrupt handling, and cleanup.
- `Portability` depends on a supported instruction set and platform, compatible drivers, application APIs and runtimes, binary formats, and data formats. A familiar interface helps users operate the system.

### 2. Privilege and kernel designs

- `User mode` restricts code to permitted resources. `Kernel mode` allows privileged operations. An approved service entry handles a protected request. A diagram of all OS services can include code in both modes.

![Editor E requests a protected operation through a system call. The kernel handles it through an approved entry point and returns a result or error to user mode.](../media/unit-03/user-mode-vs-kernel-mode.jpg "Follow Editor E's system call across the privilege boundary and trace the result back. The diagram also shows wider OS services that can run in user space.")

- A `monolithic kernel` keeps many core services, such as scheduling, memory management, file systems, and drivers, in kernel space. Traditional Unix illustrates this design. Direct calls can reduce boundary-crossing overhead. A serious privileged fault can affect the whole system.
- A `modular monolithic kernel` adds supported components as loadable kernel modules. A loaded module has kernel privileges. Unloading depends on support, safe removal, and whether the module is in use. Linux is a common example.
- A `microkernel` retains core mechanisms such as IPC, basic scheduling, and low-level memory management. Selected file, network, or device services run in separate processes and exchange messages. Isolation can contain faults. A configured restart may still need state recovery, and extra communication can add cost. QNX and GNU Hurd illustrate this family.
- `Hybrid` is a broad label for designs that combine substantial kernel-space services with selected OS services in separate processes. Windows and macOS are often described as hybrid in this classification. Compare service placement, communication, and failure scope for the actual design.

![Four diagrams compare monolithic, modular monolithic, microkernel, and hybrid designs by service placement, communication, and fault scope.](../media/unit-03/kernel-designs.jpg "Locate each service above or below the boundary. Then check how it communicates and which other components a fault might affect.")

### 3. OS classifications and workloads

- Classify a system by its hardware, organization, interaction, and intended workload. `Interactive` work alternates input and response. `Batch` work runs after submission with little routine interaction. `Event-driven` work starts in response to events such as requests, timers, or sensor signals.
- `Single-user workstation` systems prioritize one primary user's applications and can also run background tasks. `Mobile OSs` manage portable hardware, touch and sensors, and constraints such as battery energy and heat.
- `Mainframe systems` prioritize reliable high-volume transactions, batch jobs, and substantial I/O. `Network server systems` provide managed services such as files, web applications, printing, or databases to connected clients.
- `Real-time systems` must produce the required response within a stated timing bound. A real-time operating system (`RTOS`) supports predictable scheduling and resource access. `Embedded systems` perform a dedicated function inside equipment. An embedded design may run bare-metal or use an OS, and it is real-time when its requirements specify deadlines.
- `Distributed operating systems` coordinate resources across machines at the OS level. Some present a shared system view. Look for that coordination when evaluating a system built from networked applications, servers, or middleware such as the lecture's .NET and CORBA examples.

![A classification chart compares interactive, batch, and event-driven workloads alongside OS types. The controller example is embedded, event-driven, and subject to a 5 ms deadline.](../media/unit-03/classifying-operating-systems.jpg "Use evidence for each label. In the controller example, a response at 4 ms meets the 5 ms deadline, while a response at 6 ms misses it.")

### 4. Processes, memory, and device I/O

- A `program` is stored instructions and data. A `process` is an execution instance with an identity, address space, resources, and execution state. Multiple instances of one program can have separate process IDs. A `thread` shares process resources while keeping its own execution state, such as registers and a stack.

![One stored editor program runs as two processes with different process IDs. Threads in each process share its resources and have their own registers and stacks.](../media/unit-03/program-process-thread.jpg "Start with the program on disk. Compare the two process instances, then identify the state that belongs to each thread.")

- `IPC` lets processes exchange data or coordinate. A shell pipe (`|`) connects one command's output stream to another command's input stream. A device interrupt signals an event and can transfer control to an OS handler.
- `Memory management` tracks, allocates, and releases RAM. A task awaiting admission for lack of memory waits for a resource. A task in the CPU ready queue is eligible to execute when selected.
- `Memory protection` uses OS and hardware mechanisms to enforce permitted access, with explicit shared regions where allowed. `Virtual memory` uses OS and hardware support to map resident virtual pages to physical memory. A system may keep some pages in secondary storage, and frequent transfers can slow execution.
- A `device driver` translates generic I/O requests into device-specific operations. Driver placement can be in user or kernel space. `Plug and play` detects and identifies a device, matches a supported driver, and configures resources. Availability depends on successful setup.
- A `blocking I/O request` can put its task into Blocked while other work runs. The OS can handle a completion event, such as an interrupt, and make the task Ready again.

### 5. Scheduling and concurrency

- A `Ready` task is eligible for CPU time. A `Running` task occupies a logical CPU. A `Blocked` task waits for a required event. The schedulable task is often a thread. The `scheduler` selects eligible work according to policy, and the `dispatcher` transfers control to it.
- A `preemptive` scheduler can interrupt a task's turn, for example when its quantum expires. In a `non-preemptive` model, the task keeps the CPU until it finishes, blocks, or yields. The policy determines whether another task takes the next turn.

![A state diagram follows E through Ready, Running, and Blocked. Dispatch, quantum expiry, a wait for I/O, and I/O completion are shown as separate transitions.](../media/unit-03/process-states.gif "Follow the event on each arrow. I/O completion makes E Ready, and dispatch moves a selected Ready task to Running.")

- A `context switch` preserves the outgoing task's relevant CPU state and restores the selected task's state. This can include registers, the instruction position, and the stack pointer. Switching adds overhead.

![A context switch from E to B saves E's registers, program counter, and stack pointer, then restores B's saved state so B can run.](../media/unit-03/context-switch-e-to-b.gif "Track E's state as it leaves the CPU and B's state as it enters. The switch takes CPU time in this illustration.")

- `Concurrency` allows tasks to make progress over overlapping intervals, including by taking turns on one logical CPU. `Parallelism` requires suitable execution resources for simultaneous work. Priority, fairness, responsiveness, and deadlines can influence scheduling policy.

![A one-CPU timeline shows E and B taking turns. A two-CPU timeline shows them running simultaneously at 1.5 ms.](../media/unit-03/concurrency-vs-parallelism.jpg "Compare both timelines at 1.5 ms. The one-CPU schedule runs E at that instant. The two-CPU schedule runs E and B together.")

### 6. Files, networking, and administration

- `File services` organize names, directories, and metadata such as size, ownership, timestamps, and permissions. They check access and coordinate operations such as creating, reading, writing, copying, moving, or deleting files. `Storage management` tracks free and allocated persistent capacity and coordinates device I/O.
- Use `journaling` for file-system consistency and use `backups` for recoverable copies. Unit 5 traces a journal transaction. OS recovery can also restore service using tested procedures. Depending on the file system and configuration, compression reduces storage use, remote access exposes network files, and auditing records activity for review.
- `Network services` provide protocol support such as TCP/IP and coordinate interfaces and network device I/O. Applications such as browsers, email clients, streaming tools, and remote login programs use these facilities.
- `Authentication` establishes identity. `Authorization` checks whether that identity may perform a specific operation. The OS enforces access to files, processes, and privileged resources.
- A `CLI` accepts text. A `GUI` uses graphical controls. A `terminal` provides an input/output environment. A `shell` interprets commands, runs built-ins or launches programs, and requests OS services. A shell can read a script without an interactive terminal.
- Match scripts to their `interpreter`. Examples include `sh`, `bash`, `csh`, `ksh`, and `zsh`. Windows `cmd.exe` handles `.bat` and `.cmd` files, and PowerShell handles `.ps1`. IBM mainframe `JCL` describes jobs and execution requirements.

![A terminal displays text, a shell interprets commands, launched programs communicate through a pipe, and the kernel handles privileged operations. A reference table lists script interpreters.](../media/unit-03/terminal-shell-kernel.jpg "Follow input from the terminal to the shell. For the pipeline shown, track the output of the first command into the second command.")

- `System utilities` do work under an account's permissions. `root` is an administrative identity. Examples include Task Manager and Control Panel, `adduser` and `deluser` where supplied, `mount` and `umount`, file-system checkers such as `fsck`, and UFS backup and restore tools such as `ufsdump` and `ufsrestore`.
- Administration includes managing accounts, networks, and storage, patching software, monitoring performance, and testing restores.

## Class Example

### Save and share note.txt

- The editor changes `HELLO` in working memory and sends a file request when the user selects Save. File services check access and arrange the write. I/O and driver support issue commands to the SSD, which performs the physical storage operation.
- If the editor blocks for the write, another eligible task can use the CPU. When the device signals completion, the OS can return the editor task to Ready. If the file is shared, the application supplies the transfer data and OS networking sends it through the network interface.

![Editor E requests a write through file services and the device driver. Task B can run while E waits. An SSD completion event lets the OS make E Ready again.](../media/unit-03/saving-note-blocking-write.gif "Trace the save request to the SSD, then follow the completion event back to the OS. Check E's state while B is running.")

### Classify a timed controller

- A controller built into equipment is `embedded`. A temperature event triggers the fan check, making this operation `event-driven`. A required response within 5 ms adds a `real-time` requirement. A response at 4 ms meets the deadline, while one at 6 ms misses it.

### Trace memory admission

- In the slide's 64 MiB capacity model, the OS reserves 16 MiB, Editor E uses 16 MiB, and Task B uses 8 MiB. Free capacity is `64 − 16 − 16 − 8 = 24 MiB`.
- Task C requests 32 MiB, so the model can put it on a memory wait list or reject the request. If B releases 8 MiB, free capacity rises to `24 + 8 = 32 MiB` and C can be reconsidered under the stated admission policy.

![Task C requests 32 MiB with only 24 MiB free. After Task B releases 8 MiB, C can be admitted and join the CPU ready queue in this model.](../media/unit-03/memory-admission.gif "Watch C move from waiting for memory to being eligible for CPU time. Use the two queues to identify what C is waiting for at each step.")

### Trace round-robin scheduling

- Use one logical CPU, a 2 ms quantum, and zero context-switch cost. Both tasks start Ready in `[E, B]`. E needs `2 ms CPU → 3 ms I/O → 2 ms CPU`. B needs `6 ms CPU`. Newly ready work joins the tail and waits for selection.
- E runs from `0–2 ms`, then blocks for I/O. B runs from `2–4 ms` and starts another turn at `4 ms` because E is still blocked. E becomes Ready at `5 ms`, while B's turn continues to `6 ms`.
- At `6 ms`, the queue before dispatch is `[E, B]`. E runs from `6–8 ms` and finishes. B runs from `8–10 ms` and finishes. E receives `4 ms` of CPU time, B receives `6 ms`, and the CPU is busy throughout the modeled interval.
- Actual task changes occur at `2 ms`, `6 ms`, and `8 ms`. B keeps the CPU at the `4 ms` quantum boundary. E's I/O interval is `2–5 ms`, followed by a Ready wait from `5–6 ms`.

![A round-robin timeline shows E running from 0 to 2 ms and 6 to 8 ms, and B running from 2 to 6 ms and 8 to 10 ms on one logical CPU.](../media/unit-03/round-robin-trace.gif "Watch the 4 ms boundary to see why B continues. When E becomes Ready at 5 ms, it waits for selection at 6 ms.")

## Common Mistakes

### Infer design from placement

- Identify where code runs before classifying a kernel. A loadable kernel module still executes with kernel privileges. A user-space service can have better fault containment, with recovery depending on restart support and preserved state.
- Use evidence for each OS label. A single-user system can run many tasks. An embedded controller can also be real-time. A network server can serve remote clients while maintaining its own separately managed OS resources.

### Track states and timing separately

- A process can remain in RAM while it is Blocked. A task waiting for memory admission and a task waiting for CPU selection need different queues and conditions.
- Follow the event and scheduling policy separately. I/O completion makes a waiting task eligible to run. Quantum expiry gives the scheduler a decision point, which can lead to the same task continuing.
- Add CPU bursts to get CPU demand. Measure waits on their own intervals. Check whether tasks take turns or execute at the same instant before claiming parallelism.

### Separate interfaces, protection, and recovery

- Use `terminal` for the I/O host, `shell` for the command interpreter, and `kernel` for the privileged core. Check which interpreter reads a script and what permissions the account running it has.
- After authentication, check authorization for the specific file and action. Use a journal to restore consistency and a suitable backup to recover a deleted or damaged file. Check backup coverage and test restoration.

![An authenticated user may read or write note.txt but is denied permission to delete grades.txt. A second diagram compares file-system journal recovery with restoring a file from backup.](../media/unit-03/commonly-confused-pairs.jpg "For access, check identity and then permission for the requested action. For recovery, identify whether you need file-system consistency or a recoverable copy of a file.")
