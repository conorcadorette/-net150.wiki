## Summary
In this lab, I learned the basic utility of the packet capturing software Wireshark. Namely relating to discovering the MAC addresses of the entities I pinged using the terminal. This allowed me to understand the basics of packet capturing and the basics of MAC addresses.
## Commands, Tools, and Concepts
* ip addr - The equivalent of ipconfig on Linux devices, provides crucial network information for a Linux machine.
* ping - Allows a user to ping another user on the same network.
  * -c - Stops after a certain number in Linux.
* ip route show - Displays information about the default gateway such as the IP.
* clear - Empties out the Linux terminal cache.
* Wireshark - Packet capturing software which is open source and provides crucial information for networking engineers.
## Problems and troubleshooting
No problems on my end thus no troubleshooting necessary for me.
## Questions
1. What is a MAC address and what are its components?
* A MAC address is a physical address stored in the NIC card which gives important details about the card manufacturer. The first three segments are the OUI which indicates who the manufacturer was. Whereas the other segments indicate the specific card which is being used (i.e. whose computer the card is attached to)
2. How to get a MAC address.
* MAC addresses are assigned by default by the manufacturer. To find this MAC address, a user can use the ipconfig /all command in Windows or the ip addr command in Linux in order to retrieve it.
3. What is Wireshark and how to use it.
* Wireshark is an open-source packet capturing software which comes preinstalled with Kali Linux although it can be installed manually for other operating systems. In order to use this software, a user must first click on the software icon and then on the specific area they want to capture (example: eth0). Once doing so, they can look at the packets being sent to and from the machine and can stop it with the red square button in the top left corner once they are done. 
4. How to find a protocol in Wireshark.
* A user can find a protocol in Wireshark by utilizing the search bar located at the top of the screen. If they know the specific protocol they are looking for, they just have to enter in the acronym which the protocol uses in order to find it.