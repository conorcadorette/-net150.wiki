## Summary
In this lab, I learned how to capture the packets being sent to and from my PC through pings using the ICMP protocol filtering in Wireshark. Through this, I learned that the MAC addresses in Wireshark are only reliable within a local area network if being ran on a workstation and therefore cannot be relied upon for larger-scale networks.
## Commands, Tools, and Concepts
* ping - Allows a user to ping another user on the same network.
  * -c - Stops after a certain number in Linux.
* Wireshark - Packet capturing software which is open source and provides crucial information for networking engineers.
## Problems and troubleshooting
No problems and no necessary troubleshooting.
## Questions
1. What is ARP?
* ARP (also known as Address Resolution Protocol) is a way of a computer to store commonly used MAC addresses within a local area network (LAN) in order to route operations between the host and another computer swifter.
2. How to capture a packet and how to look through network traffic?
* To capture a packet, a user must first install Wireshark (if it is not installed already), then they must open Wireshark, following this they must click on the "eth0" tab and then they are capturing packets being sent from their PC. Once in Wireshark, a user should be able to filter through the options to find the desired network traffic.