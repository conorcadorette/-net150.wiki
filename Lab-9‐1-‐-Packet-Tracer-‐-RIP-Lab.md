## Summary
In this lab, I was able to learn how to use the Router Information Protocol (RIP v2) to configure a routing table dynamically on small networks. This helps me understand the concept of dynamic routing better as I was previously only aware on how to utilize static routing.
## Commands, Tools, and Concepts
* RIP v2 - Protocol within dynamic routing wherein routers share routing tables with each other by sending packets with all routes they have stored. This works on networks up to 15 hops before failing.
* Cisco Packet Tracer - A network modelling software which allows a user to simulate a real network utilizing real life networking devices and concepts.
## Problems and troubleshooting
No troubleshooting needed.
## Prompts and Questions
1. How to configure RIP v2 in Cisco Packet Tracer?
* A user can configure RIP v2 on a router by entering into the command line interface, typing "enable" to enter into admin mode, then typing "config terminal" to enter into the configuration mode, then type "router rip" to enter into the routing table's interface. Once here, the user must type in "version 2" to specify it wants to use RIP v2 as opposed to standard RIP. Then, it must add in any networks it is aware of and then replicate this process on any other router on the network.