## Summary
In this lab, I was able to use the methods shown in the troubleshooting slideshow in real scenarios that were relevant to other troubleshooting I'd performed in Cisco Packet Tracer throughout this class.
## Commands, Tools, and Concepts
* The top-down approach - An approach wherein a troubleshooter starts at the top layer of the OSI model and goes down to determine which layer the issue is present on.
* The bottom-up approach - An approach wherein a troubleshooter starts at the bottom layer of the OSI model and goes up to determine which layer the issue is present on.
* The divide-and-conquer approach - Divides the network into halves or potentially more in order to see where in the network a problem is.
* The follow-the-path approach - A method based on the divide-and-conquer method which allows for a linear network's issues to be spotted on the path between two network devices.
* The spot-the-differences approach - The approach wherein a troubleshooter sees the differences between the broken configuration and a functional configuration.
* The move-the-problem approach - This approach requires the relocation of a network device to see if it solves any problems.
## Problems and troubleshooting
* One “mistake” I made was the inability to ping the CNCS Router due to it not having a set IP, this was able to be fixed by using a PDU to ping the router instead. The issue I encountered was the fact that the Skiff laptop wasn’t able to be pinged from external sources and had no default gateway.
* The issue I encountered was that the CNCS router couldn’t be pinged from the Skiff laptop.
* The primary issue I encountered was the fact I couldn’t ping the router (and by extension, the networks couldn’t ping each other).
* I was unable to ping any devices on the other network with the routers (and by extension switches and PCs) on either side. 
*  I tried changing the routing table but this didn’t work as I expected it would so I had to look for another solution.
* The issue I encountered was that the second floor guest PC couldn’t ping anything, this indicated to me that there was an issue with the connection between the second floor PC and the switch. I determined this had to do with the VLAN configuration and this helped me solve this.
## Prompts and Questions
No questions or prompts, I'm not even sure I needed to make this I just chose to do so anyway.