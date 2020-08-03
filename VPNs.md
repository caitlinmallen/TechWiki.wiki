# VPNs
### Intro 
* Extend your intranet across the Internet 
* Can encapsulate entire packet or just the data/payload 
* Uses 
  * Corporate email
  * Authentication
  * Web 
  * Distributed filesystems and shares 
  * Network resources
### Use Cases 
* Site-to-site 
  * Geographically separated organization 
  * Establish long term connection to make site-to-site connectivity transparent to end users 
* Host-to-host 
  * Dedicated connection between two hosts can be established using a VPN 
  * Not common, but useful if you have a service you want to secure 
    * syslog, MySQL, database transactions
* Remote access
### VPN Types
* IPSEC based
  * Out of box for Windows, OSX, Cisco, vyOS
* SSL based 
  * OpenVPN
  * Interesting example of tunneling a lower level protocol over a higher level protocol 
### IPSEC
* IP Security 
* Authenticates and/or encrypts each packet 
* Security Architecture 
  * Encapsulating Security Protocol (ESP) 
    * CIA and authentication of entire packet 
  * Authentication Header (AH) 
    * Integrity and authentication 
* Complicated protocol suite 
* High level security 
* Provide encryption through PKI, Kerberos, and pre-shared keys 
* Site-to-site scenario 