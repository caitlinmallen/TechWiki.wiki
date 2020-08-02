# Interior Routing
### What does a router do?
1. Find path
2. Forward packet
3. Find alternate path 
4. Forward packet
5. Repeats until powered off 

### Routing vs Forwarding 
Routing 
* Building maps and giving directions 
Forwarding 
* Moving packets between interfaces according to "directions"

### IP Routing 
* Finding the path 
  * Path derived from information received from a routing protocol 
  * Several alternative paths exist
    * Stored in the forwarding table 
  * Decisions are updated periodically or as topology changes 
  * Decisions based on 
    * Topology, policies, and metrics
### IP Route Lookup
  * Based on destination IP address
  * Longest match routing
    * More specific prefix preferred over less specific 
### IP Forwarding
* Router decides which interface a packet is sent to 
* Forwarding table populated by routing process
* Forwarding decisions 
  * Destination address 
  * Class of service 
  * Local requirements 
* Forwarding usually aided by special hardware
### RIBS and FIBS 
* FIB 
  * Forwarding table 
  * Contains destinations and interfaces to get to the destinations 
  * Used by the router to figure out where to send packet 
  * This is also called a route by some people
* RIB 
  * Routing table 
  * Contains a list of all the destinations and various hops used to get to those destinations 
    * Other  information for routing also included! 
  * One destination can have lots of possible next-hops
    * Only the best next-hop goes into the FIB
### Routing Protocols 
* Routers use "routing protocols" to exchange routing information with one another 
  * IGP
    * Refer to the process running on routers _inside_ an organization's network
  * EGP 
    * Refer to the process running between routers _bordering directly connected_ ISP networks

### IGP 
* Interior Gateway Protocol 
* Within an organization 
  * Carried information about internal infrastructure prefixes
* Two widely used IGPs 
  * OSPF 
  * ISIS
* Automatic neighbor discovery 
* Generally trust your IGP routers 
* Prefixes go to all IGP routers 
* Binds routers in one Autonomous System (AS) number

### EGP 
* Exterior Gateway Protocol
* Used to convey routing information between organizations 
* De-coupled from the IGP 
* Currently widely used EGP is BGP (Border Gateway Protocol)
* Specifically configured peers 
* Connecting with outside networks 
* Binds ASes together 
* Why do we need an EGP? 
  * Scaling to a larger network 
    * Hierarchy 
    * Limit scope of failure 
  * Define Administrative boundary 
  * Policy 
    * Control reachability of prefixes 
    * Merge separate organizations 
    * Connect multiple IGPs 

### Dynamic IGP Types 
* Distance Vector 
  * Routers send out broadcasts/multicasts with routing table 
  * Other routers listen and update their tables accordingly 
  * Typically send tables every 30-60 seconds 
  * Routing preference based on hops 
  * Noisy, slow to converge, and does not scale to larger networks 
  * RIPv2 is a dynamic IGP 

### Link State IGP 
* Most popular method for IGP 
* Routers figure out who their neighbors are 
* After initial convergence, only send keep alives and Link State updates with changes
( Uses more advanced route-selection metrics 
* Open Shortest Path First (OSPF) is most popular IGP 

### OSPF 
* Does not use a transport protocol 
  * Uses IP Protocol 89 as its own Layer 4
* Uses "area" to determine which routers listen/talk to each other 
* Can just be one, or many if you have a large network

### Configuring OSPF in Packet Tracer 
1. Configure network (if applicable)
    1. Check subnets
    2. Assign IPs
    3. Assign proper gateways to routers, if multiple, increase last octet by 1 to make sure packets can flow between routers and to machines
        1. Check machines to make sure they have proper gateways 
    4. Enable interfaces on routers 
    5. Get wildcard masks of subnets 
        1. Google it or check Wiki for how to do that if Adam says no Google :/
2. Configure OSPF on routers
    1. Enter the Cisco IOS command line
    2. enable > router ospf [instance_number] (Just put 1 for ease)
    3. Network [network_address] [wildcard_mask] area 0
3. Do this on all routers for each subnet they are on
4. Make sure machines can ping
5. Enter back into routers to define a keychain 
6. enable > configure terminal
7. key chain [name]
8. key [key-id]
9. key-string [name]
10. cryptographic-algorithm [algorithm] 
11. send-lifetime [start-time] { infinite | end-time | duration seconds} 
12. Now we need to define authentication
13. interface [type] [number]
14. ip ospf authentication key-chain [name]

### Wildcard Subnets 
* Another way to write a subnet mask 
* Just switch the ones and zeros 
* ex. 255.255.255.0's wildcard is 0.0.0.255