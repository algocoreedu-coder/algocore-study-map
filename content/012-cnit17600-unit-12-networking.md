# CNIT 17600 · Unit 12 — Networking

Follow a catalog request from an application through TCP, IPv4, and Ethernet. Keep the endpoints, the next hop, and the byte count at each layer visible throughout the trace.

## Key Concepts

### 1. Networks, links, and switching

- SAGE carried digitized radar reports over telephone links to direction centers. The `1965` TX-2 to Q-32 experiment linked two computers. In `1969`, ARPANET began with four research sites at UCLA, SRI, UCSB, and Utah. ARPANET moved from NCP to TCP/IP in `1983`. NSFNET began linking research centers in `1986` through campus, regional, and backbone networks. ARPANET retired in `1990`.
- A network path can contain several links and forwarding nodes. A geographic map shows site locations, and a logical map shows connections. On the lecture's 1975 ARPANET maps, look for NORSAR in Norway, Purdue's PDP-11 host, and the jagged symbol for a satellite circuit. On the NSFNET map, use the legend to distinguish T3 backbone links from T1 circuits.
- A `protocol` defines formats and behavior. `Circuit switching` reserves capacity for a connection. `Packet switching` shares capacity by forwarding packets from different flows in successive turns, with possible queues. A packet carries payload and protocol-specific control information. Some protocols place a check in a trailer.
- Copper and fiber guide electrical and optical signals. Radio carries signals through free space. Apply the simplex, half-duplex, full-duplex, point-to-point, and multipoint terms from Unit 8 to the specific network link. For one flow, the slowest link bounds the sustained rate before other limits. Serialization time on a link is `bits ÷ bit rate`.
- TCP handles reliable, ordered byte delivery. Authentication checks an endpoint's identity, and encryption protects confidentiality. TLS can supply server authentication and protect data in transit for an application over TCP.

![A connection reserves capacity in a circuit-switched example. Packets share the link in the other example.](../media/unit-12/circuit-versus-packet-switching.gif "Identify how each approach allocates the link while users send data or remain idle.")

![Historical milestones and examples of geographic and logical network maps.](../media/unit-12/network-history-and-maps.png "Determine whether each map shows physical location or communication relationships.")

![Network link media and the quantities used to describe how much data can be carried.](../media/unit-12/links-media-and-rates.png "Identify the limiting link for one flow and state the unit of the quoted rate.")

### 2. Layer roles and encapsulation

- OSI splits communication into seven layers. `Application` supplies network services such as HTTP. `Presentation` covers representation, compression, and encryption, as illustrated by TLS record protection. `Session` covers dialogue state and sequencing, as illustrated by SMB session setup. These functional examples fit within the application grouping of the TCP/IP teaching model.
- `Transport` serves application endpoints with units such as TCP segments or UDP datagrams. `Network` uses logical IP addresses to forward packets across links. `Data Link` carries frames over one local link. A physical-layer interface (`PHY`) specifies signaling, symbol mapping, and timing for its medium. The course uses a five-layer TCP/IP teaching model. The RFC 1122 four-layer view groups Data Link and Physical as Link.
- At the sender, transport adds its header to application data, IP adds a header for network delivery, and Ethernet adds local addresses and a frame check. The physical interface sends the encoded bits. At the receiver, the Ethernet Type field identifies IPv4, the IPv4 Protocol field identifies the transport protocol, and the transport destination port helps select the receiving endpoint.
- Examples by layer include HTTP, DNS, DHCP, SSH, or RPC at Application, TCP/UDP/SCTP at Transport, IPv4/ICMP/OSPF at Internet, and Ethernet/Wi-Fi/PPP at Data Link. Bridges, VLANs, and STP act on link-layer delivery or topology. DHCP configures host settings over UDP. ARP resolves an IPv4 next hop to a local link address.

![A kiosk request receives TCP, IPv4, and Ethernet headers on the sender side and is unpacked on receipt.](../media/unit-12/encapsulation-and-demultiplexing.gif "Follow what each sender layer adds and how the receiver chooses the next layer.")

