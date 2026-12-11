# CNIT 17600 · Unit 1 — Systems Architecture

Review the basic and distributed architecture of a computer system. Set the system boundary, then trace how its components and nodes cooperate.

## Key Concepts

### 1. Systems and boundaries

- `System` — Linked components working together as a unit.
- `System boundary` — The line defining what the model includes.
- `Environment` — Everything outside the chosen boundary.
- `System architecture` — The organization, connections, interactions, and operating constraints of a system.
- `Interface` — A point of interaction between components or with the environment.
- A reduced view can hide detail while keeping the same boundary. A subsystem view can choose a new boundary and environment. In the note example, a keyboard sends information to software while a power source supplies energy to the electronics. Interface compatibility, usable power, and accessible storage constrain the task.

![A dashed system boundary encloses the laptop, mouse, printer, and battery. The student and mains supply are outside. Teal arrows show data and amber arrows show energy.](../media/unit-01/system-boundary.png "Use the dashed outline to identify the modeled system. The laptop icon includes keyboard and display functions. The simplified execution core consists of the CPU, working memory, and power.")

### 2. Execution and peripherals

- `Simplified execution core` — Processor, working memory, and power for an already-loaded program and its data.
- `Processor (CPU)` — Executes program instructions.
- `Main memory (primary storage)` — Holds working instructions and data.
- `Volatile memory` — Loses its contents without power. Typical RAM is volatile.
- `Power` — Supplies energy for hardware to operate.
- `Persistent secondary storage` — Retains saved data without power, as an SSD does.
- `Peripheral` — A component beyond the selected core that supports functions such as input, output, storage, graphics processing on a GPU, audio, or networking.

![CPU, RAM, and power sit inside the simplified execution core. A keyboard, mouse, network connection, SSD, display, printer, and audio device sit around it.](../media/unit-01/execution-core.png "Start at the center for instruction execution. To explain a user task, follow the connection to the peripheral the task requires.")

### 3. Human–computer interaction

- `HCI` — How people give input and receive output or feedback.
- `Input` — Data or commands sent to the system through a keyboard, mouse, touch sensor, microphone, or other input method.
- `Output` — Results or feedback from the system, such as a screen image, printout, or sound.
- `Touchscreen` — Touch sensor for input, display for output.

![A person sends input through an input device. The system processes it, sends output through an output device, and the person receives feedback.](../media/unit-01/hci-loop.png "Follow the HCI loop from the person's action to the feedback. A single touchscreen contains two functions, a touch sensor for input and a display for output.")

- `Punched card` — Input when read, output when produced.
- `Early interfaces` — DIP switches set inputs or settings. Dials and levers adjusted operations. Cranks could supply power or control, and bells or buzzers signaled events.

### 4. Distributed systems and client–server

- `Distributed system` — Multiple nodes cooperating on a task, with potentially different roles or workloads.
- `Client` — A program that sends a request. A `server` handles it and returns data, confirmation, or an error.
- `Logical tier` — A responsibility in the service chain. A tier can span multiple machines, and adding machines at one tier can increase capacity without adding a tier. Extra nodes also add communication and administration work.
- `Centralized service` — One logical access point for permissions, backups, and an authoritative version. Coordinate edits and plan capacity.

![An animated save traces a request from the laptop to the application server and data service, then traces confirmation back to the laptop.](../media/unit-01/client-server-save.gif "Follow the arrows as the application server accepts the save request, asks the data service to write the file, and returns the result to the client.")

- `High availability (HA)` — Designing for continued service during failure. `Failover` shifts work to an alternate node. Off-site redundancy helps with site failures. For the shared-note service, plan synchronized data, spare capacity, and a tested takeover procedure.
- `Scalability` — The ability to handle changing demand. `Resilience (resiliency)` — The ability to cope with and recover from failure.

![Clients use one logical access point in a failover diagram with an active node, a standby at the primary site, and an off-site copy.](../media/unit-01/failover.gif "Trace requests through the same logical access point as service moves to an available node. Follow the local standby and off-site paths separately.")

### 5. Peer-to-peer architectures

- `Peer-to-peer (P2P)` — Participants can both request and provide resources. Peer roles can change with each exchange.
- `Discovery` — Finds peers or copies. A hybrid P2P design can use a central directory for discovery and leave file transfers to peers.

![Peer B asks the directory who has note.txt. The directory identifies Peer A, and the file moves directly between peers.](../media/unit-01/peer-to-peer-exchange.gif "Follow the discovery message on the blue path and the file transfer on the teal path. After receiving the file, Peer B can provide a copy to Peer C.")

- `Distributed capacity` — Available peers can contribute upload capacity. Slow links, offline sources, and coordination costs can limit it.
- `Version conflict` — Independent edits create competing copies. Use version identifiers and conflict-resolution rules.
- `Moderation and trust` — Control participation and sharing. Verify file sources and content. Moderation may be centralized.

### 6. Cloud and deployment models

- `Cloud computing` — Network access to pooled, configurable resources that users can provision and release on demand. Physical equipment supports those resources.
- `Five cloud characteristics` — On-demand self-service (provision directly), broad network access (serve varied clients), resource pooling (share capacity), rapid elasticity (expand or shrink), and measured service (track usage).
- `Public cloud` — Cloud services offered broadly to customers. File permissions still determine who can read the data.
- `Private cloud` — Cloud infrastructure for one organization’s exclusive use. It can run on or off premises.
- `Hybrid cloud` — Integrates distinct clouds, commonly private and public. `Cloud bursting` uses integrated public capacity for peak demand.
- `Multicloud` — Uses services from at least two cloud providers. A deployment can be both hybrid and multicloud.

