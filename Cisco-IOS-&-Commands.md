# Cisco IOS & Commands
[Configuring Different Settings](https://github.com/caitlinmallen/TechWiki/wiki/Cisco-IOS-&-Commands#configuring-different-settings)\
[About Cisco](https://github.com/caitlinmallen/TechWiki/wiki/Cisco-IOS-&-Commands#about-cisco)
## About Cisco 
**What is Cisco IOS?**
* Cisco Internetworking Operating System
* Now used on most Cisco switches and routers
  * Some Cisco security appliances use a Linux-derived OS instead of Ciscso IOS

**Cisco IOS Config File**\
Cisco IOS configurations are thought of as one big file
* When entering a configuration command, you are essentially editing the file by adding, removing, or editing lines
* Essentially two versions of the configuration file
  * Starup-config 
    * Last version of what was saved. If the router/switch is restarted, these configurations would still load. 
  * Running-config
    * Stored in memory and is not saved after power down. 
    * To save running-config permanently there are two options:
      * copy running-config startup-config 
      * copy run start\

**CIOS Command Modes**
There are different "levels" of command and configuration options
* User EXEC Mode
  * Basic monitoring and status commands
  * Would see 'Router>' displayed
* Privileged EXEC Mode
  * Admin/root access
  * Would see 'Router>#' displayed
* Global Config Mode
  * Device-wide configuration settings
  * Would see 'Router(config)#' displayed
* Interface Config Mode
  * Configure interface settings
  * Would see 'Router(config-if)#' displayed\

**Cisco IOS Helpful Tips**
* Up arrow displays last entered commands
* Type '?' in current mode to see all options you can type or complete an existing command
* TAB autocompletes 

## Configuring Different Settings
* [NAT](https://github.com/caitlinmallen/TechWiki/wiki/Cisco-IOS-&-Commands#nat)
* [Configuring Switchports](https://github.com/caitlinmallen/TechWiki/wiki/Cisco-IOS-&-Commands#configuring-switchports)
* [DHCP](https://github.com/caitlinmallen/TechWiki/wiki/Cisco-IOS-&-Commands#dhcp)
### Configuring Switchports
* Access Ports
* configure - terminal 
  * (configure-if)#interface [port_name-number]
  * (configure-if)#switchport mode access
  * (configure-if)#switchport access vlan [vlan-id#]
* Trunk Ports
  * configure - terminal 
  * (configure-if)#interface [port_name-number]
  * (configure-if)#switchport mode trunk
  * (configure-if)#switchport trunk allowed vlan [vlan-range]
### DHCP
* ip helper-address is important to remember 
* When assigning the IP helper address, use the eth0 interface IP of the DHCP server, that is the server address
*(config)# interface vlan [vlan_id#]
*(config-if)# ip helper-address [DHCPServer_Address]
### NAT
* Multi Step Process
* Routing needs to be configured before NAT can be configured
  * enable 
  * configure terminal
  * hostname [Hostname]
  * interface [interface being chosen, ex. fastEthernet 0/0]
  * ip adress [interface gateway address, ex. 30.0.0.1] [netmask, ex. 255.0.0.0]
  * no shutdown
  * exit 
1. Define the inside and outside interfaces 
  * Inside is the interface connected to the private address, outside connected to the public address
  * interface fastEthernet 0/0
  * ip nat inside 
  * exit
  * #interface serial 0/0/0
  * (config-if)# ip nat outside
  * exit
2. Set NAT Rules
  * Static Mappings
  * ip nat inside source static [private ip] [public ip]  
  * interfaces [inside interface]
  * exit
  * interface [outside interface]
  * ip nat outside 
  * exit
  * exit
3. For PAT
  * ip nat pool [pool name] [pool address] [pool address] netmask [netmask] 
  * access-list [ACL ID] permit [source address] [netmask] 
  * ip nat inside source list [ACL ID] pool [pool name] overload 
  * exit 
  * show ip nat translations 