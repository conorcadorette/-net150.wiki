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
    * _Reserved/private IP address ranges
      * 10.0.0.0 - 10.255.255.255 - Large private networks
      * 127.0.0.0 - 127.255.255.255 - Loopback addresses
      * 169.254.0.0 - 169.254.255.255 - DHCP link-local addresses when DHCP fails
      * 172.16.0.0 - 172.31.255.255 - Medium private networks
      * 192.168.0.0 - 192.168.255.255 - Smaller private networks
      * 224.0.0.0 - 239.255.255.255 - Class D
      * 240.0.0.0 - 255.255.255.254 - Class E
      * 255.255.255.255 - Subnets
    * Subnet mask allocation for hosts/VLSM - VLSM 
      * Note: try to find a better VLSM table and add it to your Tech Journal
      * <img width="1555" height="925" alt="image" src="https://github.com/user-attachments/assets/bd69d306-b180-4734-aab3-7c756d6e4717" />
    * Wildcard mask -

* **Switches and Routers**
  * _Network topologies_ - 
    
  * MAC Address Tables -
  * Routing tables -
  * Default gateway -
  * Static vs dynamic routing -
  * Wireless routing - 
  * VLANs - Virtual LANs, these are separate domains that are connected to the same switch that can't see each other for security reasons. This is especially useful in a company where there are people that need to be on different networks who are on the same floor as others who are on another different network. In other words, if a subdivision needs a private network, VLANs allow only those in that subdivision to access the resources on that network without the need of a second (or third or fourth or so on) switch.
  * _Wireless networking terms_
    * SSID - 
    * Access Point - 
    * Channel - 
    * WPA2 - 
    * DHCP - 

* **Commands** - 
  * Function and appearance of ipconfig and ipconfig /all - 
  * Function and appearance of ping - 
  * Function and appearance of tracert -
  * Function and appearance of nslookup - 

* **Protocols** -
  * ICMP - 
  * ARP - 
  * DHCP - 
  * HTTP - 
  * RIPv2 - 
  * OSPF - 
  * _IGP vs EGP_
    * IGP - 
    * EGP -

* **Security** - 
  * _CIA foundations_
    * C
    * I
    * A
  * Firewall
  * _IDS vs IPS_
    * IDS -
    * IPS -

* **Packet Tracer** - 
  * Connect PCs to switches - 
  * Connect switches to routers - 
  * Connect routers to routers - 
  * Configure router interfaces (router port enabled, IP address, subnet mask) -
  * Configure PCs/host devices (IP address, subnet mask, default gateway) -
  * _PDU vs ping_
    * PDU -
    * ping - 
  * Configure switch ports with VLANs (trunk vs access port, assign VLAN number) -
  * Configure wireless router and join to laptop - 
  * Troubleshooting methodology and approaches - 
