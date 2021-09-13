# Servier Side:
1. I installed DHCP service in windows:
* "Install-WindowsFeature -Name 'DHCP' –IncludeManagementTools"
2. Adding a DHCP Scope for the IpV4:
* "Add-DhcpServerV4Scope -Name "DHCP Scope" -StartRange 10.0.5.150 -EndRange 10.0.5.175 -SubnetMask 255.255.255.0"
3. and then I added DNS Server, Router Gateway Options in DHCP:
* "Set-DhcpServerV4OptionValue -DnsServer 10.0.5.5 -Router 10.0.5.2"
4. and finally I restarted the DHCP Service:
* "Restart-service dhcpserver"

# Client Side:
1. Go to "Control Panel\Network and Internet\Network Connections"
2. You should see Ethernet. Double-click it, and choose Properties.
3. and then click the Internet Protocol Version 4 option and click the Properties button.
4. To enable DHCP, I made sure that the Obtain an IP address automatically is selected, and Obtain DNS server address automatically.