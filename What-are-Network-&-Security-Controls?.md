### What are Network and Security Controls? 
* Enterprise: Any organization with a number of assets that it must protect, regardless of size 
* Flat network: No subnetting or way to zone the network = Garbage 
* Perimeter Security 
  * Controls deployed between areas of different trust 
    * DMZ-to-WAN, Workstation-to-Workstation, Domain to Forest, etc.
  * Trying to protect the enterprise’s assets, data, networks, and people (ADM&P)
* Security Perimeter
  * Cannot defend a network or assets if you lack visibility of the things you are in charge of 
    * The security perimeter 
      * Binds computing/information assets you have security responsibility over 
      * Describes physical and logical separation between areas of different trusts
      * Represented with physical and logical network diagrams 
        * Antiquated 
* Situational Awareness
  * Rare you build a network from scratch, will often have:
    * Legacy systems
    * Unmanaged Systems
    * Patchwork of interconnected systems and trust due to mergers and acquisitions 
    * Poor planning and configurations 
* How do you find assets?
  * Documentation
  * Network discovery 
  * Service Enumeration
  * Network management consoles
  * Agents
  * Shutting down and switching ports (Don't actually do it, but it works)  
* An inventory of assets 
  * An inventory contains 
    * All devices with connectivity to the network 
    * May or may not have an IP address
    * Hostnames & Aliases
    * IP & MAC address
    * Business function
    * Location
    * POS
    * OS version, serial number, icenses, contracts, receipts
    * Would be awesome if automated
    * NEEDS to be documented
* Visibility 
  * At edges and within boundaries, deploy security controls
    * Need visibility into what controls are telling you 
  * You should:
    * Understand data flow between different zones
    * Understand the services and protocols used 
    * Continuous and consistent monitoring 
    * Find and eliminate blind spots
* Trust & Verify 
  * Static data lists and diagrams of assets are almost always inaccurate and out of date
    * Oral tradition is not documentation
  * Asset management and tracking is hard
  * Published ACL Network/Rules vs. what actually is in the network 
  * No trust in cyber, always paranoid 
