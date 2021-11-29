# FW
## WAN
I selected Option 2 to Set IP Addresses, and then I Picked 1
● Configure IPv4 address WAN interface via DHCP?: **n**
● I entered the WAN IPv4 address: **10.0.17.103**
● Enter the new WAN IPv4 subnet bit count: **4**
● For WAN I enter the IPv4 upstream gateway address of **10.0.17.2 **
● Configure IPv6 address WAN interface via DHCP6?: **n**
● Enter the new WAN IPv6 address: **<ENTER> for none**
● Do you want to revert to HTTP as the web configurator protocol? : **n**

## LAN
● I picked interface 2 - LAN 
● Enter the new LAN IPv4 address: **172.16.1.2**
● Enter the new LAN IPv4 subnet bit count: **24**
● For a LAN press <ENTER> for none: **<ENTER>**
● Enter the LAN IPv6 address: **<ENTER>**
● Do you want to enable the DHCP server on LAN?: **n**
● Do you want to revert to HTTP as the web configurator protocol? :**n**

# DC1
* I invoke Powershell, I used the command line to download AD and also I used the command line to create a new Forest with Domanain Hasan.local. The commands I used are:
  * Install-windows feature -name AD-Domain-Services -IncludeManagementTools
  * Install-ADDSForest -DomainName hasan.local
  
