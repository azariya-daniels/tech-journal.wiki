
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


Role of a router - get stuff from here to there - getting things to their destination
* Router: device that transfers packets between networks. To decide where to send the packers a router will:
* Inspect the destinations IP’s network ID
* Consults its routing table to see where the packet should go

***
Routing Table: data table that lists the routes to a particular network destination. Determines where thd data packets are traveling over the network 
