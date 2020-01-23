# The Network Layer
# The need for the Network and Link Layers
Why do we have both the network and link layers?
1. Performance
1. Security
1. Cost
_Ex. Switch cost is affected by the size of memory required for the switch table -> Performance depends on the time needed to search the switch table_
* If there was only one layer, either Network or Link Layer-> It would have to have a table large enough to contain every host on the Internet
  * If there is only a Link Layer -> Broadcast storms impact performance and security 
* A router and Layer 2 switch can allow for subnetting 
  * Switch handles switching a subnet
  * Router handles switching among subnets
* With these two layers working together, they can divide and conquer packet switching
* Ensuring routing tables are small is done by dividing routers into two categories
  * Interior gateway: Performed inside a domain
  * Exterior gateway: Outside a domain
### Network Layer Functions
* Routers handle datagram delivery at each host and handle the bottom 3 layers of the protocol stack
  * Understand IP and MAC addresses to  help deliver to host
  * Once the destination is reached, the datagrams are sent up to the transport layer
* Network layer protocols are built into every host and router
* Routers examine header fields of IP datagrams to perform two critical functions
  * Routing
    * They maintain routing algorithms and learn from other routers to discover routes from one subnet to another 
    * Once a path is learned, it will place this path in a routing table 
      * Contains the destination subnet IP address and next hop interface’s IP address
  * Forwarding
    * Performed by the router/layer 3 switch to move packets from one router’s input port/interface to the next using the touring table
* Provides connectionless and connection-oriented services
  * Connectionless
    * Provided by the IP, like an Ethernet-based IP
  * Connection-Oriented 
    * Provided by ATM virtual circuit network
### Connection-Oriented Networks
* Virtual circuits provide a path from source to destination like a telephone circuit
  * Must have connection set-up and teardown for data to flow
  * Packets are always received in order
  * Packets carry a VC identifier(VCI) instead of a host destination IP address
  * Every router/switch on the source-to-destination path maintains information about each connection
  * The link and router resources like bandwidth and buffers are allocated for prioritized traffic
* VCs are a link from source interface to destination interface
  * VCI provides one number for each link in its path
  * Forwarding tables are established by permanent virtual circuits (PVCs) or switched virtual circuits (SVCs)
  * Multiprotocol label switching (MPLS) is the choice for circuit switching for efficiency 
* VCIs can be changed at each hop 
  * New VCI produced by the forwarding table 
* Virtual Paths (VPs) manage multiple VCs with the same starting and ending switches using VP identifiers (VPIs)
* Signalling scheme for switched virtual circuits involves
  * Set-up
  * Maintenance
  * Teardown
### Connectionless Datagram Forwarding
**Connectionless Datagram Forwarding**
No setup is needed to make a connection and routers do not have information concerning the end-to-end connections
* Packets forwarded using the destination host IP address
  * Packets with the same source make take different paths and arrive not in original order
  * No Quality of Service (QoS) and reliable delivery guarantee
### IPv4 Address
**Network Interface and IP Address**
* IPv4 address is 32-bit identifier for a host or router interface
* Actually is a binary number
**The Subnet**
* Network divisions
* IPs on the same subnet have the same Net ID with a difference in the end of the network ID 
**Private IP Addresses**
* Classes A,B,C have ranged reserved for private IPs for IPv4 shortage
* ISP provides provider with a public IP and a specific amount of private IPs
* Network Address Translation (NAT) or Network Address Port Translation (NAPT) perform the mapping with the public and private IP
  * Small office and home routers (SOHO) handle NAPT
* Private IPs are blocked by ISP routers but hosts behind a NAPT router can use them
  * They can perform address translation that enables the public address to share 
* Private IP Ranges\
**Classless Inter-Domain Routing**
* Shortage of Class A and B has meant most people use Class C
  * Routing table slowed down by useless entries
* Classless Inter-Domain Routing (CIDR) eliminates the class limitation from a network ID
  * Form of a.b.c.d/x
  * x = number of bits in the subnet part of the IP Prefix/IP Address
  * Subnet mask also represents the number of bits
  * 1s in the subnet portion and 0s in the host portion