![OSI, the course's five-layer model, and the RFC 1122 grouping aligned by function.](../media/unit-12/network-layer-models.png "Match responsibilities across the models before comparing names or layer counts.")

### 3. Ethernet and frame boundaries

- The MAC sublayer defines local access and delivery. Legacy shared half-duplex Ethernet can detect collisions and retry after backoff. Switched full-duplex links carry both directions simultaneously. In classic IEEE 802.2 `LLC`, Type 1 is unacknowledged connectionless service. Type 2 is connection-mode with sequencing, flow control, and recovery. Type 3 is acknowledged connectionless service.
- A conventional untagged Ethernet MAC frame has `6` destination MAC bytes, `6` source MAC bytes, a `2`-byte Length/Type field, `46–1,500` bytes of data and padding, and a `4`-byte FCS carrying a CRC. Count `64–1,518` bytes from destination MAC through FCS. The `7`-byte preamble and `1`-byte SFD precede that boundary. Ethernet can discard a bad FCS, and Wi-Fi can retry on a link. TCP recovery is end to end.

![An Ethernet diagram labels the MAC frame and adjacent physical-link fields.](../media/unit-12/ethernet-frame-boundaries.png "Choose the boundary before counting frame bytes or estimating transmission time.")

### 4. IPv4 delivery and fragmentation

- IPv4 provides best-effort datagrams. A prefix identifies the network portion of an address. The routing table selects an outgoing link and next hop. On the local LAN, ARP resolves the destination IPv4 address. For the remote server in the lecture, it resolves the default gateway first. Each router builds a frame for its next link. The IP source and destination stay fixed in the lecture's trace, and a router reduces `TTL` and updates the IPv4 header checksum.
- The `IHL` counts 32-bit words. Values `5–15` give `20–60` header bytes. `Total Length` counts header plus payload in bytes, up to `65,535`. The header also carries Version, DS field, Identification, Flags, Fragment Offset, TTL, Protocol, an IPv4 header checksum, the addresses, and any options and padding.
- When a packet exceeds an outgoing `MTU`, fragmentation can occur when `DF = 0`. Fragments share Identification. `MF` indicates more fragments follow, and offsets count 8-byte units into the original payload. The final destination reassembles the packet. If `DF = 1` and the packet exceeds the MTU, the router drops it and normally returns an ICMP error.

![IPv4 header fields illustrate bytes, header-length words, and fragment-offset units.](../media/unit-12/ipv4-header-fields-and-lengths.png "Read the unit of each field before computing a header length or fragment position.")

### 5. Transport services and ports

- `TCP` provides a reliable, ordered byte stream across a connection. `UDP` sends connectionless, best-effort datagrams. Applications supply any required delivery acknowledgments or ordering. `SCTP` provides reliable messages in an association, ordered per stream by default, with multiple streams and support for multiple addresses. Choose the service by delivery requirements, data units, and application behavior.
- TCP tracks sequence numbers in each direction. A sequence number identifies the first payload byte in a data segment. A valid acknowledgment gives the next byte expected in the peer's stream. TCP can retransmit when loss is inferred, and the receive window advertises how much data the receiver can accept. `SYN` starts the sequence space, `FIN` closes one sending direction, and `RST` resets a connection.
- TCP `Data Offset` counts 32-bit words and the base header is `20` bytes. Read ports, sequence and acknowledgment numbers, flags, window, checksum, urgent pointer, and optional fields at their own positions. The lecture's eight flag bits are `CWR`, `ECE`, `URG`, `ACK`, `PSH`, `RST`, `SYN`, and `FIN`. `ACK` makes the acknowledgment field meaningful, `URG` makes the urgent pointer meaningful, and `PSH` requests prompt delivery.
- A socket gives an application access to a transport endpoint. A TCP connection is identified by source IP, source port, destination IP, and destination port. The 16-bit port space has system `0–1023` (port `0` reserved), user `1024–49151`, and dynamic or private `49152–65535` ranges.
- Common service values in the lecture include HTTP `80/TCP`, HTTPS `443/TCP` or HTTP/3 over QUIC on `443/UDP`, alternate HTTP `8080/TCP`, SSH `22/TCP`, and Telnet `23/TCP`. FTP uses `21/TCP` for control and commonly source port `20/TCP` for active-mode data. SMTP uses `25/TCP`, POP3 `110/TCP`, and DNS `53/UDP` or `53/TCP`.
- Typical NetBIOS uses are `137/UDP` for names, `138/UDP` for datagrams, and `139/TCP` for sessions. Kerberos uses `88/TCP or UDP` for KDC requests and `464/TCP or UDP` for password change or set. RADIUS uses `1812/UDP` for access and `1813/UDP` for accounting. Services can be configured to use different ports.

![The TCP header places ports, sequence and ACK numbers, flags, and receive window in distinct fields.](../media/unit-12/tcp-header-and-flags.png "Match each field to an endpoint, a byte position, a control action, or a flow-control value.")

![Transport service properties, sockets, and port ranges provide different information about a connection.](../media/unit-12/transport-services-and-port-ranges.png "Choose a transport by its behavior and use the port to identify the application endpoint.")

![Lecture service examples pair port numbers with TCP or UDP.](../media/unit-12/common-service-ports.png "Name the transport protocol when citing a port.")

## Class Example

### Follow the kiosk's next hop

- Kiosk `192.0.2.10/24` reaches local printer `192.0.2.30` by resolving the printer itself with ARP. For server `198.51.100.20`, the kiosk resolves gateway `192.0.2.1`. The first frame is `K-MAC → R-A-MAC`. The router forwards with `R-B-MAC → S-MAC` and lowers TTL from `64` to `63`. The IP packet still addresses `192.0.2.10 → 198.51.100.20`.
- For a `1,500`-byte unit over `100 Mb/s` and `20 Mb/s` links, the second link bounds the sustained flow. Its serialization time is `12,000 ÷ 20,000,000 s = 0.60 ms`.

![A kiosk resolves a next-hop MAC address and forwards a packet toward a remote server.](../media/unit-12/kiosk-next-hop.gif "Track the forwarding decision and compare the current-link MAC addresses with the packet's IP destinations.")

### Compute lengths at separate boundaries

- A `44`-byte IPv4 packet needs `2` pad bytes in the Ethernet data field. The MAC frame is `14 + 44 + 2 + 4 = 64` bytes. Counting preamble and SFD gives `72` bytes before the interpacket gap. IPv4 still reports `44` bytes.
- For IPv4 `IHL = 6` and `Total Length = 84`, the header is `24` bytes and payload is `60`. With a `2,000`-byte packet, `20`-byte header, `1,500`-byte MTU, and `DF = 0`, send `1,480` data bytes in the first fragment and `500` in the second. Their total lengths are `1,500` and `520`. Offsets are `0` and `185`, and `MF` is `1` then `0`.

![A 2,000-byte IPv4 packet is divided into fragments for a 1,500-byte MTU when fragmentation is permitted.](../media/unit-12/ipv4-fragmentation-1500-mtu.gif "Check which bytes count toward the MTU, then compute offsets in their stated units.")

### Open a TCP connection and count data bytes

- The kiosk opens `51514 → 443` with `SYN Seq 1000`. The server returns `SYN + ACK Seq 7000, Ack 1001`. The kiosk sends `ACK Seq 1001, Ack 7001`. Each SYN consumes one sequence number. A second kiosk connection can use client port `51515` to the same server endpoint.
- The kiosk then sends `20` bytes starting at sequence `1001`. The data spans bytes `1001–1020`. The server sends `Ack 1021` for the next expected kiosk byte and keeps a separate sequence space for its own sends.

![A TCP connection opens and exchanges data while sequence and acknowledgment numbers change.](../media/unit-12/tcp-connection-and-byte-count.gif "Interpret each ACK as the next byte expected in the other direction's stream.")

## Common Mistakes

### Keep the layer and reference point visible

- Label the application message, transport unit, IP packet, and link frame separately. For a remote destination, resolve the link address of the next hop. Use the destination IP to trace the end-to-end route and the destination MAC for the current link.
- Tie each header field to its units. Ethernet padding supports a link minimum. IPv4 IHL and TCP Data Offset count 32-bit words. IPv4 fragment offsets use 8-byte units. Check whether a frame question includes the preamble and SFD.

![A networking checklist pairs packet and frame quantities with layers and observation points.](../media/unit-12/network-layer-and-reference-checklist.png "Say where the observation occurs before interpreting an address, length, or rate.")

### Track transport and security separately

- Read an ACK as the next expected byte in the other endpoint's stream. Identify TCP connections by all four endpoint fields, and interpret a port within its transport protocol. Evaluate ordered delivery, authentication, and confidentiality as separate properties.
