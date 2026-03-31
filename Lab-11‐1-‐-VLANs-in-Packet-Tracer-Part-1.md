## Summary
I was able to learn how to set up VLANs in the Cisco Packet Tracer software which will allow me the ability to set up VLANs in real life networking environments in the future.
## Commands, Tools, and Concepts
* VLANs - Virtual LANs, these are separate domains that are connected to the same switch that can't see each other for security reasons. This is especially useful in a company where there are people that need to be on different networks who are on the same floor as others who are on another different network. In other words, if a subdivision needs a private network, VLANs allow only those in that subdivision to access the resources on that network without the need of a second (or third or fourth or so on) switch. 
* Access port - An access port is the port in which only one VLAN is able to be on. This is typically used in network connections to PCs.
* Trunk port - A trunk port is the port in which multiple VLANs are able to be on. This is typically used in network connections to other switches to connect multiple switches with VLANs together.
## Problems and troubleshooting
* There were originally steps referring to saving the NVRAM within the router. This step was not needed in the lab and was removed by the professor.
## Prompts and Questions
1. How to create VLANs on a switch
* In order to create VLANs on a switch, a user needs to first set up the VLANs in the VLAN database, they do this by adding a number for the VLAN alongside a name for the VLAN. Upon doing this, a user can then set up each port with the VLAN that is desired within the network. For example, a network engineer can set up VLAN 10 and then assign FastEthernet0/1 to use VLAN 10 within the configuration interface. This can also be done in the command line by using "switchport [ACCESS/TRUNK] vlan [NUMBER]".
2. How to configure an interface as an Access port
* To configure an interface as an access port, a user needs to switch the port in the configuration interface from "Trunk" to "Access". This can also be done in the command line by using the "switchport" command after entering the config interface menu for a port. The way this is done is through "switchport mode access".
3. How to configure an interface as a Trunk port
* To configure an interface as a trunk port, a user needs to switch the port in the configuration interface from "Access" to "Trunk". This can also be done in the command line by using the "switchport" command after entering the config interface menu for a port. The way this is done is through "switchport mode trunk".