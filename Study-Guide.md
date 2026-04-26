* **OSI Model** - Short for Open Systems Interconnection Model, this is a 7 layer model which describes how data is transmitted across a network.
  * _Layers 1-4_
    * Layer 1 - Physical layer, this layer pertains to the transportation of bits between devices
    * Layer 2 - Data link layer, Responsible for ensuring the data integrity of the packets.
    * Layer 3 - Network layer, Focuses on transporting packets from one host to another.
    * Layer 4 - Transport layer, Responsible for the determining the method of transporting between two devices.
  * _Devices - OSI layer, function, configurations needed, etc._
    * Hub - A layer 1 device which allows for data from multiple computers to be treated as data from one computer on a network.
    * Switch - A layer 2/3 device which allows for the directing of packets to MAC addresses.
    * Multilayer Switch - A switch that allows for the usage of features from higher layers on the OSI model.
    * Router - A layer 3 network device that allows for the assignment of IP addresses and routing through routing tables.
  * _Addresses/configuration_
    * What does a MAC address look like - MAC addresses are formatted with 6 sections of 2 hexadecimal (0-F) bits. An example is FF-FF-FF-FF-FF-FF.
    * Identify vendor/manufacturer/OUI and UID of MAC address - The first three octets of the MAC address are the OUI whereas the final three are the UID.
    * What does an IPv4 address look like - An IP address is formatted with 4 sections of 1 decimal bit (0-10). An example is 192.168.1.2.
    * How do you define the network ID and host ID of an IP address - To determine the network ID or host ID of an IP address, a user must look at the subnet mask. Any bit in the subnet mask that is associated with a "1" is part of the network ID, whereas anyone that isn't is the host ID. For example, an IP address with 255.255.0.0 would mean that the first 2 octets are the network ID whereas the final 2 are the host ID.
    * _Reserved/private IP address ranges_
      * 10.0.0.0 - 10.255.255.255 - Large private networks
      * 127.0.0.0 - 127.255.255.255 - Loopback addresses
      * 169.254.0.0 - 169.254.255.255 - DHCP link-local addresses when DHCP fails
      * 172.16.0.0 - 172.31.255.255 - Medium private networks
      * 192.168.0.0 - 192.168.255.255 - Smaller private networks
      * 224.0.0.0 - 239.255.255.255 - Class D
      * 240.0.0.0 - 255.255.255.254 - Class E
      * 255.255.255.255 - Subnets
    * Subnet mask allocation for hosts/VLSM - VLSM allows for subnetting by dividing a host ID into bits used as subnetwork IDs. For example, if a network has 16 bits, borrowing 8 bits would allow them to have a /24 CIDR as opposed to a /16 CIDR.
      * Note: try to find a better VLSM table and add it to your Tech Journal
      * <img width="1555" height="925" alt="image" src="https://github.com/user-attachments/assets/bd69d306-b180-4734-aab3-7c756d6e4717" />
    * Wildcard mask - This is a subnet mask but all 1s are replaced with 0s and vice versa, used for OSPF dynamic routung

* **Switches and Routers**
  * _Network topologies_ - A network topology is how a network is configured in the physical world.
    * Bus topology - A bus topology means every device in on a linear path.
    * Ring topology - A ring topology means every device is connected in a ring meaning all traffic goes through every computer.
    * Star topology - A star topology is the most common topology in modern networking, this involves one central device connected to every other device.
    * Mesh topology - A mesh topology involves every device being connected to every other individual device within a network.
  * MAC Address Tables - A MAC address table is a table within switches that maps physical ports.
    * <img width="334" height="265" alt="image" src="https://github.com/user-attachments/assets/83f60fd5-9748-40ee-929a-f7f4aa65d7d0" />
  * Routing tables - A routing table is a table which allows for networks disconnected from each other to be able to find devices on the networks. 
    * <img width="1306" height="818" alt="image" src="https://github.com/user-attachments/assets/cd3ee531-22b8-4048-ba30-f9d38c0e5d33" />
  * Default gateway - A default gateway is the primary device which all traffic through a network goes through
  * _Static vs dynamic routing_
    * Static routing - Static routing is routing done without the help of an automatic routing algorithm.
    * Dynamic routing - Dynamic routing is routing done with the help of an automatic routing algorithm such as OSPF or RIPv2.
  * Wireless routing - Wireless routing is routing done with the involvement of wireless routers as opposed to wired routers.
  * VLANs - Virtual LANs, these are separate domains that are connected to the same switch that can't see each other for security reasons. This is especially useful in a company where there are people that need to be on different networks who are on the same floor as others who are on another different network. In other words, if a subdivision needs a private network, VLANs allow only those in that subdivision to access the resources on that network without the need of a second (or third or fourth or so on) switch.
  * _Wireless networking terms_
    * SSID - SSID (Service Set Identifier) is an identifying name for a WiFi/wireless network.
    * Access Point - An access point is a device on LANs that allows for wireless connections to an otherwise wired network.
    * Channel - A channel is the name for the medium used to transmit data between devices.
    * WPA2 - An encryption algorithm which uses AES for wireless networks on the 802.11i standard.
    * DHCP - An automatic assignment protocol which automatically assigns IP addresses to devices in a network.

