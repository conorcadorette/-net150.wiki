## Summary
Throughout this lab I learned the basics of configuring routers within a network and how it can be used in conjunction with a switch to properly subnet a network. Through this, I was able to further my understanding of how routers work within a network and why they are an important device to be used within networks.
## Commands, Tools, and Concepts
* Cisco Packet Tracer - In-depth software used for simulating networks developed by Cisco. Contains many types of networking tools and can accurately simulate a network.
* Subnetting - Dividing a network into multiple subnetworks in order to make traffic flow easier. This is typically done via subnet masks.
* show ip route - Shows the IP routing table on a router including all switches or other network devices directly attached.
* netstat - Lists all local connections (i.e. devices directly connected to the PC).
  * -r - Addendum that allows a PC to perform the same task as "show ip route" on routers.
## Problems and troubleshooting
* The "show ip route" command didn't work on PC, this was because it was meant to be "netstat -r".
## Questions
1. How did you connect to a router?
* I connected to a router utilizing copper cables and configuration of each of the devices on the network that allowed me to connect. Firstly, I used copper cables to connect every device on the network together, all PCs to a switch, and all switches to a router. Then, I configured the router by setting each of the switches' ports to a certain IP network (192.168.1.1, 192.168.2.1, 192.168.3.1), following this, I applied each of the computer's an IP address within the designated subnet (192.168.1.2, etc). Following this, all PCs on the network were connected to the router.