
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