* **Commands**
  * Function and appearance of ipconfig and ipconfig /all - Displays the IP configuration data for the computer such as IP and MAC addresses as well as subnet masks.
    * <img width="1140" height="1020" alt="image" src="https://github.com/user-attachments/assets/49ef9e62-8aab-48c3-96cf-de8b58c87884" />
  * Function and appearance of ping - Allows a computer to check to see if a computer is there on the network through the IP address.
    * <img width="801" height="355" alt="image" src="https://github.com/user-attachments/assets/6adf56f0-6780-45e8-a73f-708a6e676c67" />
  * Function and appearance of tracert - Traces a route to a destination address (i.e. google.com) with a default maximum of 30 hops.
    * <img width="1523" height="486" alt="image" src="https://github.com/user-attachments/assets/b8eabe3f-d41c-4d3e-ab12-d970eb32a651" />
  * Function and appearance of nslookup - Discovers the Domain Name for any record such as google.com
    * <img width="539" height="174" alt="image" src="https://github.com/user-attachments/assets/6189e869-c28a-4de7-9f83-13b4128a53f3" />

* **Protocols**
  * ICMP - A protocol used by network devices in order to communicate crucial messages such as error messages.
  * ARP - A protocol which maps commonly used IP addresses to MAC addresses on a local network.
  * DHCP - An automatic assignment protocol which automatically assigns IP addresses to devices in a network.
  * HTTP - This is the protocol used for transmitting webpages, HTTPS is the secure variant with encryption as part of it.
  * RIPv2 - Protocol within dynamic routing wherein routers share routing tables with each other by sending packets with all routes they have stored. This works on networks up to 15 hops before failing.
  * OSPF - Open Shortest Path First, a dynamic routing protocol which prioritizes the shortest possible route within a dynamic routing scheme. This utilizes something known as a wildcard mask.
  * _IGP vs EGP_
    * IGP - Interior gateway protocol, used for routing within a network
    * EGP - Exterior gateway protocol, used for routing outside of a network

* **Security** 
  * _CIA foundations_
    * Confidentiality - Ensures that data is kept only to people that should know about the data.
    * Integrity - Ensures the data is unchanged and is kept in it's original state.
    * Availability - Ensures the data is available for all users who are meant to access it.
  * Firewall - A network security system which uses predetermined rules to either allow or block traffic.
  * _IDS vs IPS_
    * IDS - Detects any attempted intrusions on the network but doesn't prevent it.
    * IPS - Prevents any attempted intrusions on the network.

* **Packet Tracer** - A network modelling software which allows a user to simulate a real network utilizing real life networking devices and concepts.
  * Connect PCs to switches - To connect a PC to a switch, a user needs to use copper cables.
  * Connect switches to routers - To connect a switch to a router, a user needs to use copper cables. Then they need to configure the switch within the router itself by clicking on the router and going to the port which the switch is connected to.
  * Connect routers to routers - To connect a router to a router, a user needs to use copper cables. Then they need to configure the switch within the router itself by clicking on the router and going to the port which the switch is connected to. However, in order to see other network's devices, a router must also have a routing protocol done on it.
  * Configure router interfaces (router port enabled, IP address, subnet mask) - To configure a router interface, a user must click on the router and then go to the desired port. Once here, the user should be able to configure it based on the options available.
  * Configure PCs/host devices (IP address, subnet mask, default gateway) - To configure a host device, a user must click on the switch (assuming it is connected to a switch) and then click on their desired port in the configuration menu. Once here, the user should be able to configure it based on the options available.
  * _PDU vs ping_
    * PDU - A user can perform a PDU by clicking on the envelope, clicking on the sender, and then clicking on the recipient. The results will appear in a menu at the bottom of the screen.
    * ping - A user can perform a ping by entering into a network device, going to the command prompt and then typing "ping XXX.XXX.XXX.XXX" with the Xs being the IP address.
  * Configure switch ports with VLANs (trunk vs access port, assign VLAN number) - To configure switch ports with VLAN capabilities, a user must go to the switch configuration menus and then go to the desired port, once here the options should appear to the user.
  * Configure wireless router and join to laptop - A user must navigate to the GUI of the Wireless Router, then configure a static IP, enable DHCP, then go to Basic Wireless Settings and set the SSID, then go to security and set the passphrase. The user must then go to the PC and enter the PC Wireless app, once here a user must click "New" in the profiles section, enter the SSID, click through until they get to Wireless Security, and then connect to the wireless network.
  * _Troubleshooting methodology and approaches_
    * The top-down approach - An approach wherein a troubleshooter starts at the top layer of the OSI model and goes down to determine which layer the issue is present on.
    * The bottom-up approach - An approach wherein a troubleshooter starts at the bottom layer of the OSI model and goes up to determine which layer the issue is present on.
    * The divide-and-conquer approach - Divides the network into halves or potentially more in order to see where in the network a problem is.
    * The follow-the-path approach - A method based on the divide-and-conquer method which allows for a linear network's issues to be spotted on the path between two network devices.
    * The spot-the-differences approach - The approach wherein a troubleshooter sees the differences between the broken configuration and a functional configuration.
    * The move-the-problem approach - This approach requires the relocation of a network device to see if it solves any problems.

