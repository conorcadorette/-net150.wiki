## Summary
In this lab, I was able to learn how to configure a wireless router in Packet Tracer (and by extension, how to set up a WLAN) and how to connect it to the outside world/external networks. This will allow me to be able to set up wireless networks in the future.
## Commands, Tools, and Concepts
* WLAN - Wireless LANs which use the IEEE 802.11 standard to connect devices wirelessly to a local area network.
* IEEE 802.11 - Standard for wireless network/Wi-Fi connections.
* DHCP - Dynamic Host Configuration Protocol, assigns an IP address to a host machine.
* WPA2 - Wireless encryption protocol which uses AES.
## Problems and troubleshooting
* Part of the table was missing, the professor re-added this part of the table allowing the lab to be continued.
## Prompts and Questions
1. Document your work in your Tech Journal taking meticulous notes of the steps you take during the implementation of this lab.
* The first part of this is to navigate to the GUI of the Wireless Router, once here, I converted the Internet Connection type to "Static IP" and set "Internet IP Address" to "192.168.1.100", Subnet Mask to "255.255.255.0", Default Gateway to "192.168.1.1", and kept DNS 1 unfilled. 
 <img width="820" height="401" alt="{AE925DE7-BFF8-4D02-B217-B2AA6B9BA0AB}" src="https://github.com/user-attachments/assets/8e51a9a0-4172-44a3-99d6-687442fc0a42" />

Then I scrolled to the "Network Setup" section where I set the IP Address to "192.168.0.100" and the Subnet Mask to "255.255.255.0". Then, I enabled the DHCP server in the DHCP server settings and switched over to the "Wireless" tab at the top. 

 <img width="678" height="246" alt="{1DA812DA-741A-4F1A-82F9-E06837FA7AC6}" src="https://github.com/user-attachments/assets/dd0c3264-ffbf-4660-9478-8bc162cf84e7" />

Here, I changed the "Network Mode" to "Wireless-N Only" and changed the SSID to "whateveruwanttocallurnetwork" as I thought it was funny to take that step literally and named my network "whatever you want to call your network", unfortunately this was too long so I truncated it. 

 <img width="824" height="267" alt="{B0268981-D2D9-4878-9C92-DB58ED82C058}" src="https://github.com/user-attachments/assets/c60552d5-2fa0-46e5-900c-c2adee01eed6" />

After this, I navigated to the "Wireless Security" subtab, switched Security Mode to WPA2 Personal and set the passphrase before leaving the Wireless Router. 

 <img width="677" height="193" alt="{1E9D6BC8-6E48-4D4B-AFB7-241EEDCC723D}" src="https://github.com/user-attachments/assets/76f4655a-5f6e-4c3f-80e3-42882e467d34" />

Upon leaving the Wireless Router, I then connected the PCs to the network through the following steps: Firstly, I went to the "PC Wireless" application on the PC's desktop, then I went over to "profiles" where I clicked "New", where I set the name to "Wireless Access". Then, I went to the "Advanced Setup" menu in the bottom right where I entered the SSID.

 <img width="570" height="393" alt="{13071059-73AB-4E85-B85B-B7E5946549DB}" src="https://github.com/user-attachments/assets/2ca99093-6404-4c9b-99b4-df050aaf5854" />

After this, clicked next, clicked next again, got to the Wireless Security part, clicked WPA2 Personal, and entered in the passphrase I configured. 

 <img width="583" height="419" alt="{D0434FCD-5D6F-49BC-AC11-D3D23D17AB7A}" src="https://github.com/user-attachments/assets/ad358f5d-2633-40e3-94a2-c3817bc3c601" />

Upon doing this, I was connected to the wireless network and did the same steps for the other three devices.