![Four panels compare public cloud, private cloud on or off premises, integrated hybrid cloud, and multicloud using two providers.](../media/unit-01/cloud-deployment-models.png "Check integration to identify a hybrid cloud and count providers to identify multicloud. One deployment can meet both criteria.")

![A demand-over-time graph and instance slots show capacity scaling as demand rises and falls.](../media/unit-01/cloud-bursting.gif "Watch private instances scale up first. At peak demand, integrated public capacity handles the overflow. Capacity scales back as demand falls.")

### 7. Cloud service models and trade-offs

- `SaaS (Software as a Service)` — Use an application the provider operates.
- `PaaS (Platform as a Service)` — Deploy your application while the provider manages the runtime, OS, and infrastructure.
- `IaaS (Infrastructure as a Service)` — Provision compute, storage, and networking. You manage the guest OS, runtime, and applications.
- `DaaS (Data as a Service)` — Delivers data through a service. This is Lecture 02’s meaning. Desktop as a Service also uses DaaS.
- `XaaS (Everything as a Service)` — Umbrella term for capabilities delivered as services.
- `Shared responsibility` — The provider operates its contracted layers. Customers manage identities, data access, and service configuration, with other duties depending on the model.

![A matrix compares customer and provider responsibilities across on-premises infrastructure, IaaS, PaaS, and SaaS.](../media/unit-01/cloud-service-responsibility.png "Read down each column to see who operates each layer. The service contract sets the exact responsibility split.")

- `Trade-offs` — Cloud can reduce upfront costs and maintenance and support collaboration and scaling. Check ongoing costs, outages, provider dependence, and migration. Plan exports, backups, and restore tests.

### 8. Bare metal, VMs, and containers

- `Bare-metal deployment` — The OS runs directly on the hardware. A Type 1 hypervisor can also run directly on hardware to host VMs.
- `Hypervisor` — Creates and manages VMs and allocates host resources. A `virtual machine (VM)` has its own guest OS and kernel.
- `Container` — Isolated processes packaged with application dependencies. Ordinary Linux containers share the host kernel, reducing overhead and requiring kernel compatibility.
- `Container runtime` — Starts and runs containers on a node. Docker and Podman provide container tooling and engines. LXC provides Linux container tools.
- `Pod` — The smallest deployable unit in Kubernetes. One or more containers run together on a node and share a network context. They can share configured storage.
- `Kubernetes` — Orchestrates workload placement, scaling, and replacement across nodes. In the lecture's startup path, Kubernetes schedules the Pod, the node's kubelet requests the start, and the container runtime executes the containers.

![Stacks compare bare metal, virtual machines with separate guest kernels, containers sharing a host kernel, and Kubernetes Pods across two nodes.](../media/unit-01/virtualization-and-containers.png "Compare which kernel each workload uses. In the cluster panel, Kubernetes places the Pods and each node's container runtime runs their containers.")

## Class Example

### Trace a note locally and across nodes

- To save and print locally, type `HELLO` → edit in RAM → save `note.txt` to SSD → send print data to the printer. The battery, mouse, and printer are inside the chosen boundary. The student and mains source are outside.

![An animated local note trace shows the keyboard, CPU, RAM, display, SSD, printer, and illustrative energy connections.](../media/unit-01/trace-a-note-locally.gif "Track HELLO into working memory, the saved note into the SSD, and the print job to the printer. The amber lines show the assumed power connections in this model.")

- For a client–server save, requests follow laptop → application server → data service. The data service confirms the write before the application returns Saved. In webmail, the browser uses HTTP and server-side code can use SMTP. CGI lets a web server invoke a program.
- In a P2P exchange, a directory helps Peer B find Peer A. A sends `note.txt` to B, which can now supply it to another peer.

### Trace the kernel

- Run separate Linux and Windows VMs when both kernels are required. Notes and search containers inside the Linux VM share that VM’s guest kernel.
- One notes service can use client–server roles, a public cloud deployment, an IaaS management boundary, and VMs with containers as its implementation. Its architecture labels describe four separate design decisions.

## Common Mistakes

### Boundary, core, and storage

- Use the stated boundary. A printer can sit outside the case and still be part of the system. Printing needs that peripheral.
- An execution-only diagram can hide components within the original boundary. Trace energy separately from data. A visible note may still be an unsaved RAM copy.

### Comparing architectures

- Assign roles per request. Client and server programs can run on one machine, and many clients can share one logical service across redundant nodes.
- Classify P2P by who transfers the data. Peers can differ in speed or privileges. Check versions even when filenames match.

### Reading cloud labels and failure claims

- Public cloud describes who can use the service. SaaS describes what they receive. File access follows permissions. Customizing a hosted application’s settings still fits SaaS.
- For hybrid cloud, check integration. For multicloud, count providers. A second provider still needs failover planning. Metering can coexist with subscriptions.
- Use redundancy for component failures and backups for recovery after deletion. Check the service contract for security duties.

### Distinguishing VM, container, and Pod

- Choose the required kernel and isolation model first. A Pod groups containers. Its node’s runtime starts them.
