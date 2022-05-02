
Final Exam Study Guide

**Essay Questions**
1. What is the role of a default gateway?
> A default gateway is the IP address of the networking device used to forward data that needs to leave the LAN. the default gateway allows data to enter and exit a LAN. The IP address of a networking device used for the default gateway has to be in the same subnet LAN

2. Briefly Describe how RIP works
> RIP sends the entire routing table. Stands for routing information protocol. RIP uses distance vector to decide which path to send a packet to so it can get to the destination. With RIP each router broadcasts its routing table to their closest neighbors every 30 seconds (noisy). If a router gets updated on a path that is shortes it will update its table to show the length and the next-hop of the shorter path

3. In addition to the network address what 2 other things do you need for a routing table.
> Network Address: The address of a network 
> Subnet Mask: The subnet mask for that network – so it knows how many bits are in the Net ID
> Next Hop: IP address of a neighboring router it can send the packet it to to reach the network
> Interface: Which of the routers own physical interfaces it can send the packet out of to reach the Next Hop



## Topologies
Ring :Not commonly used in traditional LAN’s found mostly in factories and specialized networks
      Pros: every system gets their turn, no collision,s and predictable
     Cons: many systems are often idle and can be inefficient on bursty networks

Bus - Common in original ethernet network. Uses coaxial cables (string one device to the next
     Pros: simple, less cables, less expensive
     Cons: If the cable break the whole network is down

Mesh - when the network devices are heavily interconnected
     Pros: highly redundant paths
     Cons: complicated and lost of cabling which means more money. Not very scalable

Star - most common in modern LANS network topology. Uses twisted cable to connect computers with other network devices
     Pros: cable breaks only affect the node. Nodes don’t have to share cables to the central device.
     Cons: Cons: Uses a lot of cables. If the central device fails, the network is down.

## ipconfig/all
The command ipconfig/all displays all configuration information on each adapter bound by tcp/ip


 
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

**ALL PEOPLE SEEM TO NEED DATA PROCESSING**


## **Role of a router** - get stuff from here to there - getting things to their destination
* Router: device that transfers packets between networks. To decide where to send the packers a router will:
* Inspect the destinations IP’s network ID
* Consults its routing table to see where the packet should go

***
Routing Table: data table that lists the routes to a particular network destination. Determines where the data packets are traveling over the network 

**## **Role of a network hub**** - physical layer, paperweight, no intelligence, amplifiers
* Dumb Layer 1 device (physical device)
* Doesn’t inspect packet address, just sends all packets out all ports

## Switches - use mac addresses
Layer 2 (Data Link Layer) device
* Inspects packets for MAC address and keeps track of which MAC addresses are connected to which physical ports
* Switch tables uses MAC address and port information

## Broadcast domains - everybody that gets a broadcast packet when you send it out, everyone in your IP network
* Logical division of a computer network, in which all nodes can reach each other by broadcast at Layer 2 (Data Link Layer)
* The set of all devices that will receive broadcast frames origination from the device within the set
* Bounded by routers, because routers do not forward broadcast frames

## Default gateway - router on the local area network
* The default gateway is a forwarding host to other network when no other router specification matches the destination IP address of the packet

## ARP - making a map of IP and mac addresses
* Address Resolution Protocol: Layer 2 (Data Link Layer) maps dynamic ip addresses to a permanent physical machine address (MAC) in the LAN.
* The host sends and ARP request to all the machines in the broadcast domain

## Ipv4 address - 32 bit ip address and the subnet mask -> network address
* 32 bits, 4 bytes. Four 8 bit numbers separated by periods (.) 
* Each 8 bit number is an octet ( 4 octets) 
> Binary IP address: 10000001101010100001001011011100
> Dotted decimal form: 129.170.18.220

## IPv6
* 128-bit number, 60 bytes, grouped
* 128-bit number, 60 byte header. Grouped into eight, 16-bit numbers in hexadecimal. Colons separate each group.
* Ex: 69DC : 8864 : FFFF : FFFF : 0000 : 1280 : 8C0A : FFFF
* Leading zeros can be omitted. 
> Ex:
> Old: 3ffe:1900:4545:0003:0200:f8ff:fe21:67cf
> New: 3ffe:1900:4545:3:200:f8ff:fe21:67cf

**Simple subnetting**
**Reserved ip addresses** - 10.anything, 172.16-31.anything, 192.168.anything
* 10.0.0.0 
* 172.16.0.0 - 172.31.255.255
1* 92.168.0.0. - 192.168.255.255

## Ping
Test connectivity between one system and another

Troubleshooting with interconnected LAN

# Configure static routing
* Ip route networkaddress subnetmask nexthopIP

## IGP vs IGEP - internal is all about keeping a network together, external is about connecting commonly own networks to a larger network that you are not in control of.
* IGP - your networks
* IGEP - other peoples networks

## Configure RIP
* Router rip
* Version 2
* Network connected-network-to-advertise

## Benefits and purposes of virtual lans- let you separate a network into logical network groups 
* A group of one or more LAN’s that are configured to communicate if the are attached to the same wire
* Based off of logical connections and not physical
* Often associated with specific ip subnets

## Wireless networking terms, SSID, Access points, WPA2, Channel (only 3 channels are actually useful)
* SSID: service set identifier, name of the wireless network
> Used to identify what wireless data traffic is allowed to connect to the network
> They are like VLANs for wireless LAN’s

* Access Point: transmit and receive (transceiver) that interconnects data from a wireless LAN (WLAN) to the wired Network

* Channel: operates primarily at 2.4 GHz Frequency
> 11 Channels and they all are 20 MHz wide with a total bandwidth of 100 MHz available but only 3 channels are useable (1,6,11)
> 802.11n uses both 2.4 and 5 GHz frequencies

* WPA2
* Provides authentication and encryption
* Pre shared key (PSK): password set for the SSID (Like Champlain PSK requires a password)


Troubleshooting methodology
Ginter troubleshooting tips: Ipconfig, ping, nslookup (8.8.8.8)


Problem: your kitchen light is not working
**Gather info**
> Other lights?


**Analyze**
**Eliminate**
**Hypothesis**
**Testing Hypothesis**
**Solving the problem**


* Top-down approach: find the highest OSI layer that is still working
Bottom-down
* Divide and conquer: try and isolate where the problem is and then use another approach
* Follow the path: start on one side and test the connection as you go along.
* Spot the difference: comparing configurations; software versions, hardware, or other properties
Try and resolve by changing elements.
* Move the problem: physically swap components and compare them



