# VyOS
Click to jump down to a certain section 
* [General Rules](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#general-rules)
* [Setting Hostname](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#setting-hostname)
* [Configuring Interfaces](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#configuring-interfaces)
* [Setting an Address/Gateway/DNS](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#setting-an-addressgatewaydns)
* [Configuring NAT](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#configuring-nat)
* [DNS Forwarding](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#dns-forwarding)
* [Turn On Logging](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#turn-on-logging)
* [Setting Timezone](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#setting-timezone)
* [Create and Link Firewall Zones](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#create-and-link-firewall-zones)
* [Create a Firewall](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#create-a-firewall)
* [Assign Firewall to Interface](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#assign-firewall-to-interface)
* [Configure Rules](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#configure-rules)
* [Port Forwarding](https://github.com/caitlinmallen/TechWiki/wiki/VyOS#port-forwarding)

## General Rules
To save changes use: 
save\
commit\
To undo a setting:\
Use the same command but replace "set" with "delete"\
discard can also discard any changes made before commitment\
To show a setting:\
show will show all settings\
To show a specific setting, you can type show then the name of that specific setting

## Setting Hostname
set system hostname [HOSTNAME]

## Configuring Interfaces
set interfaces ethernet [INTERFACE_NAME] description [DESCRIPTION]

## Setting an Address/Gateway/DNS
set interfaces ethernet [INTERFACE_NAME] address XX.XX.XX.XX/XX\
set system gateway-address XX.XX.XX.XX\
set system name-server XX.XX.XX.XX

## Configuring NAT
set nat source rule XX description [DESCRIPTION]\
set nat source rule XX outbound-interface [INTERFACE_NAME]\
set nat source rule XX source address XX.XX.XX.XX/XX\
set nat source rule XX translation address masquerade

## DNS Forwarding
set service dns forwarding listen-on [INTERFACE_NAME]

## Turn on Logging
set system syslog host XX.XX.XX.XX facility authpriv level info

## Setting Timezone
set system time-zone [TIME-ZONE]

## Create and Link Firewall Zones
set zone-policy zone [ZONE] interface [INTERFACE_NAME]

## Create Firewall
set firewall name [FIREWALL_NAME] default-action [ACTION]\
set firewall name [FIREWALL_NAME] enable-default-log

## Assign Firewall to Interface
set zone-policy zone [ZONE] from [ZONE] firewall name [FIREWALL-NAME]

## Configure Rules
All rules are preceded by: set firewall name [FIREWALL_NAME] rule XX\
action  accept\
destination address XX.XX.XX.XX\
destination port XX\
protocol [TCP/UDP/ICMP]\
description "TEXT GOES HERE"\
state established enable

## Port Forwarding
All rules are preceded by: set nat destination rule XX\
description [DESCRIPTION]\
inbound-interface [INTERFACE_NAME]\
destination port [PORT_NUMBER]\
protocol [TCP/UDP]\
translation address XX.XX.XX.XX (THIS ADDRESS IS THE OUTBOUND)\