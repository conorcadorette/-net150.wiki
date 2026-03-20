## Summary
In this lab, I was able to learn how to use the Open Shortest Path First (OSPF) protocol to configure a routing table dynamically on any size network. This helps me understand a different method to run dynamic routing on a network as opposed to RIP v2.
## Commands, Tools, and Concepts
* Open Shortest Path First - A dynamic routing protocol which prioritizes the shortest possible route within a dynamic routing scheme. This utilizes something known as a wildcard mask.
* Wildcard mask - This is a subnet mask but all 1s are replaced with 0s and vice versa.
* Cisco Packet Tracer - A network modelling software which allows a user to simulate a real network utilizing real life networking devices and concepts.
## Problems and troubleshooting
No troubleshooting was necessary.
## Prompts and Questions
1. How to configure OSPF in Cisco Packet Tracer?
* A user configures OSPF in Cisco Packet Tracer by entering into each router and entering the configuration mode by entering "enable" and then "config terminal". Once doing this, a user would then enter into the CLI "router ospf 1". The user would then enter into the router any router that isn't directly connected to the router in question alongside it's wildcard mask and area. An example of this command would be "network [DESIRED IP ADDRESS] [WILDCARD MASK] area [AREA #]. Once this is repeated on all routers, OSPF would be enabled on the network.