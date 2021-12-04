## Networking Overview
Networks can be found all around us. A network is two or more devices that have the capability to communicate with one another and share resources. It allows computer users to share files and do many other things. Networks can be divided into major categories based on size and type of network.
* **Personal Area Network (PAN)** : Personal devices that can communicate in close proximity through a wired or wireless network. Using Bluetooth keyboard with  a PC is an example of a PAN
* **Local Area Network (LAN)** : A group of devices that can share resources in a single are like a room or home. The most common type is Ethernet. A LAN can be wired or wireless. The computers in a networked classroom are an example of a LAN
* **Metropolitan Area Network (MAN)** : Connectivity between sites within the same city. A MAN connects multiple LANs. MANs can be wireless or use fiber-optic cable. Multiple college campuses connected in a city are an example
* **Wide Area Network WAN** : Communication between LANs on a large geographical scale. Two remote locations that have connectivity between them as part of the company network are a WAN
* **Wireless LAN (WLAN)** : Access points and wireless devices can be short range
* **Wireless WAN (WWAN)** : Wireless connectivity for larger geographic area using a mix of technologies such as cellular or WiMAX

## Network Topologies
The physical network topology is how the network is wired. 

![Network Topologies](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/14fig06.jpg)

       Figure 14.6 Chapter 14 - Complete CompTIA A+ Guide to IT Hardware and Software, Seventh Edition

## The OSI Model
The OSI Model (Open Systems Interconnect) model is a standard for information transfer across the network. 

![](https://miro.medium.com/max/2400/1*17Zz6v0HWIzgiOzQYmO6lA.jpeg)

[Z3R0 OSI Model](https://int0x33.medium.com/day-51-understanding-the-osi-model-f22d5f3df756)

1. Physical: Defines how bits are transferred and received
2. Data Link: Encapsulates bits into frames
3. Network: Provides path selection between two networks.
4. Transport: Provides the mechanisms for how data is sent, such as reliability and error correction
5. Session: Manages the communication and synchronization between network devices.
6. Presentation: Translates data from one character set to another
7. Application: Provides network services to any software application running on the network.

## The TCP/IP Model
A Network Protocol is a data communication language. TCP/IP is the protocol suite used in networks today, it is the most common network protocol  and is required when accessing the internet. The TCP/IP Model describes how information flows through the computer when TCP/IP -based protocols are used.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/14fig37.jpg)

     Figure 14.37 TCP/IP message formatting - Complete CompTIA A+ Guide to IT Hardware and Software, Seventh Edition

* Application: TCP/IP Baes application layer protocols format data specific for the purpose; equivalent to the application presentation and session layers of the OSI Model.
* Transport: Transport layer protocols add port numbers in the header, sot the computer can identify which application sends the data
* Internet: Sometimes called the internetwork layer, IP is the most common Internet layer protocol
* Network Access: Called link layer in the original RFC, defines how to format the data for the type of network used.


## Network Addressing
Network Adapters normally have two types of addresses assigned:
1. MAC Address: 42-bit number that is unique and burned into a chip located on a NIC and is represented in hexadecimal.
2. IP Address: two types IPv4 and IPv6. IPv4 is the most common IP Addressing used on LANs.

## IP Addressing
An IP Address is broken into 2 parts: a network number and a host address.

Network Number: the portion of an IP address that represents which network the computer is on.
Host Address: Represents the specific computer on the network.

*Subnet Mask: A number that a computer uses to determine which part of the IP address represents the network and which portion represents the hosts.

### Network Troubleshooting

Make sure to identify the device/system not working to fix the issue. There are various different ways to identify the problem and fix it as quick as possible.

## Guiding Questions

**How would you classify Champlain's network (for example, is it a PAN, LAN, or WAN)? Justify your answer.**
Champlains network is a LAN because all computers are generally close to each other.

**Between the OSI and TCP/IP Model, which one seems more useful for describing networks? Justify your answer.**
The OSI Model is more useful for describing networks because it goes more in depth that the TCP/IP model does and as more steps broken down into smaller parts

**Suppose a colleague came to you and said that they could not connect to a website. How might you use some or all of the network tools from this chapter to diagnose the problem?**
First I would make sure that the computer is connected to the internet, ask the user to restart the computer and if that does not work then i will ping the ip for the computer