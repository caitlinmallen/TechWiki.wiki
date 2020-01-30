# DHCP 
## Dynamic Host Configuration Protocol
### DHCP Server and Routers
* DHCP permits mobile or wired hosts to _dynamically_ obtain IP addresses from the DHCP server when they join the network
  * Hosts maintain the IP addresses only when connected to the network
 * DHCP servers are not required on each subnet, the router knows where the server is
  * Works across routers or through BOOTP relay agents to give proper IPs
### DHCP Protocol
* How correspondence between a host and DHCP server happens
  1. Host broadcasts a DHCP DISCOVER message from port 68 (Client port) to the server's port 67 (Server port), the destination IP is 255.255.255.255, the broadcast address, the source IP will be 0.0.0.0
  2. Router knows the IP of the DHCP server and forwards the message to the server
  3. DHCP server responds with a DHCP OFFER message and sends it back to the client port. The IP address is called _yiaddr_ which is short for your (offered) IP address
  4. The client formally requests the IP address by sending a DHCP REQUEST 
  5. The server responds with a DHCP ACK to acknowledge the request and allow the host to use the IP
* Relay agents are small programs that relay DHCP messages between hosts and servers on different subnets
   * Relay agents within routers pass messages to DHCP servers on different subnets
* When a DHCP server receives the DHCP DISCOVER message 
  * The OFFER is sent directly to the relay agent identified in the gateway IP address (GIADDR) field of the DHCP DISCOVER message 
  * The router relays the lease offer using the MAC address
* DHCP offer and ACK contain 
  * Your IP Address (YIADDR) and the DHCP Option field with various options being sent by the server
    * Subnet Mask
    * Default Gateway
    * Lease Time
    * DNS Server or Windows Internet Name Service (WINS) server address 

### Reuse of Previously Allocated Network Addresses
* Clients can refuse previously allocated network addresses on most DHCP servers
    * Can reduce the amount of broadcast traffic resulting from DHCP DISCOVER and DHCP OFFER messages
* Client broadcasts a DHCPREQUEST message on local subnet
  * The message includes the host's network address in the _requested IP address_ option
  * The host has not received its network address and must not fill in the ClientIP (ciaddr) field
* BOOTP relay agents pass the message to the DHCP servers not on the same subnet 
* DHCP servers respond with a DHCPACK message and are aware of the host's configuration parameters
* Host receives the DHCPACK message with the configuration parameters and performs a final check and notes the duration of the lease
  * The specific lease is identified by the client identifier or _ClientHardwareAddress_ (CHADDR) and the network address
* The host is now successfully configured
  * DHCP defines a client identifier option that is used to pass an explicit client identifier to a DHCP server

* Client may choose to relinquish its lease on a network by sending a DHCPRELEASE message to the server
  * Client identifies the lease to be released with its _client identifier_ AKA CHADDR in the DHCPRELEASE message
* Unicast may be used by the DHCP server and the client's MAC address can be used for unicast 