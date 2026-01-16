## Summary
In this lab, I learned various commands that are used in order to verify the connection between multiple computers that are connected in some way either through the internet or other more local networks. 

## Commands
* ipconfig - Displays the IP configuration data for the computer
* ping - Allows a computer to check to see if a computer is there
* tracert - Traces a route to a destination address (i.e. google.com)
* nslookup - Discovers the Domain Name for any record such as google.com

## Problems and troubleshooting
* The virtual machine was slow, the solution was to allocate more memory to the device so it could function properly.
* Search menu didn't appear, I didn't have the time to successfully fix this issue and I intend on solving it next class period.

## Questions
1.  Fill in the following information for your Ethernet Adapter (1 point)
* IPv4 Address - The IP is 192.168.1.85
* Subnet Mask - The subnet mask is 255.255.255.0
* Default Gateway - The default gateway is 192.168.1.250
 Run the command ipconfig /all. Fill in the following information: (1 point)
2. Run the command ipconfig /all. Fill in the following information: (1 point)
* Physical Address (of your active port) - The physical address of the active port is 08-00-27-9A-81-87
* DNS Servers - The DNS servers of the active port is 192.168.4.4, 192.168.4.5, and 192.168.4.3.
3. Ping the IP address of the person to your right or left. How are the results different from pinging Google?

This is different from pinging Google as it was considerably faster. This is most likely because Calisto was significantly closer to me (on the same network) as opposed to a server disconnected from me.
4. How many hops were there between you and google? What are the names of the routers? (1 Point)

There were 25 hops between me and Google, the names of the routers included [tge-0-0-0-30-0.1082.core1.alba.net.internet2.edu](http://tge-0-0-0-30-0.1082.core1.alba.net.internet2.edu/), [fourhundredge-0-0-0-4.4079.core1.newy32aoa.net.internet2.edu](http://fourhundredge-0-0-0-4.4079.core1.newy32aoa.net.internet2.edu/), [fourhundredge-0-0-0-2.4079.core1.ashb.net.internet2.edu](http://fourhundredge-0-0-0-4.4079.core1.newy32aoa.net.internet2.edu/), and [bi-in-f138.1e100.net](http://bi-in-f138.1e100.net/) for named routers.
5. How many IP addresses are assigned to [bing.com](http://bing.com/)?

There were 5 addresses attached to [bing.com](http://bing.com/), with 4 being non-authoritative.

6. How many IP addresses are assigned to [champlain.edu](http://champlain.edu/)?

There were 2 addresses attached to champlain.edu, with 1 being non-authoritative.



