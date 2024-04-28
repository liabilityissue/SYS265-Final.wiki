**Cabling**
* Connected to the LAN

**Setup**
* Press the ethernet then network and internet settings
* Press change adapter options
* Double press Ethernet0
* Press properties
* Select Internet Protocol Version 4 (TCP/IPv4) then properties
* Select 'use the following IP address'
* Enter your own IP address, subnet mask, default gateway, and DNS server
* Press save

**Troubleshooting**

Didn't have any ADDS tools/config - Added RSAT AD DS Tools, fixed issue where we couldn’t see the ADDS Users and Computers.
Didn't have access to DNS Manager - Added DNS Manager tool, fixed issue where we couldn't access the lookup zones and additional configs. (Had to do it manually via cmd prompt prior).

**IP Addresses**
* MGMT01 - 172.16.1.14 