# IPSEC and VPNs 
### TCP/IP Security 
* How can we protect data and/or packets?
  * TLS/SSL
    * Transport Layer Security/Secure Sockets Layer
    * Layer 5+ protection
    * Widely used to protect the data portion of TCP/IP Communications
    * Protects against eavesdropping (confidentiality) and data payload tampering (integrity)
    * Offers certificate-based protection against spoofing (authentication)
  * IPSEC
    * Internet Protocol Security 
    * Layer 3 (network) protection
    * Widely used too secure communications on VPNs 
    * Can protect against eavesdropping, tampering, and spoofing
### IPSEC Overview
* Network Layer Protocol Suite -> NOT A PROTOCOL
* First IETF version in 1995 
* Completely transparent to applications/higher layers
* Can be implemented host to host, host to firewall/concentrator, or firewall/concentrator to firewall/concentrator (site to site)
    * Implementation depends on what sides agree upon
### IPSEC Concepts
* Two main wire-level protocols 
  * **AH (Authentication Header)**: Authentication, Integrity, and Non-repudiation
  * **ESP (Encapsulating Security Payload)**: Confidentiality plus Authentication, Integrity, and Non-repudiation 
  * Typically on or the other (although possible to use together)
* Two Modes: Both supported by AH and ESP 
  * **Transport**: Only the payload of the IP is encrypted and/or authenticated. IP Header not modified 
  * **Tunnel**: The entire IP packet is encrypted and/or authenticated. Encapsulated into the new IP packet with the new header
* Security Association (SA) 
  * All of the parameters are needed for an IPSEC Session (modes, algorithms)
  * Both sides must agree on the SA for secure communication to work
### AH and ESP 
  * Authentication Header
    * Header added to the IP packet 
    * Includes: 
      * SPI (Security parameters index) identifier to tell recipient with IPSEC conversation this packet belongs
      * ICV (Integrity Check Value) The output (Message digest) from a hash function performed on the IP packet
  * Encapsulating Security Payload 
    * Uses agreed upon encryption algorithm and keys to encrypt payload
    * Transport mode encrypts layers 4-7 of original packet
    * Tunnel mode encrypts layers 3-7 of the original packet 
    * Authentication is options 
      * Uses ICV just like AH
### Tunnel and Transport Modes
* Transport Mode: Only the payload is authenticated and/or encrypted 
  * Original IP header stays the same 
  * Adds a new header for AH or ESP in between the IP and TCP header

* Tunnel Mode: Entire payload is authentication and/or encrypted
  * New IP header is added
  * IP address of VPN device on one side and the VPN device on the other side
  * Original IP addresses are embedded in the ESP packet
  * New IP becomes apart of the data of the packet
### Security Associations (SA)
* Set of algorithms and keys used to encrypt and/or authenticate one direction of a flow 
* Therefore, normal bi-lateral traffic requires a pair of SA’s to secure the flow
* VPN devices keep trak of SA’s in the Security Association Database (SADB)
* Security Parameter Index (SPI) is an SA 32-bit identifier in the SADV 
* The SPI plus the destination IP uniquely identifies the SADB
* SPI is included in the packet 
### Security Associations and ISAKMP 
* Internet Key Exchange (IKE) is a set of protocols used to set up a SA 
* Internet Security Association and Key Management Protocol (ISAKMP) is apart of IKE: 
  * ISAKMP is the negotiation protocol that lets two hosts agree on how to build an IPSEC SA
  * ISAKMP separates negotiation into two phases: 
  * Phase 1- creates the first tunnel, which protects later ISAKMP negotiation messages
  * Phase 2: Creates the tunnel that protects data 
* IKE uses ISAKMP to set up the SA for IPSEC to use
### IPSEC Today 
* AH rarely used
* Popular with site-to-site VPN 
### TLS and IPSEC 
* TLS
  * Great for securing services with dynamic clients at the application level (has to support it)
  * Works with NAT
  * Works with Layer 5+ so easier from a networking perspective 
* IPSEC
  * Secures all IP flows between the two endpoints 
  * Works for all applications 
  * A lot of configuration required
  * Great for VPNs
