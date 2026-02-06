## Summary
In this lab, I was able to learn how to utilize ARP packets in order to determine how a PC sends data to frequently accessed destinations, such as the default gateway or commonly used websites.
## Commands, Tools, and Concepts
* arp - Displays the cache of the ARP table.
  * -a - Displays all values in the ARP table.
  * -d - Deletes the ARP cache 
    * "ip -s -s neigh flush all" performs the same task
    * "netsh interface ip delete arpcache" also performs the same task albeit on Windows
* ping - Allows a user to ping another user on the same network.
  * -c - Stops after a certain number in Linux.
* Wireshark - Packet capturing software which is open source and provides crucial information for networking engineers.
## Problems and troubleshooting
* arp -d didn't work, used an alternate command and it functioned properly.
## Questions
1. How to dump your ARP cache in Linux?
* To dump your ARP cache in Linux, a user must use either the arp -d command or the alternative commands such as "ip -s -s neigh flush all" and "netsh interface ip delete arpcache". Once this happens, verify that the ARP table has no values and then the ARP table is fully flushed.
2. Optional, If you have administrator access to a Windows 10 system, can you figure out how to install Wireshark, dump your ARP cache, and capture the associated ARP traffic to and from your default gateway?
* I should be able to do this, I know an installation of Wireshark is as simple as just installing Wireshark, and once in on Wireshark I just do the typical steps (choose the correct port, filter by ARP, etc). To flush the ARP table, a user must type in "netsh interface ip delete arpcache". Once the ARP table is flushed, a user should be able to ping another user and capture the ARP traffic on the network.

