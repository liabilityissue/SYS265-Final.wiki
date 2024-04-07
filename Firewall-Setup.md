**Cabling**
* Add a second network adapter
* Connect the second network adapter to the LAN

**Setup**
* Select 2 to set IP addresses
* Start with WAN
* Say no to DHCP
* Add your IP scheme
* Enter an upstream gateway
* Respond no when asked about DHCP
* Press enter to go past IPv6 address
* Follow these steps again for the LAN except for the upstream gateway

**pfsense Setup**
* Hostname: fw01-b2
* Domain: groupb.local
* Primary DNS: 8.8.8.8
* System Wizard:  Configure WAN Interface
* RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"


**IP Addresses**
* WAN: 10.0.17.52
* LAN: 10.0.17.58
* Subnet: 255.255.255.0(aka /24 cidr notation)