
Final Exam Study Guide
4 LAN Topologies
Topologies is the network architecture used to interconnect the networking equipment
Bus: Common in original ethernet networks. Use coaxial cables (strings one device to the next).
Pros: Simple, uses less cable
Cons: If the cable breaks, the whole network is down :(

Ring: Not commonly used in traditional LAN’s. Found mostly in factories and specialized networks.
Pros: Every system gets their turn. No collisions and predictable.
Cons: Many systems are often idle, and can be inefficient on ‘bursty’ networks.

Mesh: Network devices are heavily interconnected.
Pros: Highly redundant paths. ‘Fault tolerant’ (network stays up if cable fails).
Cons: Complicated and lots of cabling (expensive). Does not scale well (500+ devices = bad day).

Star: Very common in Modern LAN’s network topology. Uses twisted cable to connect the computers with other network devices.
Pros: cable breaks only affects the node. Nodes don’t have to share cables to the central device.
Cons: Uses a lot of cables. If the central device fails, the network is down.


General definition of a network protocol
Network Protocol: a set of rules for formatting and processing data. A common language for computers. The computers within a network may use different software and hardware; however, the use of protocols enables them to communicate with each other regardless.
Physical Address (aka MAC Address)
The Media Access Control (MAC) address is a string of 0’s & 1’s containing:
6 bytes (48 bits)
Displayed in 12 hexadecimal digits
Ex: 33:c4:d8:90:e2:fb
The first 6 hex. codes are used to indicate the vender of the interface - OUI
The last 6 hex. values are unique numbers assigned by the vendor.
It also provides the information that allows data to reach its destination in the LAN and Layer 2 addressing.
LAN: Local Area Network, interconnects computers within a limited area (residence, school, laboratory, university campus, office building).
Command to view IP configuration in Windows
ipconfig /all
OSI Model and the general role of each of the 7 layers
Open Source Interconnection (OSI) is a network protocol framework that uses 7 layers. Each defines the different stages that data must go through to travel from one device to another over the network.
      Layer                                       Function                                   Examples 
Application (7)
The data the computer is sending/receiving
HTTP , FTP , SMTP  (email)
 Presentation (6)
Compression, encryption, other encoding
ASCII, JPEG
Session (5)
Establishes, manages and terminates session
NFS, SQL
Transport (4) 
Port numbers tell receiver what application the data is for
TCP, UCP 
Network (3) 
IP address of sender and receiver
IP, IPX, Routers 
Data Link (2)*
Defines how packets get onto the media
MAC address, Switches
Physical  (1)*
Physically send the bits over media
NICs, Twisted-pair cable, fiber, Hubs


Role of a "router"
Router: devices that transfer packets between networks. To decide where to send the packets, the router:
Inspects the destination IP’s network ID
Consults its routing table to see where the packet should go
Routing Table: a data table that lists the routes to particular network destinations. Determines where data packets are traveling over the network.
Network Hub:
‘Dumb’ Layer 1 (Physical) devices
Doesn’t inspect packet addresses, just sends all packets out to all ports.
Network Switch
Layer 2 (Data Link) devices
Inspect packets for MAC addresses + keeps track of which MAC addresses are connected to which physical ports.
Switch Tables: Stores MAC addresses and Port information in a table.
Broadcast Domain
Logical division of a computer network, in which all nodes can reach each other by broadcast at the Data Link layer (Layer 2)
The set of all devices that will receive broadcast frames originating from the device within the set.
Bounded by Routers, because routers do not forward broadcast frames.
Default Gateway
A forwarding host to other networks (in most cases, the Internet) when no other route specification matches the destination IP addresses of the packet.
Purpose and function of ARP
Address Resolution Protocol: a Layer 2 protocol that maps Dynamic IP addresses to a permanent physical machine address (MAC) in the LAN.
The host sends an ARP request to all the machines in the broadcast domain
IPv4 Addresses
32-bit number, four 8-bit numbers with dots in between them.
Each 8-bit number is called an octet
Binary IP Address: 10000001101010100001001011011100
Dotted Decimal Form: 129.170.18.220
IPv6 Addresses
128-bit number, 60 byte header. Grouped into eight, 16-bit numbers in hexadecimal. Colons separate each group.
Ex: 69DC : 8864 : FFFF : FFFF : 0000 : 1280 : 8C0A : FFFF
Leading zeros can be omitted. 
Ex:
Old: 3ffe:1900:4545:0003:0200:f8ff:fe21:67cf
New: 3ffe:1900:4545:3:200:f8ff:fe21:67cf
A Double Colon (::) can only be used once in an address to replace fields of zeros. Known as Zero Compression.
Ex: 
Old:   fe80:0:0:0:200:f8ff:fe21:67cf
New: fe80::200:f8ff:fe21:67cf
Network Address Translation (NAT)
Translates one IP space to another.
Role of subnet mask
Defines how many bits are in the Network ID
Network ID: The network the machine lives on
Host ID: Identifies the machine on said network
Simple subnetting

Reserved "private" IP addresses
10.0.0.0 to 10.255.255.255
172.16.0.0 to 172.31.255.255
192.168.0.0 to 192.168.255.255
Using ping to test connectivity
ping
Configure Static Routing
ip route network address subnet mask next-hop IP

Need/Benefit of Routing Protocols
Exchanges routing information with each other
Sends packets to one another about networks and how to access them
IGP vs. EGP Routing Protocols
Interior Gateway Protocol - Processes running on routers within the network
RIP v2 (Routing Information Protocol)
OSPF (Open Shortest Path First)
Exterior Gateway Protocol - Processes running between routers bordering directly connected ISP (Internet Service Provider) networks.
BGP (Border Gateway Protocol)
Scales with large networks
Defines Administrative Boundaries (reachability of prefixes/connects multiple IGPs)
Configuring RIP
router rip
version 2
network connected network to advertise
Benefits and Purpose of VLANs
A group of devices on one or more LANs that are configured to communicate if they are attached to the same wire.
Based off logical, not physical connections
Often associated with specific IP subnets
Because packets cannot send pass directly between different VLANs, a router or Layer 3 Switch is required for those packets to pass.
Simple VLAN configuration
How to create a VLAN on a Switch in Packet Tracer:
Switch Interface > Config > VLAN Database > Enter the VLANs number and name > Add
How to configure an access port on a switch in Packet Tracer:
Switch Interface > select the physical port > dropdown menu on the right > list of added VLANs > input the ones you want access to on the network
How to configure a trunk port on a switch in Packet Tracer:
Switch Interface > ‘Access’ or ‘Trunk’ > VLAN
Wireless Network terms (SSID, Access Point, Channel, WPA2...)
SSID: Service Set Identifier
‘Name’ of the wireless network
Used to identify what wireless data traffic is allowed to connect to the network
Access Point: 
Transmit/receive unit (transceiver) that interconnects data from a wireless LAN (WLAN) to the Wired network.
Connects a wired router, switch, or hub via Ethernet. Projects Wi-Fi signal to a designated area.
Channel: 
Operate primarily at 2.4 GHz frequency
11 channels each 20MHz wide. Total bandwidth of 100MHz available.
Only 3 usable channels: 1, 6, 11
WPA2: 
Provides Authentication and Encryption
Pre-shared key (PSK): Password set for the SSID
Troubleshooting Methodology and 6 Troubleshooting Approaches
Top-down
Bottom-up
Divide and conquer
Follow-the-path
Spot-the-differences
Move-the-problem
Other Notes:
Link State Vectors: 
Every node constructs a map of the connectivity to the network, in the form of a graph, showing which nodes are connected to which other nodes
Distance State Vector:
Determines the best route for data packets based on distance
Solely based on Hops (how many routers between networks)
Access Ports:
Carries traffic from a single VLAN, connects end devices to a switch

Trunk Ports: 
Carries traffic from multiple VLANs - used to connect switches
Will ‘tag’ packets with proper VLAN ID
Traceroute Command:
Traces the path that an IP (Internet Protocol) packet takes to its destination
traceroute IP Address