A brief (one sentence) summary describing what you did in the lab.
- In this lab I created a network using DHCP to dynamically route.

Any commands or instructions that you found useful and will need to use again in the future.
- show ip dhcp pool
- ip dhcp pool [pool name]
- ip dhcp excluded-address [ip address]
- ip dhcp excluded-address [ip address start] [ip address end]
- default-router [ip address]
- network [network address] [subnet mask]

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
- use 2960 switch not a PT switch

Document how to configure a DHCP pool on a Cisco router
- exclude default gateways and ranges that you do not want to be used
- create the default gateway
- create the pool

Document how to set up a sniffer (or two) on a network in Packet Tracer
- Add the sniffer between the router an a switch. If you connect sniffers use copper cross over cable.

What are legitimate reasons a company may set up a sniffer on their organization? Provide at least 2.
- to monitor for abnormal traffic
- Troubleshoot a network