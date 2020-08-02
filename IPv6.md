# IPv6
### Motivation for defining a new version of IP?
* Address space limitations 
  * Larger addresses are needed to accomodate continued growth 
  * IPv4 exhaustion 
* Special facilities are needed for some applications
* When IPv4 is replaced, the new version should have more features 
  * Provide mechanisms for carrying real-time traffic to avoid route changes 
  * Work with multiple peer servers 
  * Provide capability for shared resources 
### IP and Change
* Scarcity of available addresses was considered crucial when new work on a new version began in 1993
  * No emergency has occurred with IP exhaustion
* Networking professionals argue that Internet communication follows an hourglass model 
  * IP lies at the position where the hourglass is thin
### A Name and a Version Number
* Mid 90s - Researchers selected IP the Next Generation 
  * Early reports referred to the new protocol as IPng 
  * Many competing names were also offered up 
* IPv5
  * Became an experimental protocol known as ST 
* The new version was officially IPv6
### IPv6 Features 
* Retains many features of IPv4 like 
* Connection-less
* Header in a datagram contains the max number of hops the datagram can take before being discarded
* IPv6 changed many details as well
  * Address Size 
    * IPv4 - 32 Bits 
    * IPv6 - 128 bits 
      * Address space is large enough to accomodate continued growth of the Internet for many decades 
  * Header Format 
    * Header is completely different from IPv4 
    * Almost every field has been replaced or changed 
  * Extension Headers
    * IPv4 tried to include fields in the header to handle specific issues that might occur in traffic
    * IPv6 assumes a base case that uses a standard header and deals with non-base traffic via extension headers
