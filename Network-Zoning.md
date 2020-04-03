# Network Zoning, Segmentation, and Isolation for Security 
### Reasons to segment a network 
* Reduce size of broadcast domains 
* Restrict unnecessary traffic crossing long distance and/or slow links
* Conserve public IP addresses with an organized NAT implementation
* Security 
### Security and Network Segmentation
* What is the primary rule of infosec?
  * Least privilege 
    * Providing network access to servers/services introduces risk
    * Limit access to remote systems to those who need it
### Network-based Defenses: Access Control 
* Use network connections and routing devices to control access to a system
* How is the system connected to a network?
  * Standalone - best network defense 
  * Private network (no internet)
  * On the Internet
* Routers
  * Can create a routing rule to control which networks can communicate
  * Access Control Lists (ACLs) to drop certain types of traffic 
    * Spoofed addresses
    * Certain protocols
* Network Address Translation
  * Use private IP addresses internally and translating to public IPs when communicating externally 
    * Used on a local network 
* Firewalls
  * Controls traffic in and out based on ruleset
* Layer 4 Firewalls 
  * Rules based on layer 3 
    * IP addresses of both internal and external computers 
  * Layer 4 port numbers 
    * Allow specific IPs on specific ports or deny a network address on a port range 
* Layer 7 - Next Generation Firewalls
  * Inspect the entire packet - including data 
  * Newer firewalls 
  * Can set rules on layers 3 and 4 
    * Info in the dataset like URLs
    * Specific applications, regardless of the ports 

### Network Zoning 
* Designing networks to improve security by: 
  * Placing systems with similar security requirements in zones protected by firewalls 
  * These requirements can include: 
    * Services they run 
    * Who accesses them 
    * Who manages them 
    * Operational criticality 
    * Data they store/process 
    * Regulatory requirement 
### Case-Study Network 
* 20,000+ node network managed by central team 
* Two primary data centers with 1,000+ servers
* Historical use of firewalls 
  * Perimeter firewall with minimal rules
  * A few VLANs with an internal firewall for admin and research systems 
  * Other data center VLANs a “hodge-podge” of admin, academic, and research systems 
### Network Zoning Project Overview
* Move all servers into security “zones” behind network firewalls 
  * Recognized best-practice (ISO, NIST, SANS CSC)
  * Hardware firewalls required by policy and regulations (PCI and FISMA)
  * Asset-based as opposed to perimeter approach to network traffic flow policy \
### Network Zoning Goals 
* Place all data center servers behind a hardware firewall 
* Simplify ruleset as much as possible 
  * Admin access
  * Services 
  * User access 
* Quicker troubleshooting and IR
* Improve intrusion prevention and monitoring
* Defense-in-depth 
### Firewall Contexts
* **Context**: Can be viewed as “virtual firewalls on the same hardware”
  * Reasons for configuring separate contexts include:
    * Simplify rule sets while maintaining security requirements
    * Isolate systems according to security requirements 
    * Comply with policy and regulatory controls 
* Planned Contexts:
  * PCI: Processing credit cards
  * HIPAA: Processing protected health info (PHI)
  * ITS: Systems administered by the central IT team 
  * General: Systems administrator by other IT team and vendors
  * Management: Used to manage network, building control and embedded devices
  * Other possible contexts:
    * Research
    * Professional Schools
### VLAN Groups 
* Grouping VLANs within a context, including:
  * DMZ: Systems directly accessible by internal and/or external users
  * Production: Production systems only directly accessible by admin and load balancers
  * Dev/Non-Production: For development or systems not in production
* Grouping VLANs within a context
  * These include:
    * DMZ and Production will have both public and private VLANs 
    * Dev/Non-Prod
      * Firewall rule update testing
### Creating Access Lists
* Two-Step Process
1. In global config mode - use ip access-list to create the list
2. Apply list to interface with ip access-group command 
  * Interface config mode 
  * Specify in or out 
  * Does list apply to packets entering the interface or out?\
**Step 1 - Extended and Standard**
* Standard is: ip access-list standard name_of_list
  * The rules: permit/deny ip_address wildcard_mask 
* Extended: ip access-list extended name_of_list
  * Rules: permit/deny protocol source_ip wildcard_mask destination_ip wildcard_mask (port)
### Access-list Gotchas
* Rules applied in order - top to bottom
* Hidden “Deny all” by default 
* Regular ACLs cannot be reordered 
* Watch Ins/Outs
