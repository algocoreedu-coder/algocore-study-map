# CNIT 17600 · Unit 1 — Systems Architecture

Review 01 Basic Systems Architecture and 02 Distributed Systems Architecture across the full 141-slide lecture. Slides 140–141 list references.

## Key Concepts

### 1. Systems and boundaries (slides 3–16)

- `System` — Linked components working together as a unit.
- `System boundary` — The line defining what the model includes.
- `Environment` — Everything outside the chosen boundary.
- `System architecture` — The organization, connections, interactions, and operating constraints of a system.
- `Interface` — A point of interaction between components or with the environment.

### 2. Execution and peripherals (slides 17–36)

- `Simplified execution core` — Processor, working memory, and power for an already-loaded program and its data.
- `Processor (CPU)` — Executes program instructions.
- `Main memory (primary storage)` — Holds working instructions and data.
- `Volatile memory` — Loses its contents without power. Typical RAM is volatile.
- `Power` — Supplies energy for hardware to operate.
- `Persistent secondary storage` — Retains saved data without power, as an SSD does.
- `Peripheral` — A component beyond the selected core that supports input, output, storage, graphics, audio, or networking.

### 3. Human–computer interaction (slides 37–52)

- `HCI` — How people give input and receive output or feedback.
- `Input` — Data or commands sent to the system through a keyboard, mouse, touch sensor, microphone, or other input method.
- `Output` — Results or feedback from the system, such as a screen image, printout, or sound.
- `Touchscreen` — Touch sensor for input, display for output.
- `Punched card` — Input when read, output when produced.
- `Early interfaces` — DIP switches set inputs or settings. Dials and levers adjusted operations. Cranks could supply power or control, and bells or buzzers signaled events.

### 4. Distributed systems and client–server (slides 53–70)

- `Distributed system` — Multiple nodes cooperating on a task, with potentially different roles or workloads.
- `Client` — A program that sends a request. A `server` handles it and returns data, confirmation, or an error.
- `Logical tier` — A responsibility in the service chain. A tier can span multiple machines.
- `Centralized service` — One logical access point for permissions, backups, and an authoritative version. Coordinate edits and plan capacity.
- `High availability (HA)` — Designing for continued service during failure. `Failover` shifts work to an alternate node. Off-site redundancy helps with site failures.
- `Scalability` — The ability to handle changing demand. `Resilience (resiliency)` — The ability to cope with and recover from failure.

### 5. Peer-to-peer architectures (slides 71–86)

- `Peer-to-peer (P2P)` — Participants can both request and provide resources. Peer roles can change with each exchange.
- `Discovery` — Finds peers or copies. A hybrid P2P design can use a central directory for discovery and leave file transfers to peers.
- `Distributed capacity` — Available peers can contribute upload capacity. Slow links, offline sources, and coordination costs can limit it.
- `Version conflict` — Independent edits create competing copies. Use version identifiers and conflict-resolution rules.
- `Moderation and trust` — Control participation and sharing. Verify file sources and content. Moderation may be centralized.

### 6. Cloud and deployment models (slides 87–103)

- `Cloud computing` — Network access to pooled, configurable resources that users can provision and release on demand. Physical equipment supports those resources.
- `Five cloud characteristics` — On-demand self-service (provision directly), broad network access (serve varied clients), resource pooling (share capacity), rapid elasticity (expand or shrink), and measured service (track usage).
- `Public cloud` — Cloud services offered broadly to customers. File permissions still determine who can read the data.
- `Private cloud` — Cloud infrastructure for one organization’s exclusive use. It can run on or off premises.
- `Hybrid cloud` — Integrates distinct clouds, commonly private and public. `Cloud bursting` uses integrated public capacity for peak demand.
- `Multicloud` — Uses services from at least two cloud providers. A deployment can be both hybrid and multicloud.

### 7. Cloud service models and trade-offs (slides 104–119)

- `SaaS (Software as a Service)` — Use an application the provider operates.
- `PaaS (Platform as a Service)` — Deploy your application while the provider manages the runtime, OS, and infrastructure.
- `IaaS (Infrastructure as a Service)` — Provision compute, storage, and networking. You manage the guest OS, runtime, and applications.
- `DaaS (Data as a Service)` — Delivers data through a service. This is Lecture 02’s meaning. Desktop as a Service also uses DaaS.
- `XaaS (Everything as a Service)` — Umbrella term for capabilities delivered as services.
- `Shared responsibility` — The provider operates its contracted layers. Customers manage identities, data access, and service configuration, with other duties depending on the model.
- `Trade-offs` — Cloud can reduce upfront costs and maintenance and support collaboration and scaling. Check ongoing costs, outages, provider dependence, and migration. Plan exports, backups, and restore tests.

### 8. Bare metal, VMs, and containers (slides 120–139)

- `Bare-metal deployment` — The OS runs directly on the hardware. A Type 1 hypervisor can also run directly on hardware to host VMs.
- `Hypervisor` — Creates and manages VMs and allocates host resources. A `virtual machine (VM)` has its own guest OS and kernel.
- `Container` — Isolated processes packaged with application dependencies. Ordinary Linux containers share the host kernel, reducing overhead and requiring kernel compatibility.
- `Container runtime` — Starts and runs containers on a node. Docker and Podman provide container tooling and engines. LXC provides Linux container tools.
- `Pod` — The smallest deployable unit in Kubernetes. One or more containers run together on a node and share a network context. They can share configured storage.
- `Kubernetes` — Orchestrates workload placement, scaling, and replacement across nodes. The node’s runtime executes the containers.

## Class Example

### Trace a note locally and across nodes

- To save and print locally, type `HELLO` → edit in RAM → save `note.txt` to SSD → send print data to the printer. The battery, mouse, and printer are inside the chosen boundary. The student and mains source are outside.
- For a client–server save, requests follow laptop → application server → data service. The data service confirms the write before the application returns Saved. In webmail, the browser uses HTTP and server-side code can use SMTP. CGI lets a web server invoke a program.
- In a P2P exchange, a directory helps Peer B find Peer A. A sends `note.txt` to B, which can now supply it to another peer.

### Trace the kernel

- Run separate Linux and Windows VMs when both kernels are required. Notes and search containers inside the Linux VM share that VM’s guest kernel.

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

## Self-Check

### Question 1 · Recall

Name the three roles in the simplified execution core. Which storage holds a successfully saved note after power-off?

> The processor executes instructions. Working memory holds instructions and data. Power enables operation. The saved copy remains on persistent secondary storage, such as the SSD.

### Question 2 · Apply

A school integrates private and public clouds. It deploys its own app on a managed runtime and OS. The app accepts Save from laptops and requests a write from a data service. Name the deployment model, the service model, and the app’s two roles.

> Hybrid deployment and PaaS. The app is a server to laptops and a client of the data service. The school manages the app and student access.

## Homework

### Design a shared notes system

- Sketch the path from laptop input to a saved class note. Label the boundary, requests, and responses.
- Pick client–server or P2P for a frequently edited official note. Name a cloud deployment model, a service model, and an execution option. Give one reason for each choice.
