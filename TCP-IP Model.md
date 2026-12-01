## Layered Models
- A model lets us group related jobs into layers
	- Each layer has a specific role
	- Each layer uses the services of the layer below and provides services to the layer above
- Protocol lives (mostly) at one layer
	- Ex later: IP, TCP, HTTP, etc.
	- Together they form a **stack** of protocols that work as a team (the **network stack**)
- The model is a description, not a law.
	- Different textbooks/courses use slightly different models (4-layer, 5 layer, etc).

![[Pasted image 20261128170256.png]]


![[Pasted image 20261128171001.png]]

## Layer 1: The Physical Layer
- The Physical Layer (Layer 1) sends and receives bits as electrical, optical, or radio signal over the medium.
- Defines things like cables, connectors, signal levels, and link speeds
- Ex: copper UTP cables, fiber-optic cables, Wi-Fi radios and antennas, network interface cards (NICs).
- The physical aspects of transmitting data are very complex
	- Network engineers typically don't have to know the low-level details

## Layer 2: The Local Network Layer (hop-to-hop)
![[Pasted image 20261128193825.png|700]]

- The Local Network Layer (Layer 2) provides hop-to-hop delivery of messages on a local network.
	- A hop is one step along the path between two devices:
		- From one router or host, to the next router or host in the path.
	- Switches don't count as hops: a switch just extends the local network, allowing multiple devices to connect.

- Uses **MAC (Media Access Control)** addresses to identify interfaces
	- **PC1** sends the message to the MAC address of **R1's G1 interface (NIC).**
	- **R1** sends the message to the MAC address of **R2's G1 interface (NIC).**
	- **R2** sends the message to the MAC address of **SRV1's interface (NIC).**

- Protocols at this layer include:
	- Ethernet (IEEE 802.3)
	- Wi-Fi (IEEE 802.11)

## Layer 3: The Internet Layer (IP)

![[Pasted image 20261128194413.png]]

- The Internet layer (Layer 3) provides end-to-end delivery between hosts across multiple networks
	- Internet = internetwork (between networks)
- Routers operate mainly at this layer, using the message's destination IP address to forward the message toward its final destination host.
- Protocols at this layer include:
	- IP (IPv4, IPv6)
	- ICMP (Internet Control Message Protocol)

## Layer 4: The Transport layer (Port)
![[Pasted image 20261128195047.png]]
- The ==🟡**Transport layer**== (layer 4) provides end-to-end communication between application processes.
	- Also called "process-to-process" or "service-to-service"
- Uses ==🟡**port numbers**== to identify the processes on each host
	- When the web-client on PC1 wants to send a request to the web server running on SRV1, it addresses the message to port 80
- Runs mainly on the communicating hosts (PC1 and SRV1); routers normally operate based on IP (Layer 3), not on Transport-layer information
- Protocols at this layer include:
	- UDP (User Datagram Protocol): simple and efficient
	- TCP (Transmission Control Protocol): More robust features beyond basic message addressing
## Layer 5: The Application Layer
![[Pasted image 20261128195531.png]]
- The Application layer (Layer 5) is where network communications meet applications
	- Usually called Layer 7 (more info on that layer...)
- Defines how application processes format, send, and interpret data
- Protocols at this layer define message formats and rules for specific tasks, such as:
	- Browsing web pages (HTTP/HTTPS)
	- Transferring files (FTP, TFTP)
	- Sending/receiving email (SMTP, POP3, IMAP)
- Network infrastructure devices (router, switches) don't care about Application-layer details.
	- They just move messages across the network.
	- Only the communicating hosts interpret the data.


## Encapsulation & Decapsulation
- The Application layer prepares the data to be sent over the network
- As the message moves down the stack, each layer encapsulates the data with a header including the information needed for that layer.
	- Source and destination addresses (port numbers, IP addresses, MAC addresses), etc.
	- Layer 2 also adds a trailer that the receiving device uses to check for transmission errors.
- The Physical layer transmits the bits as signals over the physical medium
	- The L2 header is transmitted first, and the L2 trailer is transmitted last![[Pasted image 20261128200136.png]]
		Encapsulation ^ => Tags on header from each layer as it moves down the stack

### Decapsulation
![[Pasted image 20261128200251.png]]

## Protocol data units
- At each stage in the encapsulation/decapsulation process, there is a name given to the message:
	- The combination of data and a L4 header is called a **segment (TCP) or datagram (UDP).**
		- TCP creates segments, UDP creates datagrams
	- The combination of a segment/datagram and a L3 header is called a **packet.**
![[Pasted image 20261128201443.png|386]]

- The combination of a packet and a L2 header/trailer is called a **frame.**
	- This is what is actually sent over the wire.

- We can use alternative names to describe the message at each stage: **protocol data unit (PDU)**
	- A segment or datagram is a **Layer 4 PDU (L4PDU)**
	- A packet is a **Layer 3 PDU (L3PDU)**
	- A frame is a **Layer 2 PDU (L2PDU)**

- The contents of each PDU (everything encapsulated by that layer's header/trailer) are called the **payload.**
	- A **segment** or **datagram's** payload is the **application data.**
	- A **packet's** payload is a **segment** or **datagram**
	- A **frame's** payload is a **packet.**

## Adjacent-layer interaction
Each layer provides a service to the layer above it, and is serviced by the layer below it (**adjacent-layer interaction**)
- **Layer 4** provides a service to **Layer 5** by delivering data to the correct application using port numbers
- **Layer 3** provides a service to **Layer 4** by delivering segments/datagrams to the correct destination host using IP addresses.
- **Layer 2** provides a service to **Layer 3** by delivering packets to the next hop using MAC addresses.
- **Layer 1** provides a service to **Layer 2** by sending and receiving frames as electrical, optical, or radio signals.![[Pasted image 20261128202706.png]]

## Same-layer interaction
- Each layer communicates with the same layer on other devices (same-layer interaction).
![[Pasted image 20261128202826.png]]

## Separation of layers
- Each layer has its own job and provides a specific service to the layers above.
	- The layers are modular
- As long as each layer keeps its "contract" with the other layers, we can improve or replace protocols at different layers without redesigning everything
- That flexibility is one of the main benefits of a layered model.


## The OSI model
- TCP/IP development started in the 1970s
- In the late 1970s and 1980s, ISO designed a 7-layer **Open Systems Interconnection (OSI) model** and a matching protocol suite
	- Goal of OSI: Create vendor-neutral networking standards that could unify existing proprietary stacks and potentially replace TCP/IP
- Governments, including the US, promoted OSI as the preferred/recommended stack for new deployments
- OSI protocols ended up being late and complex, and never gained the same deployments as TCP/IP
	- TCP/IP "won" in the real world, although some OSI technologies are still used
- Today, almost all real networks use TCP/IP, but the 7-layer OSI model survives as a reference/teaching model and a common way to talk about "layers"
- Most networking resources use a 5-layer model like the one covered in this video, but with names from the OSI model
	- That is why the TCP/IP Application layer is often called **Layer 7**

![[Pasted image 20261128204015.png|464]]