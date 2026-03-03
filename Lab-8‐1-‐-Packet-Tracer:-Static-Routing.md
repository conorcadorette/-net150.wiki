## Summary
Throughout this lab, I learned the intricacies of connecting routers to each other and how to set up static routes through this. I learned that on each of the routers that are not directly connected to other networks, a user would have to enter in certain commands.
## Commands, Tools, and Concepts
* Static Routing - Connecting routers statically in the respect where the routers have set IP addresses.
* Dynamic Routing - The routers, instead of being connected manually are instead connected automatically.
* config mode - A mode within the Cisco routers that allows a network engineer to modify settings within a router.
* ip route - A part of static routing within Cisco routers that allows a user to point a router towards a previously undiscovered network via a hop.
* show ip route - Shows the routers and networks connected to a specific router.
## Problems and troubleshooting
No problems or troubleshooting was required
## Questions
1. Explain how to configure static routes so that you can use it as a reference for future labs.
* In static routing, a user must first identify which routers can identify which routers. Once this is discovered a user can then us the ip route command in this format "[IP ADDRESS] [SUBNET MASK] [HOP POINT]" in order to statically route to that specific router. For example, if Router 1 is connected to Router 2 and Router 2 is connected to Router 3, Router 1 could enter in [ROUTER 3 IP ADDRESS] [ROUTER 3 SUBNET MASK] [ROUTER 2 IP ADDRESS] to connect to Router 3.