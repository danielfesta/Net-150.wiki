LAN - Devices on LAN only communicate NIC to NIC
- layer 2 broadcasts with all FFs in the destination MAC address = all 1s

Hubs are Layer 1 devices
- only checks for active connection and does not check where it is supposed to go
- forwards packets to al connected ports

LAN Devices-Switches: 
- Switches connect devices
- They check who the packet is intended for

Switch Lookup Tables:
-CAM table
-MAC table

<img width="597" height="301" alt="image" src="https://github.com/user-attachments/assets/21c19010-ef5a-4f98-8cdf-05982c2a0378" />

Switches Build tables
- Switches act as hubs until a table is built
- checks mac addresses an intended target to build a table
<img width="738" height="414" alt="image" src="https://github.com/user-attachments/assets/bc393f95-514f-4a19-9018-19dcba7cb961" />

Switches broadcast to each computer on the network if it is from a new computer.

Switches:
-Layer 2 device
-MAC address tables - filter or flood ethernet frames
-Flood - ethernet broadcasts and unknown unicasts
-Unicast- Destination MAC address not in MAC address table

Address resolution protocol:
-Computers only know IP addresses, but NIC only picks up packets with their MAC addresses

ARP:
- Broadcasts for a matching ip and MAC
- ARP Cache - stores recently resolved ip addresses
