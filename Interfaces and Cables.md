## Ethernet
- Ethernet is a collection of network protocols/standards
- For the purpose of this lesson,. we will focus on types of cabling as defined by Ethernet standards


## Bits and Bytes
1
0

Speed is measured in bits per second (Kbps, Mbps, Gbps, etc), not bytes per second

1 kilobit (Kb) = 1,000 bits
1 megabit (Mb) = 1,000,000 bits
1 gigabit (Gb) = 1,000,000,000 bits
1 terabit (Tb) = 1,000,000,000,000 bits (one trillion bits)

## Ethernet Standards
- Defined in the IEEE 802.3 standard in 1983
- IEEE = Institute of Electrical and Electronics Engineers

![[Pasted image 20261127205953.png]]

** MEMORIZE THE ABOVE ^^ 

BASE = refers to baseband signaling
T = twisted pair (more on that soon!)


UTP Cables
Unshielded Twisted Pair![[Pasted image 20261127210248.png]]

10Base-T = 2 Pairs
100BASE-T = 2 Pairs

1000BASE-T = 4 pairs (8 wires)
10GBASE-t = 4 pairs (8 wires)

![[Pasted image 20261127210446.png]]PC - Switch


![[Pasted image 20261127210549.png]]
Switch - Router
Straight-through cable

![[Pasted image 20261127210810.png]]
Router - Router
Crossover cable

![[Pasted image 20261127210835.png]]

## Auto-MDI
- Modern networking devices include a feature call auto-mdi. Auto-MDI allows devices to auto-detect and adjust which pins to transmit/receive data



![[Pasted image 20261127211033.png]]
Each pair is bidirectional 


## Fiber-Optic Connections

### Multimode Fiber
- Core diameter is wider than single-mode fiber
- Allows multiple angles (modes) of light waves to enter the fiberglass core
- Allows longer cables than UTP, but shorter cables than single-mode fiber
- Cheaper than single-mode fiber (due to cheaper LED-based SFP transmitters)

## Single-Mode fiber
- Core diameter is narrower than multimode fiber
- Light enters at a single angle (mode) from a laser-based transmitter
- Allows longer cables than both UTP and multimode fiber
- More expensive than multimode fiber (due to more expensive laser-based SFP transmitters)
![[Pasted image 20261128161431.png]]

## UTP vs Fiber Optic
## UTP:
- Lower cost than fiber-optic
- Shorter maximum distance than fiber-optic (~100m)
- Can be vulnerable to EMI (Electromagnetic Interference)
- RJ45 ports used with UTP are cheaper than SFP ports
- Emit (leak) a faint signal outside of the cable, which can be copied (=security risk)
## Fiber-Optic
- Higher cost than UTP
- Longer maximum distance than UTP
- No vulnerability to EMI
- SFP ports are more expensive than RJ45 ports (single-mode is more expensive than multimode).
- Does not emit any signal outside of the cable (=no security risk)