![[Pasted image 20261128230342.png]]

## Ethernet Frame
Preamble | SFD | Destination | Source | Type | FCS
![[Pasted image 20261128230440.png]]

## Preamble & SFD
- Preamble
	- Length: 7 bytes (56 bits)
	- Alternating 1's and 0's
	- 10101010 * 7
	- Allows devices to synchronize their receiver clocks
- SFD
	- Length: 1 byte (8 bits)
	- 10101011
	- Marks the end of the preamble, and the beginning of the rest of the frame

## Destination & Source
- Indicate the devices sending and receiving the frame
- Consist of the destination and source 'MAC address'
- MAC = Media Access Control
- = 6 byte (48-bit) address of the physical device


## Type / Length
- 2 byte (16-bit) field
- A value of 1500 or less in this field indicates the LENGTH of the encapsulated packet (in bytes)
- A value of 1536 or greater in this field indicates the TYPE of the encapsulated packet (usually IPv4 or IPv6), and the length is determined via other methods
- IPv4 = 0x0800 (hexadecimal) | IPv6 = 0x86DD (hexadecimal)
	(2048 in decimal)                    (34525 in decimal)
	

## Frame Check Sequence (FCS)
- Frame Check Sequence
- 4 bytes (32 bit) in length
- Detects corrupted data by running a 'CRC' algorithm over the received data
- CRC = 'Cyclic Redundancy Check'
- ![[Pasted image 20261129231459.png]]
- 26 Bytes total

## MAC Address
- 6-byte (48-bit) physical address assigned to the device when it is made
- AKA 'Burned-in Address' (BIA)
- Is globally unique
- The first 3 bytes are the OUI (Organizationally Unique Identifier), which is assigned to the company making the device
- The last 3 bytes are unique to the device itself
- Written as 12 hexadecimal characters

## Decimal
0, 1,2,3...10

## Hex
0, 1, 2, 3...9, A, B C, D, E, F
           10 11

![[Pasted image 20261129233120.png]]
Unknown Unicast frame. The switch does not know where PC2 is (not in the MAC address table)

Solution: Flood the frame. Sends the packet out to multiple PCs
![[Pasted image 20261129233311.png]]
Unknown Unicast frame (when MAC address is not known in the MAC address table)
Known Unicast frame (when MAC is known in the MAC address table)

Dynamic MAC addresses are removed from the MAC address table after 5 minutes of inactivity
![[Pasted image 20261129233549.png]]

