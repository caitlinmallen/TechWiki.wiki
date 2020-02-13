# NAT - Network Address Translation
### What is NAT?
* Remapping of one IP address space into another
* Modifying network address information in IP datagram packet headers
* While in transit they go through this at routing devices
### Why Use NAT?
* IPv4 exhaustion 
  * Allows us to use private IP addresses on internal networks and share publicly routable addresses on the Internet
### What is a NAT router doing?
* Rewriting Layer 3 header  
* Keeping track of those translations in a table so it knows how to send inbound packets back to the correct client 
  * This may require rewriting the Layer 4 Header
  * Source port often used to track translations
### IP Masquerading 
* Used in Network Design Labs 
* Common on client networks
  * Making the outbound connections
  * No servers that need to be accessed from the Internet
* "Hides" networks with private IP addresses
  * Private Source IP is changed to the Public IP address as the new source address
* The use of NAT to hide IPs is called masquerading 
  * Routing devices keep stateful translation tables of certain conversations to remember the original source address when packets return during this conversation
  * Tables are flushed after a defined period unless new traffic refreshes their state to prevent port exhaustion and free stable table resources
  * Enables communication through the router only when the conversation originates inside the masqueraded network 
### NAT and Security 
* Provides some security but that is not its purpose
* Hosts using private IPs cannot typically be accessed from outside
### Types of NAT 
* **Static Nat (Port Forwarding)**
  * Allows network admin to configure translation table entries for permanent use
  * Referred to as port forwarding and allows traffic from outside the network to reach hosts in the masqueraded network
  * Simple configurations and allows access for a few hosts and servers
  * Does not scale well since each entry must be manually entered
* **Dynamic NAT (Many-to-Many)**
  * Maps unregistered private IPs to registered public IP by selecting the public IP from a pool of registered IP addresses
    * Many-to-many 
  * Dynamic NAT is used when PAT is not supported 
  * Some limitations
    * Public pool is smaller than private number of IPs 
    * Clients need to wait for an available IP is pool is used
* **Port Address Translation (IP Masquerading)**
  * PAT permits multiple devices on a LAN to be mapped to a single public IP address
  * Goal of PAT is to conserve IP addresses
  * Masquerading is the second goal 
  * Widely used 
  * How it works:
    * Uses the source port number as a way to track different sessions 
    * For client server packets 
      * Destination port is the service
      * Source port is ephemeral (client just picks one) 
      * PAT router uses source port to track 
      * PAT router uses a table for tracking