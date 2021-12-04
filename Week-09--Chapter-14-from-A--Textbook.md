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